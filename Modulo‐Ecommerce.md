# Módulo Ecommerce

Módulo responsável pelo **domínio de e-commerce**. Gerencia clientes, catálogo de produtos, categorias, carrinhos, reservas, pedidos, descontos e fluxo de checkout. Consome o `BankingFacade` para processar pagamentos e estornos, e o `UserFacade` para validar usuários.

## Estrutura interna

```
com.grupo.projeto.ecommerce
├── controller   ← ProductController, CartController, OrderController, SavedCardController, AdminProductController, AdminCategoryController, AdminOrderController
├── dto          ← ProductRequest/Response, CategoryRequest/Response, AddItemRequest, CheckoutRequest, OrderResponse, RegisterCardRequest, SavedCardResponse, etc.
├── service      ← CustomerService, CategoryService, ProductService, CartService, OrderService, SavedCardService, DiscountService, OrderLifecycleScheduler
├── repository   ← CustomerRepository, CategoryRepository, ProductRepository, CartRepository, CartItemRepository, OrderRepository, OrderItemRepository, OrderDiscountRepository, SavedCardRepository
├── domain       ← Customer, Category, Product, Cart, CartItem, Order, OrderItem, OrderDiscount, SavedCard + enums
├── discount     ← DiscountRule (interface), OrderTotalDiscountRule, CategoryQuantityDiscountRule, DiscountApplication
└── listener     ← UserRegisteredListener, PaymentReceivedListener, PaymentExpiredListener
```

## Modelo de domínio

### `Customer`

Representa o usuário enquanto cliente do e-commerce. Vinculado ao `User` do `auth` via `userId`.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `userId` | `Long` | Referência ao `User` do auth |
| `quantityPurchases` | `int` | Soma do total de compras |
| `tier` | `CustomerTier` | Tier do cliente |
| `shippingAddress` | `String` | Endereço de entrega |
| `phone` | `String` | Telefone |
| `createdAt` | `Instant` | Data de criação |

### `CustomerTier` (enum)

| Valor | Benefícios |
|---|---|
| `BRONZE` | Sem benefícios |
| `SILVER` | 5% de desconto em pagamentos PIX |
| `GOLD` | 10% de desconto em pagamentos PIX + 5% de cashback em pagamentos no cartão |

### `Category`

Categoria de produto. Pré-cadastradas via seed na inicialização. Cada produto pertence a **uma única categoria** (1-para-1).

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `name` | `String` | Nome (único) |
| `description` | `String` | Descrição |

### `Product`

Produto do catálogo. Possui dois campos de estoque para o fluxo de reserva.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `category` | `Category` | Categoria |
| `name` | `String` | Nome |
| `description` | `String` | Descrição |
| `price` | `BigDecimal` | Preço unitário |
| `totalStock` | `int` | Inventário físico total |
| `reservedStock` | `int` | Quantidade atualmente reservada em carrinhos |
| `active` | `boolean` | Se aparece no catálogo |
| `createdAt` | `Instant` | Data de criação |

O **estoque disponível** é derivado: `availableStock = totalStock - reservedStock`. É o que o cliente vê no catálogo.

### `Cart`

Carrinho de compras. Funciona como uma **máquina de estado** com quatro fases.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `customerId` | `Long` | Cliente dono do carrinho |
| `status` | `CartStatus` | `ACTIVE`, `RESERVED`, `CONVERTED` ou `CANCELLED` |
| `createdAt` | `Instant` | Data de criação |
| `reservedAt` | `Instant` | Quando virou `RESERVED` |

**`CartStatus`** (enum):

| Valor | Significado |
|---|---|
| `ACTIVE` | Carrinho aberto, recebe e remove itens livremente. Estoque do produto não é tocado. |
| `RESERVED` | Carrinho fechado, itens reservados no estoque. Imutável até pagar ou cancelar. |
| `CONVERTED` | Pagamento foi feito; carrinho virou um `Order`. |
| `CANCELLED` | Reserva cancelada antes do pagamento; estoque devolvido para `available`. |

### `CartItem`

Item de um carrinho.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `cart` | `Cart` | Carrinho |
| `product` | `Product` | Produto |
| `quantity` | `int` | Quantidade |
| `unitPrice` | `BigDecimal` | Preço unitário no momento da adição (cache) |

### `Order`

Pedido finalizado. Criado quando o pagamento é processado com sucesso.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `customerId` | `Long` | Cliente do pedido |
| `status` | `OrderStatus` | Estado atual do pedido |
| `paymentMethod` | `PaymentMethod` | `PIX` ou `CREDIT_CARD` |
| `subtotal` | `BigDecimal` | Soma dos itens antes de descontos |
| `discountTotal` | `BigDecimal` | Soma dos descontos aplicados |
| `totalAmount` | `BigDecimal` | Valor final pago (`subtotal - discountTotal`) |
| `createdAt` | `Instant` | Data de criação |
| `paidAt` | `Instant` | Quando foi pago |
| `shippedAt` | `Instant` | Quando virou `SHIPPED` |
| `deliveredAt` | `Instant` | Quando virou `DELIVERED` |
| `cancelledAt` | `Instant` | Quando foi cancelado |

**`OrderStatus`** (enum):

| Valor | Significado |
|---|---|
| `PENDING` | Aguardando confirmação do pagamento PIX (cobrança gerada, código entregue ao cliente). |
| `PAID` | Pago e aguardando envio. |
| `SHIPPED` | Saiu para entrega (1 dia após `PAID`). |
| `DELIVERED` | Entregue ao cliente (5 dias após `SHIPPED`). |
| `CANCELLED` | Cancelado pelo cliente, ou pela expiração de uma cobrança PIX (após 30 min sem pagamento). |
| `FAILED` | Pagamento falhou (erro técnico, cartão recusado, etc.). |

**`PaymentMethod`** (enum): `PIX`, `CREDIT_CARD`.

### `OrderItem`

Item de um pedido. **Não tem `@ManyToOne Product`** — usa `productId` + snapshot dos dados do produto, garantindo que o pedido sobreviva a mudanças no catálogo.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `order` | `Order` | Pedido |
| `productId` | `Long` | Referência ao produto |
| `productName` | `String` | Snapshot do nome no momento da compra |
| `quantity` | `int` | Quantidade |
| `unitPrice` | `BigDecimal` | Snapshot do preço no momento da compra |

### `OrderDiscount`

Cada desconto aplicado a um pedido vira um registro auditável.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador |
| `order` | `Order` | Pedido |
| `ruleName` | `String` | Identificador da regra (ex: `"ORDER_TOTAL_5_PERCENT"`) |
| `description` | `String` | Descrição amigável (ex: `"Desconto de 5% por compra acima de R$ 500"`) |
| `amount` | `BigDecimal` | Valor abatido |

### `SavedCard`

Cartão de crédito **salvo pelo cliente para uso futuro**. O ecommerce **não armazena o número completo nem o CVV** — apenas referência ao cartão real (que vive no banking) e os 4 últimos dígitos para exibição.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador no ecommerce |
| `customer` | `Customer` | Dono do cartão salvo |
| `bankingCardId` | `Long` | ID do cartão **no módulo banking** (retornado por `bankingFacade.verifyCard`) |
| `last4Digits` | `String` | Últimos 4 dígitos do número, para identificação visual (ex: `"1234"`) |
| `holderName` | `String` | Nome do titular (opcional, ajuda na exibição) |
| `createdAt` | `Instant` | Quando foi cadastrado |

**Por que esse desenho:**

- **Segurança** — número completo e CVV nunca ficam armazenados no ecommerce. Se o banco do ecommerce vazar, o atacante só pega `bankingCardId` + 4 dígitos, que isolados não permitem fazer compras.
- **Realismo** — é exatamente o "tokenization" que gateways reais (Stripe, MercadoPago, PagSeguro) fazem. O comerciante guarda um token opaco, não o cartão.
- **UX** — o usuário cadastra o cartão **uma vez** e depois só seleciona pelo final do número + redigita o CVV. Não precisa digitar 16 dígitos toda compra.

## Serviços

### `CustomerService`

Gerencia a entidade `Customer`. Métodos: `createCustomer(userId, address, phone)`, `findByUserId(userId)`. Também gerencia progressão de categoria do cliente baseada na quantidade de compras concluídas.

- `incrementCompletedOrders(customerId)` — incrementa contador e recalcula tier
- `recalculateTier(customer)` — aplica regras BRONZE/SILVER/GOLD

### `CategoryService`

Consultas e operações administrativas. Métodos: `list()`, `findById(id)`, `create(...)`.

### `ProductService`

CRUD de produtos e gestão do estoque com reserva.

Métodos principais:
- `list(filters, Pageable)` — busca paginada com filtros de categoria/preço.
- `findById(id)` — detalhe do produto.
- `createProduct(...)` / `updateProduct(...)` / `deactivate(id)` — admin.
- `restock(id, qty)` — admin reabastece o `totalStock`.
- `reserveStock(productId, qty)` — incrementa `reservedStock` (chamado pelo `CartService.reserve`).
- `releaseReservation(productId, qty)` — decrementa `reservedStock` (cancelamento de reserva ou pedido).
- `consumeReserved(productId, qty)` — decrementa `totalStock` e `reservedStock` (chamado no checkout pago).

### `CartService`

Orquestra o ciclo do carrinho.

Métodos principais:
- `getOrCreateActiveCart(customerId)` — retorna o carrinho `ACTIVE` ou cria um novo.
- `addItem(customerId, productId, qty)` — só permitido em `ACTIVE`.
- `removeItem(customerId, itemId)` — só permitido em `ACTIVE`.
- `reserve(customerId)` — transição `ACTIVE` → `RESERVED`. Chama `productService.reserveStock` para cada item.
- `cancelReservation(customerId)` — transição `RESERVED` → `CANCELLED`. Devolve estoque via `productService.releaseReservation`.

### `OrderService`

Orquestra checkout, confirmação de pagamento PIX e cancelamento. Núcleo do fluxo financeiro do e-commerce.

Métodos principais:
- `checkoutPix(customerId)` — exige `Cart` em `RESERVED`. Calcula descontos, chama `bankingFacade.createPaymentRequest(totalAmount, ...)`, cria `Order` `PENDING` e retorna `{ orderId, code, expiresAt }`. O carrinho continua em `RESERVED` (estoque ainda não é consumido); a confirmação fica a cargo de `confirmPaidByPix` (via listener) ou `cancelByPixExpiration` (via listener de expiração).
- `checkoutCard(customerId, savedCardId, cvv, installments)` — exige `Cart` em `RESERVED`. Aceita `installments` de **1 a 12** (default 1). Busca o `SavedCard` pelo id (validando que pertence ao cliente) e chama `bankingFacade.chargeCard(bankingCardId, totalAmount, cvv, descricao, "ORDER-X", installments)` de forma síncrona. Em caso de sucesso cria `Order` `PAID`, consome o estoque reservado, marca o `Cart` como `CONVERTED`, aplica cashback de 5% via `bankingFacade.applyCashback` se o cliente for `GOLD`, e publica `OrderPaidEvent`. Em caso de falha do banking, a exceção propaga e o `@Transactional` faz rollback — o carrinho permanece em `RESERVED` para nova tentativa.
- `listCardInstallments(customerEmail): List<InstallmentOptionResponse>` — simula as opções de parcelamento para o carrinho atual. Retorna 12 itens (de 1x a 12x), cada um com `{ installments, installmentAmount, totalAmount, label }`. O `installmentAmount` é simulado com `RoundingMode.HALF_EVEN` apenas para exibição; o cálculo real das parcelas é feito pelo banking no `chargeCard`. O label é `"A vista - R$ X"` para 1x e `"Nx de R$ Y sem juros"` para N > 1.
- `confirmPaidByPix(reference, payerUserId)` — chamado pelo listener quando o `PaymentReceivedEvent` chega. Marca `Order` `PENDING` como `PAID`, consome estoque reservado, marca `Cart` como `CONVERTED`, publica `OrderPaidEvent`.
- `cancelByPixExpiration(reference)` — chamado pelo listener quando o `PaymentExpiredEvent` chega. Marca `Order` `PENDING` como `CANCELLED`, devolve estoque, marca `Cart` como `CANCELLED`, publica `OrderCancelledEvent`.
- `cancel(orderId, customerEmail)` — cancelamento manual pelo cliente. Permitido se `status == PAID` (antes do envio) ou `status == PENDING` (cobrança ainda aguardando). Marca como `CANCELLED`, devolve estoque. Se estava `PENDING`, chama `bankingFacade.cancelPaymentRequest` (sem movimento financeiro). Se estava `PAID`, delega para `refundPaidOrder`: pagamentos em **PIX** chamam `bankingFacade.issueRefund` (PIX integral, valor total do pedido); pagamentos no **cartão de crédito** chamam `bankingFacade.cancelCardPurchase`, que cancela as parcelas no banking e devolve via PIX **apenas o que o cliente já tinha pago em fatura** (pode ser zero, se a 1ª fatura ainda estiver aberta). Publica `OrderCancelledEvent` com `refundIssued = (valorEstornado > 0)`.
- `transitionToShipped(order)` / `transitionToDelivered(order)` — chamados pelo scheduler.

### `DiscountService`

Aplica todas as regras de desconto registradas. Recebe a lista de regras via injeção (Strategy pattern).

```java
public class DiscountService {
    private final List<DiscountRule> rules;

    public List<DiscountApplication> applyAll(List<CartItem> items) {
        return rules.stream()
            .map(r -> r.apply(items))
            .flatMap(Optional::stream)
            .toList();
    }
}
```

### `SavedCardService`

Gerencia os cartões salvos pelo cliente. Antes de persistir um cartão, **delega a validação ao banking** via `bankingFacade.verifyCard`, garantindo que o cartão informado realmente existe e está válido.

Métodos principais:

- `registerCard(customerId, cardNumber, cvv, expirationMonth, expirationYear)` — chama `bankingFacade.verifyCard(cardNumber, cvv, expirationMonth, expirationYear)`. Se válido, recebe o `bankingCardId` e persiste um `SavedCard` com `last4Digits = cardNumber.substring(cardNumber.length() - 4)`. Se inválido, propaga a exception lançada pelo banking. **Nunca armazena o número completo nem o CVV.**
- `listByCustomer(customerId): List<SavedCardResponse>` — lista os cartões salvos do cliente, mostrando só `id`, `last4Digits` e `holderName`.
- `delete(customerId, savedCardId)` — remove um cartão salvo (sem afetar o cartão no banking).
- `findByIdAndCustomer(savedCardId, customerId): SavedCard` — usado pelo `OrderService.checkoutCard` pra obter o `bankingCardId` na hora do pagamento. Valida que o cartão pertence ao cliente que está pagando (segurança contra "pagar com cartão alheio").

### `OrderLifecycleScheduler`

Avança os estados dos pedidos automaticamente. Mesma estratégia de robustez do `BillingScheduler` do `banking`: lógica idempotente + três gatilhos.

Métodos principais:
- `runDailyLifecycle()` — para cada pedido, avalia se deve transicionar.

## Regras de desconto (`DiscountRule`)

Implementa o **Strategy pattern**: cada regra é uma classe que implementa `DiscountRule`.

```java
public interface DiscountRule {
    Optional<DiscountApplication> apply(Customer customer, List<CartItem> items, PaymentMethod paymentMethod);
}

public record DiscountApplication(String ruleName, String description, BigDecimal amount) {}
```

Regras iniciais:

| Regra | Condição | Desconto |
|---|---|---|
| `OrderTotalDiscountRule` | `subtotal > R$ 500` | 5% no total do pedido |
| `CategoryQuantityDiscountRule` | 3+ itens da mesma categoria | X% sobre os itens dessa categoria |

**Os descontos são cumulativos:** se um pedido bate as duas regras, ambos os descontos são aplicados. O `DiscountService` simplesmente acumula.

Adicionar uma nova regra é **abrir uma classe nova** que implementa `DiscountRule` — sem mexer em nada existente. O Spring injeta automaticamente todas as implementações na lista do `DiscountService`.

## Controllers

### Endpoints públicos

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/products` | Lista produtos (paginado, filtrável) |
| `GET` | `/products/{id}` | Detalhe do produto |
| `GET` | `/categories` | Lista categorias |

### Endpoints do usuário (`CUSTOMER`)

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/cart` | Carrinho atual |
| `POST` | `/cart/items` | Adiciona item ao carrinho |
| `DELETE` | `/cart/items/{id}` | Remove item |
| `POST` | `/cart/reserve` | Reserva o carrinho (transição para `RESERVED`) |
| `POST` | `/cart/cancel-reservation` | Cancela a reserva |
| `POST` | `/orders/checkout/pix` | Finaliza o pagamento via PIX. Sem body. Resposta: `{ orderId, code, expiresAt }`. |
| `POST` | `/orders/checkout/card` | Finaliza o pagamento no cartão de crédito. Body: `{ savedCardId, cvv, installments }` (`installments` opcional, 1-12, default 1). Síncrono — retorna o `Order` já `PAID` ou propaga a exceção do banking. |
| `GET` | `/orders/checkout/card/installments` | Lista as opções de parcelamento (1x a 12x) simuladas sobre o subtotal do carrinho atual. Útil para o front exibir o seletor de parcelas. |
| `GET` | `/orders` | Histórico de pedidos do usuário |
| `GET` | `/orders/{id}` | Detalhe do pedido |
| `POST` | `/orders/{id}/cancel` | Cancela e estorna |
| `POST` | `/cards` | Cadastra um novo cartão. Body: `{ cardNumber, cvv, expirationMonth, expirationYear }`. Valida no banking via `verifyCard`. Armazena somente `bankingCardId` + `last4Digits`. |
| `GET` | `/cards` | Lista cartões salvos do cliente (id, últimos 4 dígitos, nome do titular) |
| `DELETE` | `/cards/{id}` | Remove um cartão salvo (não apaga no banking, só desfaz o vínculo local) |

### Endpoints administrativos (`ECOMMERCE_ADMIN`)

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/admin/products` | Cria produto |
| `PUT` | `/admin/products/{id}` | Atualiza produto |
| `POST` | `/admin/products/{id}/restock` | Reabastece estoque |
| `POST` | `/admin/products/{id}/deactivate` | Desativa do catálogo |
| `POST` | `/admin/categories` | Cria categoria |
| `GET` | `/admin/orders` | Lista todos os pedidos |
| `POST` | `/admin/orders/run-lifecycle` | Força ciclo de transições (demo) |

Todos os endpoints administrativos protegidos com `@PreAuthorize("hasRole('ECOMMERCE_ADMIN')")`.

## Regras de negócio importantes

### Fluxo obrigatório: carrinho → reserva → pagamento

O pagamento só é aceito sobre um carrinho em estado `RESERVED`. Tentar fazer checkout em um carrinho `ACTIVE` resulta em erro. Isso força a sequência correta e evita race conditions de estoque.

### Estoque com reserva

- Adicionar ao carrinho **não** afeta o estoque.
- Reservar o carrinho move quantidades de `available` para `reserved` (incrementa `reservedStock`).
- Pagar consome do `reserved` e decrementa o `total` (decrementa ambos).
- Cancelar reserva ou pedido devolve para `available` (decrementa `reservedStock`).

### Snapshot em `OrderItem`

`OrderItem` guarda `productName` e `unitPrice` no momento da compra. Mudanças posteriores no catálogo (renomear, alterar preço) não afetam pedidos antigos.

### Descontos cumulativos

Se um pedido bate múltiplas regras, todos os descontos somam. Cada um vira um `OrderDiscount` separado para auditoria.

### Cancelamento e estorno

- Cliente pode cancelar pedido se `status == PAID` (antes do envio) ou `status == PENDING` (cobrança PIX ainda não paga).
- Em pedidos `PENDING`: dispara `bankingFacade.cancelPaymentRequest("ORDER-X")`. Como não houve movimentação de dinheiro, não há estorno — só cancelamento da cobrança.
- Em pedidos `PAID` via **PIX**: dispara `bankingFacade.issueRefund(userId, totalAmount, "ORDER-X", ...)`. PIX integral da empresa para o cliente.
- Em pedidos `PAID` via **cartão de crédito**: dispara `bankingFacade.cancelCardPurchase("ORDER-X", ...)`. **Não emite mais um PIX integral.** O banking apaga as parcelas das faturas, devolve `availableLimit` na parte não paga e devolve via PIX apenas a parte que o cliente já havia quitado em fatura (que pode ser zero). O `OrderCancelledEvent` carrega `refundIssued = true` se algum valor foi estornado em PIX, e `refundIssued = false` se o cancelamento se resolveu integralmente no limite do cartão.
- Em todos os casos, o estoque é devolvido (`releaseReservation` para `PENDING`, `restock` para `PAID`) e o `Cart` é tratado conforme a situação.

### Fluxo PIX assíncrono e expiração

Pagamento via PIX é assíncrono em duas etapas: o checkout gera um código (cobrança no banking) e o pedido fica em `PENDING`. Quando o cliente paga no banking, o evento `PaymentReceivedEvent` faz o pedido virar `PAID`. Se 30 minutos passarem sem pagamento, o `PaymentExpiredEvent` cancela o pedido automaticamente, devolve o estoque e cancela o carrinho.

## Gestão de cartões salvos

### Cadastro de cartão (executado uma vez, fora do checkout)

```
1. Cliente preenche formulário no ecommerce:
     - cardNumber, cvv, expirationMonth, expirationYear

2. POST /cards (ecommerce)
     → SavedCardService.registerCard(...)

3. SavedCardService chama:
     Long cardId = bankingFacade.verifyCard(
         cardNumber, cvv, expirationMonth, expirationYear
     );

4. Banking faz:
     - Hash/encripta cardNumber e cvv
     - Procura CreditCard com numberHash igual
     - Compara cvvHash
     - Valida expiração e status (ACTIVE)
     - Se OK → retorna cardId
     - Se inválido → lança WrongCvvException / CardNotFoundException / CreditCardBlockedException

5. SavedCardService persiste:
     SavedCard {
         customer: ...,
         bankingCardId: cardId,
         last4Digits: cardNumber.substring(cardNumber.length() - 4),
         holderName: opcional
     }

6. Retorna 201 com SavedCardResponse (id, last4, holderName)
```

**Importante:** o `cardNumber` e `cvv` **nunca são persistidos** no ecommerce. Eles entram pelo DTO, são repassados ao banking, e descartados da memória ao fim da requisição.

### Listagem de cartões salvos (no momento do pagamento)

```
1. Cliente clica em "Pagar com cartão" no checkout
2. GET /cards
3. Retorna: [
     { id: 1, last4Digits: "1234", holderName: "Ana Silva" },
     { id: 2, last4Digits: "5678", holderName: "Ana Silva" }
   ]
4. Cliente seleciona um e redigita o CVV
```

## Fluxo de checkout

O fluxo se divide em dois caminhos conforme o método de pagamento.

### Fluxo síncrono — Cartão de crédito

> **Pré-requisito:** o cliente já deve ter cadastrado um cartão via `POST /cards` (ver "Gestão de cartões salvos" abaixo). No checkout, o cliente seleciona um dos cartões salvos pelos últimos 4 dígitos e redigita o CVV.

```
1. (Opcional) GET /orders/checkout/card/installments → front exibe seletor 1x..12x
2. POST /orders/checkout/card com body { savedCardId, cvv, installments }
   - installments é opcional; default = 1 (à vista). Aceita 1..12.
3. OrderService.checkoutCard(customerId, savedCardId, cvv, installments) abre @Transactional
4. Valida installments (1..12)
5. Carrega Cart com status RESERVED (ou lança exceção)
6. Calcula subtotal e (no fluxo atual) totalAmount = subtotal
7. savedCardService.findByIdAndCustomer(savedCardId, customerId) → pega o bankingCardId
8. bankingFacade.chargeCard(bankingCardId, totalAmount, cvv, "...", "ORDER-X", installments)
   → Banking cria 1 CardPurchase (à vista) ou N CardPurchases (parcelado), todos com a mesma reference e installmentGroupId, distribuídos pelas faturas dos próximos N meses
9. Se falhar: exceção propaga, rola back, carrinho continua RESERVED
10. Se OK:
   - Cria Order com status PAID (paidAt = now)
   - Copia itens para OrderItem (snapshot)
   - Aplica cashback de 5% via bankingFacade.applyCashback se o cliente for GOLD
   - productService.consumeReserved para cada item
   - Marca Cart como CONVERTED
   - Publica OrderPaidEvent
11. Commit
12. Listener AFTER_COMMIT publica no RabbitMQ → e-mail de confirmação
```

### Fluxo assíncrono — PIX

**Etapa 1: geração do código**

```
1. POST /orders/checkout/pix (sem body)
2. OrderService.checkoutPix(customerId) abre @Transactional
3. Carrega Cart com status RESERVED
4. Calcula subtotal e aplica descontos
5. totalAmount = subtotal - sum(discounts)
6. code = bankingFacade.createPaymentRequest(totalAmount, "Pedido X", "ORDER-X")
   → Banking cria PaymentRequest PENDING com expiresAt = now + 30 min
7. Cria Order com status PENDING
8. Salva itens e descontos como no caminho do cartão
9. Cart continua em RESERVED (estoque reservado, ainda não consumido)
10. Commit
11. Retorna { orderId, code, expiresAt } para o cliente
```

**Etapa 2: confirmação do pagamento**

```
1. Cliente vai ao banking e chama POST /banking/pix/pay com o code
2. Banking debita cliente, credita empresa, marca PaymentRequest como PAID
3. Banking publica PaymentReceivedEvent(reference, amount, payerUserId)
4. PaymentReceivedListener no ecommerce captura
5. OrderService.confirmPaidByPix("ORDER-X", payerUserId) abre @Transactional
6. Encontra Order PENDING com reference "ORDER-X"
7. Muda status para PAID, salva paidAt
8. productService.consumeReserved para cada item
9. Marca Cart como CONVERTED
10. Publica OrderPaidEvent
11. Commit
12. Listener AFTER_COMMIT publica no RabbitMQ → e-mail de confirmação
```

**Etapa 2 alternativa: expiração**

```
1. Banking scheduler detecta PaymentRequest com expiresAt < now
2. Marca como EXPIRED
3. Publica PaymentExpiredEvent(reference)
4. PaymentExpiredListener no ecommerce captura
5. OrderService.cancelByPixExpiration("ORDER-X") abre @Transactional
6. Encontra Order PENDING com reference "ORDER-X"
7. Muda status para CANCELLED
8. productService.releaseReservation para cada item (devolve estoque ao available)
9. Marca Cart como CANCELLED
10. Publica OrderCancelledEvent
11. Commit
12. Listener AFTER_COMMIT publica no RabbitMQ → e-mail "Sua reserva expirou"
```

## Ciclo de vida automatizado dos pedidos

Mesma estratégia do `BillingScheduler` do `banking`:

1. **`@Scheduled(cron = "0 0 2 * * *")`** — todo dia 2h da manhã.
2. **`@EventListener(ApplicationReadyEvent.class)`** — uma vez no startup, para recuperar dias perdidos.
3. **`POST /admin/orders/run-lifecycle`** — disparo manual para demo.

A cada execução, para cada pedido `PAID` com `paidAt > 1 dia` → `SHIPPED`. Para cada pedido `SHIPPED` com `shippedAt > 5 dias` → `DELIVERED`.

A lógica é declarativa (`if (today >= paidAt + 1 day)`), o que torna o scheduler idempotente: rodar duas vezes no mesmo dia é seguro, e rodar três dias atrasado processa tudo que ficou para trás.

## Implementações futuras (opcional)

### Auto-cancelamento de reservas após 3 dias

Carrinhos `RESERVED` por mais de 3 dias seriam automaticamente cancelados, devolvendo o estoque ao `available`. Um e-mail de aviso seria enviado 1 dia antes do cancelamento.

Implementação proposta:
- Campo `reservedAt` no `Cart` (já existe).
- Adição ao `OrderLifecycleScheduler`: a cada execução, busca carrinhos `RESERVED` com `reservedAt > 2 dias` → publica `ReservationExpiringEvent` → e-mail de aviso.
- Carrinhos com `reservedAt > 3 dias` → `cancelReservation()` automático → e-mail de confirmação.

## Integração com outros módulos

### Consome de

- **`auth`** (`UserFacade`) — valida `userId` ao criar `Customer`.
- **`banking`** (`BankingFacade`) — `createPaymentRequest`, `cancelPaymentRequest`, `verifyCard`, `chargeCard` (à vista e parcelado), `cancelCardPurchase` (estorno de pedidos pagos no cartão), `issueRefund` (estorno de pedidos PIX e da parte já paga de parceladas), `applyCashback` (5% para clientes `GOLD`).

### Eventos publicados

- `OrderPaidEvent` — pedido pago com sucesso.
- `OrderShippedEvent` — pedido enviado.
- `OrderDeliveredEvent` — pedido entregue.
- `OrderCancelledEvent` — pedido cancelado e estornado.
- `ReservationExpiringEvent` (futuro) — reserva prestes a expirar.

### Eventos consumidos

- `UserRegisteredEvent` (do `auth`) — dispara criação automática de `Customer` para usuários com role `CUSTOMER`.
- `PaymentReceivedEvent` (do `banking`) — dispara confirmação de pedido `PENDING` → `PAID` quando o PIX é pago.
- `PaymentExpiredEvent` (do `banking`) — dispara cancelamento de pedido `PENDING` → `CANCELLED` quando a cobrança PIX expira após 30 minutos.
