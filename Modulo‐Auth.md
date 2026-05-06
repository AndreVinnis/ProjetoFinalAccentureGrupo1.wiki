# Módulo Auth

Módulo responsável pela **identidade e autenticação** dos usuários. Não conhece nada sobre carrinho, pedido, conta bancária ou saldo — sua única função é autenticar e identificar pessoas no sistema.

## Estrutura interna

```
com.grupo.projeto.auth
├── api          ← UserFacade, UserInfo (público para outros módulos)
├── controller   ← AuthController (só os controllers)
├── dto          ← RegisterRequest, LoginRequest, AuthResponse
├── service      ← AuthService
├── repository   ← UserRepository
├── domain        ← User, Role
└── security     ← JwtService, filters, configs
```

## Classes principais

### Domínio

**`User`** (entidade JPA)

Concentra os dados de **identidade** da pessoa — informações que tanto o módulo banking quanto o ecommerce precisam consumir.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único |
| `name` | `String` | Nome completo |
| `email` | `String` | E-mail (único) |
| `cpf` | `String` | CPF (único) |
| `birthDate` | `LocalDate` | Data de nascimento |
| `passwordHash` | `String` | Hash BCrypt da senha |
| `roles` | `Set<Role>` | Conjunto de roles do usuário (pode ter múltiplas) |
| `active` | `boolean` | Se a conta está ativa |
| `createdAt` | `Instant` | Data/hora do cadastro |
| `updatedAt` | `Instant` | Data/hora da última atualização |
| `updatedAt` | `Instant` | Data/hora do cadastro |

**`Role`** (enum)

| Valor | Descrição |
|---|---|
| `CUSTOMER` | Pessoa comum: pode comprar no e-commerce e movimentar a própria conta bancária. |
| `ECOMMERCE_ADMIN` | Administrador do e-commerce: gerencia produtos, vê todos os pedidos. |
| `BANKING_ADMIN` | Administrador do banco: gerencia contas, vê todas as transações. |

Um usuário pode ter qualquer combinação dessas roles. Exemplos:

- `{CUSTOMER}` — cliente comum.
- `{BANKING_ADMIN}` — funcionário do banco que não compra no e-commerce.
- `{CUSTOMER, ECOMMERCE_ADMIN}` — cliente que também administra o catálogo.
- `{CUSTOMER, ECOMMERCE_ADMIN, BANKING_ADMIN}` — super administrador.

### Persistência das roles

As roles são armazenadas em uma tabela auxiliar `user_roles (user_id, role)` via `@ElementCollection`:

```java
@ElementCollection(fetch = FetchType.EAGER)
@CollectionTable(name = "user_roles",
                 joinColumns = @JoinColumn(name = "user_id"))
@Column(name = "role")
@Enumerated(EnumType.STRING)
private Set<Role> roles = new HashSet<>();
```

### Aplicação

**`AuthService`** — orquestra registro e login. Depende de `UserRepository`, `JwtService` e `PasswordEncoder`.

- `register(RegisterRequest): AuthResponse` — valida unicidade do e-mail, gera hash da senha, persiste o `User`, gera JWT e retorna.
- `login(LoginRequest): AuthResponse` — busca usuário por e-mail, compara hash da senha, gera JWT e retorna.

**`UserRepository`** — interface Spring Data JPA com `findByEmail`, `existsByEmail` e `findById`.

### Web

**`AuthController`** — expõe os endpoints públicos:

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/auth/register` | Registra novo usuário |
| `POST` | `/auth/login` | Autentica e retorna JWT |

DTOs: `RegisterRequest`, `LoginRequest`, `AuthResponse` (contém o token, userId, name e o conjunto de roles).

### Segurança

**`JwtService`** — gera, valida e extrai informações do JWT (`generateToken`, `extractUserId`, `isValid`).

**`JwtAuthenticationFilter`** — filtro do Spring Security que intercepta toda requisição, lê o header `Authorization`, valida o token e popula o `SecurityContext`.

**`CustomUserDetailsService`** — implementação de `UserDetailsService`. Ensina o Spring Security a carregar um `User` a partir do e-mail, usando o `UserRepository`.

**`SecurityConfig`** — configura o `SecurityFilterChain`, registra o `JwtAuthenticationFilter` e define o `PasswordEncoder` (BCrypt).

### API pública

Outros módulos enxergam apenas estas três classes:

**`UserFacade`** (interface) — única porta de entrada para o módulo `auth`.

```java
public interface UserFacade {
    UserInfo findById(Long userId);
    boolean exists(Long userId);
}
```

**`UserFacadeImpl`** — implementação da facade. Usa o `UserRepository` internamente e converte `User` em `UserInfo`.

**`UserInfo`** (record) — representação pública do usuário, sem dados sensíveis.

```java
public record UserInfo(Long id, String name, String email) {}
```

## Decisões importantes

### Por que separar `User` de `UserInfo`

A entidade `User` contém `passwordHash` e outros dados sensíveis. O `UserInfo` é a versão pública, imutável, contendo apenas o que é seguro outros módulos verem. Essa separação evita vazamento acidental de dados sensíveis entre contextos.

### Por que existe `CustomUserDetailsService`

Como o identificador de login é o e-mail (não o username padrão do Spring), precisamos ensinar o Spring Security a carregar um usuário a partir do e-mail. Essa classe faz exatamente isso, usando o `UserRepository`.

### Por que outros módulos só importam `UserFacade`

Manter a regra de "ninguém importa entidades de outro módulo" preserva a modularidade. O `auth` controla totalmente sua representação interna, e pode evoluir o `User` sem quebrar `banking` ou `ecommerce`.

### Por que `Set<Role>` em vez de `Role` única

A aplicação tem dois contextos administrativos independentes (banco e e-commerce). Permitir múltiplas roles por usuário possibilita:

- Um administrador exclusivo de um contexto (ex: funcionário do banco que não opera no e-commerce).
- Combinações reais (ex: cliente comum que também administra o catálogo).
- Endpoints protegidos por role específica de cada contexto, sem que uma role de admin "global" tenha acesso indiscriminado a tudo.

## Controle de acesso por contexto

Cada controller usa `@PreAuthorize` apontando para a role do seu próprio contexto:

```java
// ecommerce
@PostMapping("/products")
@PreAuthorize("hasRole('ECOMMERCE_ADMIN')")
public Product create(@RequestBody ProductRequest req) { ... }

// banking
@GetMapping("/accounts")
@PreAuthorize("hasRole('BANKING_ADMIN')")
public List<AccountSummary> listAll() { ... }
```

Um usuário com `BANKING_ADMIN` mas sem `ECOMMERCE_ADMIN` recebe **403 Forbidden** ao tentar criar produto. Cada contexto blinda seus próprios endpoints administrativos.

## Cadastro e criação de admins

- **`POST /auth/register`** (público) — cria um usuário com role `{CUSTOMER}`. É o cadastro padrão de cliente.
- **`POST /admin/users`** (protegido) — endpoint para criação de outros tipos de usuário (admins). Requer autenticação com role administrativa apropriada, ou pode ser feito via *seed* no banco de dados na inicialização.

## Criação eager de Customer e AccountHolder

A criação automática de `Customer` (ecommerce) e `AccountHolder` (banking) ocorre **somente se o usuário possuir a role `CUSTOMER`**. Admins puros (apenas `BANKING_ADMIN` ou `ECOMMERCE_ADMIN`) não recebem essas entidades, pois não são clientes do sistema.

## Fluxo de autenticação

1. Cliente faz `POST /auth/login` com `email` e `password`.
2. `AuthController` chama `AuthService.login`.
3. `AuthService` busca o `User` pelo e-mail e valida o hash da senha com o `PasswordEncoder`.
4. Se válido, `JwtService.generateToken(user)` cria um token contendo `userId` e o conjunto de `roles`.
5. Controller retorna `AuthResponse` com o token.
6. Em requisições subsequentes, o cliente envia o header `Authorization: Bearer <token>`.
7. `JwtAuthenticationFilter` intercepta, valida o token e popula o `SecurityContext` com o `userId` e as `roles` (convertidas em `GrantedAuthority`).
8. Endpoints protegidos usam `@PreAuthorize("hasRole('...')")` ou extraem o `userId` do contexto.
