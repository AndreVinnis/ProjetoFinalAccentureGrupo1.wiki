# Arquitetura do Sistema

## Visão geral

A aplicação é um **monolito modular**: uma única aplicação Spring Boot organizada internamente em módulos (pacotes) que respeitam a separação de bounded contexts. Cada módulo é responsável por um domínio próprio e expõe uma API pública para os demais.

## Decisões arquiteturais

### Por que monolito modular (e não microserviços)

A primeira proposta considerada foi uma arquitetura de microserviços com API Gateway, Eureka, serviço bancário, serviço de e-commerce e worker de e-mail. Optamos por monolito modular pelos seguintes motivos:

- **Prazo de 15 dias** é curto para 5 serviços com toda a infraestrutura necessária (gateway, service discovery, comunicação inter-serviços, transações distribuídas).
- **Restrição de não usar Docker** torna o setup de múltiplos serviços operacionalmente custoso.
- **Transação de checkout** (debitar saldo + criar pedido + decrementar estoque) é trivialmente atômica em monolito (uma única `@Transactional`), enquanto em microserviços exigiria saga ou compensação.
- O monolito modular **preserva a separação de contextos** e mantém a porta aberta para extração futura em microserviços, sem o custo inicial.

### Restrições e ferramentas

- **Sem Docker**: o sistema roda localmente sem containers.
- **RabbitMQ**: utilizado para envio assíncrono de e-mails (sugestão do professor).
- **Banco de dados único**: tabelas separadas por schema ou prefixo por módulo.

## Estrutura de módulos

```
com.grupo.projeto
├── auth          ← User, login, JWT, registro
├── banking       ← AccountHolder, Account, Transaction
├── ecommerce     ← Customer, Product, Cart, Order
├── notification  ← envio de e-mail via RabbitMQ
└── shared        ← exceptions globais, configs transversais
```

| Módulo | Responsabilidade |
|---|---|
| `auth` | Identidade e autenticação. Gerencia o `User`, login, registro e geração de JWT. |
| `banking` | Domínio bancário. Gerencia `AccountHolder`, `Account` e `Transaction`. Expõe operações de débito, crédito e consulta de saldo. |
| `ecommerce` | Domínio de e-commerce. Gerencia `Customer`, `Product`, `Cart`, `Order` e o fluxo de checkout. |
| `notification` | Envio assíncrono de e-mails via RabbitMQ. |
| `shared` | Código realmente transversal (handlers globais de exceção, utilitários, configs gerais). |

## Comunicação entre módulos

Três mecanismos, cada um para um propósito:

### 1. Facade síncrona

Para consultas e operações que exigem consistência forte. Cada módulo expõe uma interface pública em seu pacote `api`, e os demais consomem somente essa interface.

Exemplo: o `ecommerce` consome `BankingFacade` para debitar saldo durante o checkout, sem nunca importar a entidade `Account`.

### 2. Spring Application Events

Para notificações dentro do monolito. O `ecommerce` publica eventos de domínio (ex: `OrderPaidEvent`), e outros módulos escutam de forma desacoplada.

Os listeners usam `@TransactionalEventListener(phase = AFTER_COMMIT)` para garantir que só reagem após a transação principal ter sido salva com sucesso.

### 3. RabbitMQ

Para trabalho assíncrono pesado. O envio de e-mails é desacoplado do fluxo principal: o listener de evento publica uma mensagem na fila, e um worker consome em background.

Justificativas para usar fila mesmo no monolito:
- Não bloqueia o fluxo de checkout.
- Resiliência: se o servidor SMTP estiver fora, mensagens ficam na fila com retry.
- Atende à sugestão do professor sem distorcer a arquitetura.

## Regras de modularidade

Adotadas desde o início para preservar a separação de contextos:

1. **Módulos não importam entidades uns dos outros.** Toda comunicação passa por interfaces públicas (`facades`) ou eventos.
2. **Cada módulo tem um pacote `api` público.** Tudo fora desse pacote é interno e invisível para outros módulos.
3. **Foreign keys do JPA não cruzam módulos.** Referências entre contextos são feitas por `Long userId` (ID lógico), não por `@ManyToOne User user`.
4. **Tabelas separadas por schema ou prefixo.** Ex: `auth.users`, `banking.accounts`, `ecommerce.products`.
5. **Eventos fazem parte da API pública** do módulo que os emite.

## Modelo de identidade do usuário

O usuário tem **uma única identidade** (`User`, no módulo `auth`) e **facetas próprias** em cada contexto:

- **`User`** (módulo `auth`) — identidade e autenticação. Campos: `id`, `name`, `email`, `passwordHash`, `roles` (`Set<Role>`).
- **`Customer`** (módulo `ecommerce`) — representação no e-commerce. Campos próprios: `shippingAddress`, `phone`, etc. Referencia o `User` via `userId`.
- **`AccountHolder`** (módulo `banking`) — representação como correntista. Campos próprios: `cpf`, `birthDate`, etc. Referencia o `User` via `userId`. Possui uma `Account` associada.

### Roles e controle de acesso

O `User` pode ter múltiplas roles simultaneamente, permitindo administradores independentes por contexto:

- `CUSTOMER` — pessoa que compra no e-commerce e movimenta a própria conta.
- `ECOMMERCE_ADMIN` — administra produtos e pedidos do e-commerce.
- `BANKING_ADMIN` — administra contas e transações do banco.

Combinações como `{CUSTOMER, ECOMMERCE_ADMIN}` ou `{BANKING_ADMIN}` puro são suportadas. Cada controller protege seus endpoints com `@PreAuthorize` apontando para a role específica do seu contexto.

### Estratégia de criação: eager

No momento do cadastro, o sistema cria as três entidades (`User`, `Customer`, `AccountHolder`) em uma única transação — **desde que o usuário tenha a role `CUSTOMER`**. Admins puros (apenas `BANKING_ADMIN` ou `ECOMMERCE_ADMIN`) não recebem `Customer` nem `AccountHolder`, pois não são clientes do sistema.

### Login único

O usuário faz login uma única vez via `POST /auth/login` e recebe um JWT contendo o `userId` e o conjunto de `roles`. Esse JWT acompanha todas as requisições subsequentes. Cada módulo extrai o `userId` do token e busca seus próprios dados (`Customer` no ecommerce, `AccountHolder` no banking).

## Fluxo de checkout (caso crítico)

Exemplo de como os mecanismos se combinam no fluxo mais importante do sistema. O checkout tem dois caminhos — síncrono (cartão de crédito) e assíncrono (PIX). Usamos o caminho do cartão para ilustrar, por ser o mais direto.

1. `POST /api/orders/checkout/card` chega no `ecommerce.OrderController` com body `{ savedCardId, cvv }`.
2. `OrderService.checkoutCard(customerId, savedCardId, cvv)` inicia uma transação `@Transactional`.
3. Carrega o `Cart` do usuário e valida que está em `RESERVED`.
4. Calcula o `subtotal`, aplica descontos via `DiscountService.applyAll` e obtém `totalAmount`.
5. `savedCardService.findByIdAndCustomer(...)` valida que o cartão pertence ao cliente e devolve o `bankingCardId`.
6. Chama `bankingFacade.chargeCard(bankingCardId, totalAmount, cvv, ...)`. Se o cartão for recusado, exceção propaga e tudo rola back.
7. Cria o `Order` com status `PAID`, copia itens para `OrderItem` (snapshot de nome/preço).
8. Persiste um `OrderDiscount` para cada desconto aplicado.
9. `productService.consumeReserved(...)` para cada item — decrementa `totalStock` e `reservedStock`.
10. Marca o `Cart` como `CONVERTED`.
11. Publica `OrderPaidEvent` via `ApplicationEventPublisher`.
12. Commit da transação.
13. Listener `@TransactionalEventListener(AFTER_COMMIT)` publica mensagem na fila do RabbitMQ.
14. `EmailWorker` consome em background e envia o e-mail via SMTP.
15. Response 200 com o pedido retorna ao usuário.

O caminho do PIX (`POST /api/orders/checkout/pix` → `OrderService.checkoutPix`) é estruturalmente parecido até o passo 4, mas em vez de debitar o cartão chama `bankingFacade.createPaymentRequest(...)` e devolve um `code` ao cliente; o `Order` nasce `PENDING`, o `Cart` continua `RESERVED` e a confirmação acontece depois via `PaymentReceivedEvent` (ou `PaymentExpiredEvent`).
