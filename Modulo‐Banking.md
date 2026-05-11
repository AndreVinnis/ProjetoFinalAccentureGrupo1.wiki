# Módulo Banking

Módulo responsável pelo **domínio bancário** da aplicação. Gerencia contas, saldos, transações, cartões de crédito e faturas. Expõe operações para o módulo `ecommerce` (débito de saldo e cobrança no cartão) e fornece endpoints para usuários comuns e administradores bancários.

## Estrutura interna

```
com.grupo.projeto.banking
├── api          ← BankingFacade, BankingFacadeImpl, AccountInfo (público para outros módulos)
├── config       ← CompanyAccountInitializer (cria conta MERCHANT no startup)
├── controller   ← PixController, AccountController, CardController, InvoiceController, AdminAccountController, AdminBillingController
├── dto          ← PayPixRequest, PaymentRequestResponse, BalanceResponse, AccountResponse, TransactionResponse, CardResponse, InvoiceResponse, DepositRequest, PayInvoiceRequest, CardValidationResponse
├── event        ← PaymentReceivedEvent, PaymentExpiredEvent, InvoiceOverdueEvent, InvoicePaidEvent
├── exception    ← AccountNotFoundException, InsufficientBalanceException, AccountNotActiveException, PaymentRequestNotFoundException, PaymentRequestNotPayableException
├── service      ← AccountService, PixService, TransactionService, CardService, InvoiceService, BillingScheduler
├── repository   ← AccountRepository, PaymentRequestRepository, TransactionRepository, CardRepository, InvoiceRepository, CardPurchaseRepository
├── model        ← Account, PaymentRequest, Transaction, Card, Invoice, CardPurchase + enums
└── listener     ← UserRegisteredListener
```

## Modelo de domínio

> **Nota:** A entidade `AccountHolder` foi eliminada nesta iteração. CPF e data de nascimento agora vivem direto no `User` (módulo auth), por serem dados de identidade compartilhados entre contextos. A `Account` referencia o usuário diretamente por `userId`.

### `Account`

A conta bancária. Possui saldo, status, tipo e está associada a um usuário (via `userId`) e a um `Card` (1-para-1, somente para contas de cliente).

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `userId` | `Long` | Referência ao `User` do auth (nulo para a conta da empresa) |
| `accountNumber` | `String` | Número da conta (único) |
| `balance` | `BigDecimal` | Saldo atual (nunca negativo) |
| `accountType` | `AccountType` | `CUSTOMER` ou `MERCHANT` |
| `status` | `AccountStatus` | `ACTIVE`, `RESTRICTED` ou `BLOCKED` |
| `createdAt` | `Instant` | Data de criação |

**`AccountStatus`** (enum):

| Valor | Significado |
|---|---|
| `ACTIVE` | Funcionamento normal. |
| `RESTRICTED` | Débitos bloqueados por fatura em atraso. Depósitos e pagamento de fatura ainda permitidos. |
| `BLOCKED` | Bloqueio total (manual pelo admin, fraude, etc.). |

**`AccountType`** (enum):

| Valor | Significado |
|---|---|
| `CUSTOMER` | Conta de cliente comum. Vinculada a um `AccountHolder` e a um `Card`. |
| `MERCHANT` | Conta da empresa do e-commerce. Recebe os pagamentos das vendas e envia os estornos. Existe **somente uma** no sistema. |

### `Transaction`

Cada movimentação na conta gera uma transação imutável, com `balanceAfter` (snapshot do saldo após a operação) para rastreabilidade.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `account` | `Account` | Conta da transação |
| `type` | `TransactionType` | `DEPOSIT`, `WITHDRAW`, `PAYMENT`, `REFUND` |
| `amount` | `BigDecimal` | Valor (sempre positivo) |
| `balanceAfter` | `BigDecimal` | Saldo da conta logo após a operação |
| `reference` | `String` | Referência externa (ex: `"ORDER-42"`) |
| `description` | `String` | Descrição livre |
| `createdAt` | `Instant` | Data/hora |

### `Card`

Cartão vinculado à conta. Cada conta tem **um único cartão**, criado automaticamente no momento do cadastro do usuário.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `account` | `Account` | Conta vinculada |
| `cardNumber` | `String` | Número do cartão (único) |
| `limitTotal` | `BigDecimal` | Limite total do cartão |
| `limitAvailable` | `BigDecimal` | Limite disponível (cai a cada compra, restaura ao pagar fatura) |
| `closingDay` | `int` | Dia do mês de fechamento da fatura |
| `dueDay` | `int` | Dia do mês de vencimento da fatura |
| `status` | `CardStatus` | `ACTIVE` ou `BLOCKED` |
| `createdAt` | `Instant` | Data de criação |

**`CardStatus`** (enum): `ACTIVE`, `BLOCKED`.

### `Invoice`

Fatura mensal do cartão. Cada cartão tem várias faturas ao longo do tempo (uma por mês), cada uma agrupando as compras feitas em seu período.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `card` | `Card` | Cartão da fatura |
| `referenceMonth` | `YearMonth` | Mês de referência (ex: `2026-05`) |
| `closingDate` | `LocalDate` | Data de fechamento |
| `dueDate` | `LocalDate` | Data de vencimento |
| `totalAmount` | `BigDecimal` | Soma das compras |
| `paidAmount` | `BigDecimal` | Quanto já foi pago |
| `status` | `InvoiceStatus` | `OPEN`, `CLOSED`, `PAID`, `OVERDUE` |
| `closedAt` | `Instant` | Quando virou `CLOSED` |
| `paidAt` | `Instant` | Quando virou `PAID` |

**`InvoiceStatus`** (enum):

| Valor | Significado |
|---|---|
| `OPEN` | Fatura corrente; recebe novas compras. |
| `CLOSED` | Período fechou; aguarda pagamento. |
| `PAID` | Paga (manual ou automaticamente no vencimento). |
| `OVERDUE` | Venceu sem pagamento. Causa restrição na conta e bloqueio do cartão. |

### `CardPurchase`

Cada compra feita no cartão. Vinculada à fatura `OPEN` no momento da compra.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `card` | `Card` | Cartão usado |
| `invoice` | `Invoice` | Fatura na qual a compra entrou |
| `amount` | `BigDecimal` | Valor da compra |
| `description` | `String` | Descrição |
| `reference` | `String` | Referência externa (ex: `"ORDER-42"`) |
| `purchaseDate` | `Instant` | Data/hora da compra |

### `PaymentRequest`

Cobrança PIX gerada para receber um pagamento. Funciona como um "QR code" — o pagador usa o código para confirmar a transferência.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `code` | `String` | Código único (UUID curto), usado pelo pagador |
| `recipient` | `Account` | Conta que vai receber (geralmente a `MERCHANT`) |
| `amount` | `BigDecimal` | Valor da cobrança |
| `description` | `String` | Descrição amigável (ex: `"Pagamento do pedido #42"`) |
| `reference` | `String` | Referência externa (ex: `"ORDER-42"`) |
| `status` | `PaymentRequestStatus` | `PENDING`, `PAID`, `EXPIRED` ou `CANCELLED` |
| `createdAt` | `Instant` | Criação |
| `expiresAt` | `Instant` | Expira em **30 minutos** após a criação |
| `paidAt` | `Instant` | Quando foi pago (se `PAID`) |
| `paidByUserId` | `Long` | Quem pagou (se `PAID`) |

**`PaymentRequestStatus`** (enum):

| Valor | Significado |
|---|---|
| `PENDING` | Aguardando pagamento. |
| `PAID` | Pago com sucesso. |
| `EXPIRED` | 30 minutos passaram sem pagamento. |
| `CANCELLED` | Cancelado manualmente (ex: pedido cancelado antes de pagar). |

## Serviços

### `AccountService`

Operações de conta: criação, consulta de saldo, débito, crédito e gerenciamento de restrições.

Métodos principais:
- `createForUser(userId): Account` — cria a conta vinculada ao usuário (chamado pelo `UserRegisteredListener`). Idempotente.
- `findByUserId(userId): Account` — recupera a conta de um usuário (lança `AccountNotFoundException` se não existir).
- `getBalance(userId): BigDecimal`
- `debit(account, amount)` — exige `status == ACTIVE` e saldo suficiente.
- `credit(account, amount)` — permitido em `ACTIVE` e `RESTRICTED` (bloqueado só em `BLOCKED`).
- `applyOverdueRestriction(account, card)` — *futuro* (módulo de invoice).
- `releaseOverdueRestriction(account, card)` — *futuro* (módulo de invoice).

### `PixService`

Lógica do pagamento PIX. Não consome a `BankingFacade` — é exposto diretamente via `PixController` ao usuário pagador.

Métodos principais:
- `getByCode(code): PaymentRequest` — consulta uma cobrança antes de pagar.
- `payByCode(code, payerEmail): PaymentRequest` — debita pagador, credita recipient, marca como `PAID`, publica `PaymentReceivedEvent`. Se a cobrança estiver vencida, marca como `EXPIRED` e publica `PaymentExpiredEvent`.

### `CompanyAccountInitializer`

Componente que roda no `ApplicationReadyEvent` e garante que existe **uma conta `MERCHANT`** com saldo inicial de R$ 10.000.000. Idempotente — não cria duplicada se já existir.

### `TransactionService`

Consultas no histórico de transações (`listByUser`, `listAll`).

### `CardService`

Operações no cartão.

Métodos principais:
- `createCardForAccount(account)` — cria cartão de fábrica
- `validateCard(cardNumber, cvv, expirationDate): CardValidationResponse` — valida os dados do cartão e retorna um identificador seguro para uso pelo ecommerce
- `chargeCard(userId, amount, description, reference)` — registra compra, decrementa limite, vincula à fatura aberta
- `blockCard(cardId)` / `unblockCard(cardId)`

### `InvoiceService`

Núcleo da lógica de fatura: criação, fechamento, pagamento, vencimento.

Métodos principais:
- `getOrCreateOpenInvoice(card): Invoice` — usado pelo `CardService` em cada compra
- `closeInvoice(invoice)` — fecha período, abre nova fatura
- `payInvoice(invoiceId, amount)` — pagamento manual pelo usuário
- `chargeDueInvoices()` — debita automaticamente as faturas vencidas
- `markOverdue(invoice)` — marca como `OVERDUE`, aplica restrições

### `BillingScheduler`

Componente que agenda a execução diária do ciclo de cobrança. Ver seção [Estratégia de cobrança automática](#estratégia-de-cobrança-automática).

## Controllers

### Endpoints do usuário

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/banking/accounts/me` | Dados da conta |
| `GET` | `/banking/accounts/me/balance` | Saldo atual |
| `POST` | `/banking/accounts/me/deposit` | Depósito (simula caixa eletrônico) |
| `GET` | `/banking/accounts/me/transactions` | Extrato (paginado) |
| `GET` | `/banking/cards/me` | Dados do cartão |
| `GET` | `/banking/cards/me/purchases` | Compras do cartão |
| `GET` | `/banking/invoices/current` | Fatura aberta |
| `GET` | `/banking/invoices` | Histórico de faturas |
| `POST` | `/banking/invoices/{id}/pay` | Pagamento manual |
| `GET` | `/banking/pix/{code}` | Consulta uma cobrança PIX antes de pagar (público para qualquer usuário autenticado) |
| `POST` | `/banking/pix/pay` | Paga uma cobrança PIX colando o código. Body: `{ "code": "..." }`. Debita do pagador (extraído do JWT), credita o recipient, publica `PaymentReceivedEvent`. |

### Endpoints administrativos (`BANKING_ADMIN`)

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/banking/admin/accounts` | Lista todas as contas |
| `POST` | `/banking/admin/accounts/{id}/deposit` | Depósito manual |
| `POST` | `/banking/admin/accounts/{id}/block` | Bloqueio manual |
| `POST` | `/banking/admin/billing/run-day` | Roda o ciclo de cobrança diário |
| `POST` | `/banking/admin/billing/invoices/{id}/close` | Força fechamento de fatura |
| `POST` | `/banking/admin/billing/charge-overdue` | Força cobrança de faturas vencidas |

Todos protegidos com `@PreAuthorize("hasRole('BANKING_ADMIN')")`.

## API pública

```java
public interface BankingFacade {
    BigDecimal getBalance(Long userId);
    AccountInfo getAccountInfo(Long userId);

    // --- PIX ---
    String createPaymentRequest(BigDecimal amount, String description, String reference);
    void cancelPaymentRequest(String code);

    // --- Cartão de crédito ---
    CardValidationResponse verifyCard(String cardNumber, String cvv, int expirationMonth, int expirationYear);
    void chargeCard(Long cardId, BigDecimal amount, String cvv, String description, String reference);

    // --- Estorno ---
    void issueRefund(Long toUserId, BigDecimal amount, String reference, String description);
}
```

| Método | Comportamento interno |
|---|---|
| `createPaymentRequest` | Cria uma `PaymentRequest` com status `PENDING`, recipient = `MERCHANT`, expirando em 30 minutos. **Não move dinheiro** ainda — só gera o código. Retorna o código para o ecommerce mostrar ao usuário. |
| `cancelPaymentRequest` | Marca uma `PaymentRequest` `PENDING` como `CANCELLED`. Usado se o pedido for cancelado antes do pagamento. |
| `verifyCard` | Recebe número, CVV e validade fornecidos pelo cliente no momento do **cadastro do cartão no ecommerce**. Valida que existe um `CreditCard` no banco com esses dados (compara hashes), confere expiração e status. Retorna o `cardId` se válido, lança exception se inválido. **Não move dinheiro.** É a porta para o ecommerce registrar um cartão sem precisar armazenar o número completo. |
| `chargeCard` | Recebe `cardId` (já validado e armazenado no ecommerce) + CVV (digitado pelo usuário na hora da compra). Re-valida o CVV, checa limite e status do cartão, cria `CardPurchase`, decrementa `limitAvailable`, soma na fatura `OPEN`, **e credita a conta da empresa imediatamente** (representando o repasse do banco emissor ao merchant). Publica `PaymentReceivedEvent` ao final. Síncrono. |
| `issueRefund` | Débito na conta da empresa + crédito na conta do cliente. Usado para estorno de pedidos cancelados. Sempre via PIX. |

`AccountInfo` é um record contendo `accountNumber`, `balance` e `status` — versão segura para outros módulos consumirem sem expor a entidade `Account`.

## Exceções

Todas mapeadas no `GlobalExceptionHandler` (módulo `shared`) para retornar status HTTP semânticos.

| Exception | Status HTTP | Quando dispara |
|---|---|---|
| `AccountNotFoundException` | `404 Not Found` | Tentar buscar conta de um `userId` que não existe |
| `InsufficientBalanceException` | `422 Unprocessable Entity` | Débito com saldo insuficiente |
| `AccountNotActiveException` | `422 Unprocessable Entity` | Operação em conta `RESTRICTED` ou `BLOCKED` que não permite |
| `PaymentRequestNotFoundException` | `404 Not Found` | Código PIX informado não existe |
| `PaymentRequestNotPayableException` | `422 Unprocessable Entity` | Tentar pagar cobrança já paga, expirada ou cancelada |

## Regras de negócio importantes

### Saldo nunca fica negativo

Toda operação de débito (`debit`, pagamento de fatura) verifica saldo suficiente antes de executar. Se insuficiente, lança exceção e a transação rola back.

### Status `RESTRICTED` da conta

Quando uma fatura vira `OVERDUE`:
1. `Invoice.status` → `OVERDUE`
2. `Card.status` → `BLOCKED`
3. `Account.status` → `RESTRICTED`
4. Publica `InvoiceOverdueEvent` → e-mail de aviso via RabbitMQ

Operações permitidas em `RESTRICTED`:
- Depósito na conta
- Pagamento da fatura em atraso
- Recebimento de crédito (refund)
- Consultas (saldo, extrato)

Operações bloqueadas em `RESTRICTED`:
- Compra à vista no e-commerce (débito)
- Saque
- Nova compra no cartão (cartão também está bloqueado)

Quando a fatura é paga:
1. `Invoice.status` → `PAID`
2. `Card.status` → `ACTIVE`
3. `Account.status` → `ACTIVE`
4. Publica `InvoicePaidEvent` → e-mail de confirmação

### Compra entra na fatura aberta

Toda compra no cartão chama `InvoiceService.getOrCreateOpenInvoice(card)`, que retorna a fatura `OPEN` atual (criando uma se não existir). Após o fechamento, novas compras vão para a próxima fatura.

### Fluxo de cobrança PIX (assíncrono)

O pagamento via PIX no e-commerce é **assíncrono em duas etapas**, simulando o PIX real:

1. O `ecommerce` chama `bankingFacade.createPaymentRequest(amount, desc, ref)` — banking cria uma `PaymentRequest` `PENDING` e devolve o código.
2. O `ecommerce` mostra o código para o cliente e cria o `Order` com status `PENDING`. **Nenhum dinheiro foi movido ainda.**
3. O cliente vai ao módulo banking e chama `POST /banking/pix/pay` com o código.
4. O `PaymentService.payByCode(payerUserId, code)`:
   - Valida que a `PaymentRequest` existe, está `PENDING` e não expirou.
   - Valida saldo do pagador (status da conta + valor disponível).
   - Debita o pagador, credita o `recipient` (a empresa).
   - Marca a `PaymentRequest` como `PAID`.
   - Publica `PaymentReceivedEvent(reference, amount, payerUserId)`.
5. O `ecommerce` escuta o evento e finaliza o pedido.

### Expiração de cobranças PIX

Toda `PaymentRequest` expira em **30 minutos** após a criação. Um scheduler dedicado (`PaymentExpirationScheduler`) com a mesma estratégia idempotente do `BillingScheduler`:

1. **`@Scheduled(fixedDelay = 60000)`** — varre a cada 1 minuto.
2. **`@EventListener(ApplicationReadyEvent.class)`** — verifica no startup.
3. **`POST /banking/admin/billing/expire-pix-now`** — disparo manual para demo.

A cada execução, busca `PaymentRequest` em `PENDING` com `expiresAt < now()`, marca como `EXPIRED` e publica `PaymentExpiredEvent(reference)`. O `ecommerce` consome esse evento e cancela o pedido.

### Cartão criado de fábrica

No momento do cadastro do usuário (via `UserRegisteredEvent`), o `UserRegisteredListener` cria `Account` e `Card` em uma única transação.

### Conta da empresa (`MERCHANT`)

O sistema possui **uma única conta `MERCHANT`** que representa a tesouraria da empresa do e-commerce. Ela é criada automaticamente no startup pelo `CompanyAccountInitializer`, com saldo inicial alto (R$ 10.000.000) por seed. Esse saldo serve para garantir que sempre haja fundos para estornos.

A conta `MERCHANT`:
- Não tem `AccountHolder` nem `Card`.
- Recebe créditos a cada pagamento PIX (`receivePayment`) e a cada compra no cartão (`chargeCard`).
- É debitada a cada estorno (`issueRefund`).
- Não pode ser acessada via endpoints de cliente comum.

### Fluxo financeiro

O sistema modela o cliente e a empresa como pontas das transações. O banco em si **não tem conta** — o dinheiro de pagamento de fatura simplesmente "some" do modelo (representando o lucro do banco, fora do escopo).

**PIX (simétrico):** uma única operação direta.

```
cliente ──[R$ X]──> empresa
```

**Cartão de crédito (assimétrico):** dinheiro flui em dois momentos separados, com o banco como intermediário invisível.

```
no momento da compra:
    [banco emissor] ──[R$ X]──> empresa     (banco fronta, empresa recebe)

no momento do pagamento da fatura:
    cliente ──[R$ X]──> [banco emissor]     (cliente paga, dinheiro some)
```

O efeito **net** é o mesmo do PIX: o cliente paga R$ X, a empresa recebe R$ X. A diferença é o intervalo de tempo entre as duas pontas, durante o qual o banco efetivamente "empresta" o valor — representando, conceitualmente, os juros e taxas que o banco ganha (fora do nosso escopo de modelagem).

**Estorno (sempre via PIX, da empresa para o cliente):**

```
empresa ──[R$ X]──> cliente   (descrição: "Estorno do pedido ORDER-X")
```

## Estratégia de cobrança automática

A cobrança diária (fechamento de faturas + débito de faturas vencidas) é projetada para ser **resiliente a falhas e a períodos de inatividade do sistema**.

### Lógica idempotente

Os métodos do `InvoiceService` são escritos de forma **declarativa**: processam o que precisa ser processado, em vez de assumir que hoje é exatamente o dia certo. Isso permite que rodem múltiplas vezes no mesmo dia sem efeitos colaterais e que recuperem dias perdidos automaticamente.

```java
// Errado (frágil)
if (LocalDate.now().getDayOfMonth() == card.getClosingDay()) { ... }

// Certo (idempotente)
if (!LocalDate.now().isBefore(invoice.getClosingDate())) { ... }
```

### Três gatilhos, mesma lógica

A execução do `runDailyBilling()` é disparada por três caminhos, todos chamando os mesmos métodos idempotentes:

1. **`@Scheduled(cron = "0 0 1 * * *")`** — todo dia 1h da manhã, quando o app está rodando.
2. **`@EventListener(ApplicationReadyEvent.class)`** — uma vez no startup do app, recuperando dias perdidos.
3. **`POST /banking/admin/billing/run-day`** — disparo manual via endpoint admin (para demo e debugging).

Se o app ficou desligado 5 dias e havia faturas que deveriam ter fechado e/ou sido cobradas, no próximo boot tudo é processado de uma vez.

### Suporte a "viagem no tempo" para demo

Para facilitar a apresentação (mostrar o ciclo completo de uma fatura em poucos minutos), o `InvoiceService` injeta um `Clock` em vez de chamar `LocalDate.now()` diretamente:

```java
public class InvoiceService {
    private final Clock clock;
    public LocalDate today() { return LocalDate.now(clock); }
}
```

Em produção, o bean é `Clock.systemDefaultZone()`. Em demo/teste, pode ser substituído por um `Clock.fixed(...)` controlado por endpoint admin (`POST /banking/admin/billing/set-date`).

## Integração com outros módulos

### Consumido por

- **`ecommerce`** — usa `BankingFacade` para `createPaymentRequest` (gera código PIX no checkout), `chargeCard` (pagamento síncrono via cartão) e `issueRefund` (estorno em caso de cancelamento).

### Depende de

- **`auth`** — usa `UserFacade` para validar que o `userId` existe ao criar `Account`, e para consultar dados de identidade (nome, e-mail, CPF) quando necessário.

### Eventos publicados

- `InvoiceOverdueEvent` — quando uma fatura vira `OVERDUE`.
- `InvoicePaidEvent` — quando uma fatura é paga.
- `CardChargedEvent` — quando o cartão é cobrado (opcional, útil para notificações).
- `PaymentReceivedEvent(reference, amount, payerUserId)` — quando uma cobrança PIX é paga.
- `PaymentExpiredEvent(reference)` — quando uma cobrança PIX expira sem pagamento.

### Eventos consumidos

- `UserRegisteredEvent` (do `auth`) — dispara criação de `Account` e `Card`.
