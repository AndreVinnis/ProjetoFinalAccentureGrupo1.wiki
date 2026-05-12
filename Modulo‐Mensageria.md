# Módulo Notification

Módulo responsável pelo **envio assíncrono de e-mails**. Funciona como um adaptador: escuta eventos publicados pelos módulos `ecommerce` e `banking`, transforma em mensagens, publica na fila do RabbitMQ e um worker dedicado consome e envia via SMTP.

Não expõe nenhuma API pública para outros módulos — só consome eventos e envia e-mails.

## Visão geral do fluxo

```
[ecommerce / banking]
       │
       │ publica Spring Event (OrderPaidEvent, InvoiceOverdueEvent, ...)
       ↓
[NotificationListener]
       │
       │ converte em EmailMessage e publica na fila
       ↓
[RabbitMQ — fila "email.queue"]
       │
       │ consume assíncrono
       ↓
[EmailWorker]
       │
       │ envia via JavaMailSender (SMTP) e registra EmailLog
       ↓
[Servidor SMTP]
```

A fila do Rabbit existe para garantir três coisas:
- **Não bloquear** o fluxo principal (checkout, pagamento de fatura, etc.).
- **Resiliência** — se o SMTP estiver fora, mensagens ficam na fila com retry automático.
- **Atender à sugestão do professor** sem distorcer a arquitetura.

## Estrutura interna

```
com.grupo.projeto.notification
├── controller   ← AdminEmailController (visualização do log)
├── dto          ← EmailLogResponse
├── listener     ← NotificationListener
├── worker       ← EmailWorker
├── service      ← EmailService
├── template     ← EmailTemplates (strings com placeholders)
├── repository   ← EmailLogRepository
├── domain       ← EmailLog, EmailStatus, EmailMessage
└── config       ← RabbitConfig
```

Sem pacote `api` — o módulo só consome eventos, não expõe nada para os outros.

## Modelo de domínio

### `EmailMessage`

Record que trafega na fila do RabbitMQ. Implementa `Serializable` para a serialização padrão funcionar.

```java
public record EmailMessage(
    String recipient,
    String subject,
    String body,
    String type
) implements Serializable {}
```

O campo `type` (ex: `"ORDER_PAID"`, `"INVOICE_OVERDUE"`) é só para rastreamento e auditoria — facilita filtrar e-mails no log.

### `EmailLog`

Registra cada e-mail processado, para auditoria e visualização administrativa.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `recipient` | `String` | Destinatário |
| `subject` | `String` | Assunto |
| `type` | `String` | Tipo do e-mail (ex: `"ORDER_PAID"`) |
| `status` | `EmailStatus` | `PENDING`, `SENT` ou `FAILED` |
| `errorMessage` | `String` | Mensagem do erro (se `FAILED`) |
| `createdAt` | `Instant` | Quando foi enfileirado |
| `sentAt` | `Instant` | Quando foi efetivamente enviado |

**`EmailStatus`** (enum):

| Valor | Significado |
|---|---|
| `PENDING` | Foi enfileirado, ainda não enviado. |
| `SENT` | Enviado com sucesso pelo SMTP. |
| `FAILED` | Tentativa de envio falhou. |

## Componentes

### `NotificationListener`

Uma única classe com vários métodos `@TransactionalEventListener(phase = AFTER_COMMIT)`. O `AFTER_COMMIT` garante que o e-mail só é enfileirado se a transação que gerou o evento foi salva com sucesso (ex: se `OrderService.checkoutCard` ou `checkoutPix` falhar e fizer rollback, o e-mail não é disparado).

```java
@Component
class NotificationListener {

    private final RabbitTemplate rabbit;

    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onOrderPaid(OrderPaidEvent e) {
        rabbit.convertAndSend("email.queue", EmailTemplates.orderPaid(e));
    }

    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onOrderShipped(OrderShippedEvent e) { ... }

    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onOrderDelivered(OrderDeliveredEvent e) { ... }

    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onOrderCancelled(OrderCancelledEvent e) { ... }

    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onInvoiceOverdue(InvoiceOverdueEvent e) { ... }

    @TransactionalEventListener(phase = AFTER_COMMIT)
    public void onInvoicePaid(InvoicePaidEvent e) { ... }
}
```

### `EmailWorker`

Consome a fila e delega para o `EmailService`.

```java
@Component
class EmailWorker {
    private final EmailService emailService;

    @RabbitListener(queues = "email.queue")
    public void handle(EmailMessage msg) {
        emailService.send(msg);
    }
}
```

Se `emailService.send` lançar exceção, o RabbitMQ faz retry automático (configurável). Após exceder o limite de tentativas, a mensagem vai para a Dead Letter Queue.

### `EmailService`

Faz o envio efetivo via `JavaMailSender` e registra o `EmailLog`.

```java
@Service
class EmailService {
    private final JavaMailSender mailSender;
    private final EmailLogRepository logRepo;

    @Transactional
    public void send(EmailMessage msg) {
        EmailLog log = logRepo.save(EmailLog.pending(msg));
        try {
            mailSender.send(buildMimeMessage(msg));
            log.markSent();
        } catch (Exception ex) {
            log.markFailed(ex.getMessage());
            logRepo.save(log);
            throw ex;
        }
        logRepo.save(log);
    }
}
```

## Templates

Para manter a simplicidade, os e-mails são gerados como **strings com placeholders** usando `String.formatted` do Java 17+. Tudo concentrado em uma classe estática.

```java
public class EmailTemplates {

    public static EmailMessage orderPaid(OrderPaidEvent e) {
        String subject = "Pedido #%d confirmado".formatted(e.orderId());
        String body = """
            Olá %s!

            Seu pedido #%d foi pago e está sendo preparado.
            Total: R$ %s

            Obrigado pela compra!
            """.formatted(e.customerName(), e.orderId(), e.totalAmount());
        return new EmailMessage(e.email(), subject, body, "ORDER_PAID");
    }

    public static EmailMessage invoiceOverdue(InvoiceOverdueEvent e) {
        String subject = "Sua fatura está em atraso";
        String body = """
            Olá %s,

            Sua fatura referente a %s, no valor de R$ %s, venceu em %s e ainda não foi paga.

            Sua conta está temporariamente restrita até a regularização.
            Acesse o sistema e quite a fatura para liberar sua conta.
            """.formatted(e.customerName(), e.referenceMonth(), e.amount(), e.dueDate());
        return new EmailMessage(e.email(), subject, body, "INVOICE_OVERDUE");
    }

    // ... um método por tipo de e-mail
}
```

Se um dia for necessário evoluir para HTML formatado com Thymeleaf, basta substituir essa classe sem alterar `NotificationListener`, `EmailWorker` ou `EmailService`.

## Eventos cobertos

| Evento (origem) | Tipo | Assunto do e-mail |
|---|---|---|
| `OrderPaidEvent` (ecommerce) | `ORDER_PAID` | Pedido confirmado |
| `OrderShippedEvent` (ecommerce) | `ORDER_SHIPPED` | Pedido saiu para entrega |
| `OrderDeliveredEvent` (ecommerce) | `ORDER_DELIVERED` | Pedido entregue |
| `OrderCancelledEvent` (ecommerce) | `ORDER_CANCELLED` | Pedido cancelado (com info de estorno se aplicável) |
| `InvoiceOverdueEvent` (banking) | `INVOICE_OVERDUE` | Fatura em atraso, conta restrita |
| `InvoicePaidEvent` (banking) | `INVOICE_PAID` | Fatura paga, conta normalizada |

### Eventos PIX do banking ignorados intencionalmente

`PaymentReceivedEvent` e `PaymentExpiredEvent` (publicados pelo `banking`) **não disparam e-mail**. Essa decisão evita e-mails duplicados, já que o `ecommerce` consome esses eventos e dispara `OrderPaidEvent` e `OrderCancelledEvent` correspondentes — esses sim viram e-mail. O usuário recebe **um único e-mail** por evento de negócio, não dois.

## Visualização administrativa

O `EmailLog` é exposto via endpoint protegido para auditoria.

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/admin/notifications/emails` | Lista todos os e-mails (paginado, filtrável por `type` e `status`) |
| `GET` | `/admin/notifications/emails/{id}` | Detalhe de um e-mail (com `body` completo) |

Protegidos com `@PreAuthorize("hasAnyRole('ECOMMERCE_ADMIN', 'BANKING_ADMIN')")` — qualquer admin pode ver, já que o log cobre eventos dos dois domínios.

## Configuração do RabbitMQ

Apenas uma fila durável, sem exchange custom (usa o default).

```java
@Configuration
class RabbitConfig {

    @Bean
    Queue emailQueue() {
        return new Queue("email.queue", true);
    }

    @Bean
    Jackson2JsonMessageConverter messageConverter() {
        return new Jackson2JsonMessageConverter();
    }
}
```

O `Jackson2JsonMessageConverter` serializa/deserializa `EmailMessage` como JSON (mais legível que a serialização Java padrão e mais resiliente a mudanças de classe).

## Configuração do SMTP

O `JavaMailSender` vem do `spring-boot-starter-mail`. Configuração mínima no `application.yml`:

```yaml
spring:
  mail:
    host: ${SMTP_HOST:localhost}
    port: ${SMTP_PORT:1025}
    username: ${SMTP_USER:}
    password: ${SMTP_PASSWORD:}
    properties:
      mail:
        smtp:
          auth: ${SMTP_AUTH:false}
          starttls:
            enable: ${SMTP_STARTTLS:false}
```

Para desenvolvimento local sem Docker, opções recomendadas:

- **GreenMail embedded** — biblioteca Java que sobe um servidor SMTP em memória dentro dos testes. Ideal para testes automatizados.
- **Conta Gmail com senha de app** — funciona para validar visualmente que o e-mail chega de verdade.
- **MailHog standalone** — binário que captura e-mails localmente em uma interface web. Não exige Docker.

## Integração com outros módulos

### Consome de

- **`ecommerce`** — escuta `OrderPaidEvent`, `OrderShippedEvent`, `OrderDeliveredEvent`, `OrderCancelledEvent`.
- **`banking`** — escuta `InvoiceOverdueEvent`, `InvoicePaidEvent`. Eventos de PIX (`PaymentReceivedEvent`, `PaymentExpiredEvent`) são ignorados intencionalmente.

### Não publica eventos

O `notification` é uma "ponta final" do fluxo de eventos do sistema — só consome.

### Não expõe API pública

Outros módulos não dependem do `notification`. O acoplamento é unidirecional: eles publicam eventos sem saber quem (ou se alguém) está escutando.

## Por que esse desenho é simples

- **Sem entidades complexas:** apenas `EmailLog` (e até ele é opcional, mas ajuda na demo).
- **Sem orquestração nova:** o listener é direto, o worker também.
- **Sem templates externos:** strings com `String.formatted` cobrem todos os casos.
- **Sem retry custom:** o RabbitMQ faz retry nativamente.
- **Sem tabelas de configuração:** os tipos de e-mail são listados em código.

A complexidade total cabe em ~6 classes pequenas + 1 entidade + 1 enum.
