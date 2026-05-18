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

### `CreditCard`

Cartão vinculado à conta. Cada conta tem **um único cartão**, criado automaticamente no momento do cadastro do usuário. O número e o CVV ficam armazenados como hash (`AESEncryptionService`), nunca em texto puro.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `account` | `Account` | Conta vinculada (1-para-1) |
| `holderName` | `String` | Nome do titular |
| `numberHash` | `String` | Hash do número do cartão (único) |
| `cvvHash` | `String` | Hash do CVV |
| `expirationMonth` | `int` | Mês de validade |
| `expirationYear` | `int` | Ano de validade |
| `status` | `CreditCardStatus` | `ACTIVE` ou `BLOCKED` |
| `creditLimit` | `BigDecimal` | Limite total do cartão (padrão R$ 5.000,00) |
| `availableLimit` | `BigDecimal` | Limite disponível (cai a cada compra, restaura ao pagar fatura ou cancelar compra) |
| `closingDay` | `Integer` | Dia do mês de fechamento da fatura (default 25) |
| `dueDay` | `Integer` | Dia do mês de vencimento da fatura (default 10) |
| `createdAt` | `Instant` | Data de criação |
| `updatedAt` | `Instant` | Data da última alteração |

**`CreditCardStatus`** (enum): `ACTIVE`, `BLOCKED`.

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

Cada compra feita no cartão. Compras à vista geram **um único** `CardPurchase`. Compras parceladas geram **N registros** (um por parcela), cada um vinculado à fatura `OPEN` do mês correspondente e agrupados pelo mesmo `installmentGroupId`. Todas as parcelas compartilham a mesma `reference` externa.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `card` | `CreditCard` | Cartão usado |
| `invoice` | `Invoice` | Fatura na qual a parcela entrou |
| `amount` | `BigDecimal` | Valor desta parcela (já com possível ajuste de arredondamento na 1ª parcela) |
| `description` | `String` | Descrição. Em compras parceladas recebe sufixo `" (N/Total)"` (ex: `"Compra X (2/6)"`) |
| `reference` | `String` | Referência externa (ex: `"ORDER-42"`). **Compartilhada** por todas as parcelas. |
| `installmentNumber` | `Integer` | Número da parcela (1, 2, 3…). Vale `1` em compras à vista. |
| `installmentTotal` | `Integer` | Total de parcelas da compra. Vale `1` em compras à vista. |
| `installmentGroupId` | `String` | UUID que agrupa todas as parcelas da mesma compra. `null` em compras antigas; preenchido sempre nas novas. |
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

### `CreditCardService`

Operações no cartão de crédito.

Métodos principais:
- `createCardForAccount(account)` — cria cartão de fábrica com limite inicial de R$ 5.000,00.
- `validateCard(cardNumber, cvv, expirationMonth, expirationYear): CardValidationResponse` — valida hashes de número/CVV, validade e status. Retorna `cardId` + últimos 4 dígitos.
- `chargeCard(cardId, amount, cvv, description, reference, installments)` — registra a compra. Para `installments == 1`, gera um único `CardPurchase`; para `installments > 1` (até 12), gera uma parcela por mês usando `getOrCreateOpenInvoice(card, referenceMonth)`, todas com o mesmo `installmentGroupId`. Decrementa `availableLimit` pelo valor total e credita a conta `MERCHANT` pelo valor total **imediatamente**.
- `cancelPurchase(reference, description): BigDecimal` — desfaz a compra (todas as parcelas com aquela `reference`). Para cada parcela: deleta o registro, decrementa `totalAmount` da fatura, decrementa `paidAmount` proporcionalmente ao quanto da fatura já foi pago e reconcilia o status da fatura. Restaura o `availableLimit` apenas pela parte **não paga**; a parte **já paga** é devolvida ao cliente via `accountService.refund` (PIX). Retorna o valor que foi estornado em PIX (pode ser zero).
- `blockCardByAccount(account)` / `unblockCardByAccount(account)`.

### `InvoiceService`

Núcleo da lógica de fatura: criação, fechamento, pagamento, vencimento.

Métodos principais:
- `getOrCreateOpenInvoice(card): Invoice` — usado pelo `CreditCardService` em compras à vista e na **1ª parcela** de uma compra parcelada (fatura corrente).
- `getOrCreateOpenInvoice(card, referenceMonth): Invoice` — sobrecarga usada pelas parcelas 2..N. Garante uma fatura `OPEN` para o mês solicitado (cria se não existir). Se já existir uma fatura nesse mês com status diferente de `OPEN`, lança `InvoiceNotCloseableException` — uma compra parcelada **não pode "encaixar" parcelas em faturas já fechadas**.
- `addCardPurchase(invoice, cardPurchase)` — soma o `amount` da parcela ao `totalAmount` da fatura. Chamado uma vez por parcela.
- `closeInvoice(invoice)` / `closeDueInvoices()` — fecha período.
- `payInvoice(invoiceId, amount)` — pagamento manual pelo usuário.
- `chargeDueInvoices()` — debita automaticamente as faturas vencidas.
- `markAsOverdue(invoice, account, card)` — marca como `OVERDUE`, aplica restrições.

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

    // À vista (delega para a versão com installments = 1)
    default void chargeCard(Long cardId, BigDecimal amount, String cvv, String description, String reference) {
        chargeCard(cardId, amount, cvv, description, reference, 1);
    }

    // Parcelado (1 a 12 vezes "sem juros")
    void chargeCard(Long cardId, BigDecimal amount, String cvv, String description, String reference, int installments);

    // --- Cancelamento / Estorno ---
    void issueRefund(Long toUserId, BigDecimal amount, String reference, String description);
    BigDecimal cancelCardPurchase(String reference, String description);
    void applyCashback(Long toUserId, BigDecimal amount, String reference, String description);
}
```

| Método | Comportamento interno |
|---|---|
| `createPaymentRequest` | Cria uma `PaymentRequest` com status `PENDING`, recipient = `MERCHANT`, expirando em 30 minutos. **Não move dinheiro** ainda — só gera o código. Retorna o código para o ecommerce mostrar ao usuário. |
| `cancelPaymentRequest` | Marca uma `PaymentRequest` `PENDING` como `CANCELLED`. Usado se o pedido for cancelado antes do pagamento. |
| `verifyCard` | Recebe número, CVV e validade fornecidos pelo cliente no momento do **cadastro do cartão no ecommerce**. Valida que existe um `CreditCard` no banco com esses dados (compara hashes), confere expiração e status. Retorna o `cardId` se válido, lança exception se inválido. **Não move dinheiro.** É a porta para o ecommerce registrar um cartão sem precisar armazenar o número completo. |
| `chargeCard` (à vista) | Recebe `cardId` (já validado e armazenado no ecommerce) + CVV (digitado pelo usuário na hora da compra). Re-valida o CVV, checa limite e status do cartão, cria **um único** `CardPurchase` (`installmentNumber = 1`, `installmentTotal = 1`), decrementa `availableLimit`, soma na fatura `OPEN`, **e credita a conta da empresa imediatamente** pelo valor total (representando o repasse do banco emissor ao merchant). Síncrono. |
| `chargeCard` (parcelado, `installments > 1`) | Mesmas validações da versão à vista. Em vez de um único registro, cria **N `CardPurchase`** (um por parcela), cada um na fatura `OPEN` do mês correspondente — a primeira parcela cai na fatura atual e as próximas em `referenceMonth + 1`, `referenceMonth + 2`, … via `InvoiceService.getOrCreateOpenInvoice(card, referenceMonth)`. Todas compartilham o mesmo `reference` e um `installmentGroupId` (UUID). O `availableLimit` é decrementado pelo **valor total da compra** de uma vez, e a conta da empresa também é creditada pelo **valor total imediatamente** (banco emissor financia o parcelamento). O valor por parcela usa `RoundingMode.DOWN`; o resto é somado à 1ª parcela para garantir que a soma das parcelas seja exatamente igual ao valor da compra. Aceita `installments` de 1 a 12 (`IllegalArgumentException` fora desse range). |
| `issueRefund` | Débito na conta da empresa + crédito na conta do cliente, via PIX. Usado para estorno de pedidos pagos via **PIX** e para creditar a parte de uma compra parcelada cuja fatura o cliente já pagou. |
| `cancelCardPurchase` | **Cancela uma compra no cartão pela `reference`** (ex: `"ORDER-42"`). Busca **todas as parcelas** com aquela `reference` (compras parceladas) e, para cada uma: (1) calcula quanto da parcela já foi pago (proporcional ao `paidAmount`/`totalAmount` da fatura; parcelas em fatura `PAID` contam como 100% pagas, em fatura `OPEN` contam como 0%), (2) deleta o `CardPurchase`, (3) decrementa o `totalAmount` da fatura pelo valor da parcela e o `paidAmount` pelo valor já pago, (4) reconcilia o status da fatura. Ao fim, restaura o `availableLimit` do cartão pela **soma das parcelas ainda não pagas** (limitado pelo `creditLimit`) e dispara um `issueRefund` via PIX pela **soma já paga** (se for > 0). Retorna o valor estornado em PIX. **Substitui o estorno PIX integral em compras de cartão.** |
| `applyCashback` | Crédito direto na conta do cliente vindo da conta `MERCHANT`. Usado pelo ecommerce para conceder 5% de cashback em compras no cartão para clientes `GOLD` (gera `Transaction` do tipo `REFUND` com descrição de cashback). |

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

Toda compra **à vista** no cartão chama `InvoiceService.getOrCreateOpenInvoice(card)` e gera **um único** `CardPurchase` na fatura `OPEN` atual (criando-a se não existir). Após o fechamento, novas compras vão para a próxima fatura.

### Parcelamento de compras no cartão

Compras no cartão podem ser parceladas em **1 a 12 vezes sem juros**. Cada parcela vira um `CardPurchase` independente, vinculado à fatura `OPEN` do mês correspondente:

- A 1ª parcela cai na fatura corrente (`getOrCreateOpenInvoice(card)`).
- A 2ª parcela cai na fatura do mês seguinte (`getOrCreateOpenInvoice(card, refMonth.plusMonths(1))`), criando-a se necessário.
- E assim por diante até a N-ésima parcela.

Todas as parcelas compartilham:

- Mesma `reference` (ex: `"ORDER-42"`) — usada para localizar todas no cancelamento.
- Mesmo `installmentGroupId` (UUID) — usado para agrupá-las em consultas/relatórios.
- `installmentNumber` / `installmentTotal` para indicar `2/6`, `3/6` etc.

O valor por parcela é `amount.divide(installments, 2, RoundingMode.DOWN)`; o resto da divisão é somado à 1ª parcela, garantindo que `Σ parcelas == amount`.

No momento da compra:

- O `availableLimit` é decrementado pelo **valor total da compra** (não pelo valor de uma parcela).
- A conta `MERCHANT` é creditada pelo **valor total**, imediatamente (o banco emissor financia o parcelamento).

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

**Estorno — depende do meio de pagamento original:**

Para pedidos pagos via **PIX**, o estorno é um PIX da empresa para o cliente, pelo valor total:

```
empresa ──[R$ X]──> cliente   (descrição: "Estorno do pedido ORDER-X")
```

Para pedidos pagos no **cartão de crédito**, o estorno **cancela a compra** em vez de emitir um PIX integral. O `cancelCardPurchase(reference, description)`:

1. Localiza **todas** as parcelas com aquela `reference` (uma só, em compras à vista; N, em parceladas).
2. Para cada parcela: deleta o `CardPurchase` e desfaz seu valor da fatura (`totalAmount -= amount`, `paidAmount -= amount * paidRatio`). Faturas que ficam com `totalAmount` zerado ou totalmente quitadas são reconciliadas para `PAID`.
3. Restaura o `availableLimit` do cartão pela soma das parcelas que **ainda não tinham sido pagas** (limitado pelo `creditLimit`).
4. Apenas o **valor já pago** (parcelas em fatura `PAID`, ou a fração proporcional ao `paidAmount` de uma fatura parcial) é devolvido ao cliente via PIX (`issueRefund`).

```
no momento do cancelamento:
    [banco emissor] ←─[R$ não-pago]── compra deletada    (limite volta)
    empresa ──[R$ já-pago]──> cliente                    (PIX, só se > 0)
```

Em compras inteiramente dentro de uma fatura ainda `OPEN` (caso comum: cancelamento no mesmo mês da compra), **nenhum dinheiro se move** — o cartão simplesmente volta a ter o limite liberado e a fatura volta ao estado anterior. Isso espelha o comportamento real do mercado, em que cancelar uma compra antes do fechamento da fatura simplesmente "some" do extrato.

Em compras parceladas que já tiveram faturas pagas, o cliente recebe um PIX correspondente exatamente ao que ele já pagou daquela compra; o que faltava pagar simplesmente desaparece da fatura.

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

- **`ecommerce`** — usa `BankingFacade` para `createPaymentRequest` (gera código PIX no checkout), `chargeCard` (pagamento síncrono via cartão, à vista ou parcelado em até 12x), `cancelCardPurchase` (estorno de pedidos pagos no cartão), `issueRefund` (estorno de pedidos pagos via PIX e da parte já paga de compras parceladas) e `applyCashback` (5% de cashback para clientes `GOLD` que pagam com cartão).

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
