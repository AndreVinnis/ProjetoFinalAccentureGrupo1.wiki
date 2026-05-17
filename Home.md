# Projeto Final — Academia Java | Accenture

> **Nota do Projeto:** Esta aplicação foi desenvolvida como projeto de conclusão da **Academia Java**, um programa de formação técnica promovido pela **Accenture BR**.

Este projeto consiste em uma aplicação integrada que une um **sistema de e-commerce** a um **módulo bancário simplificado**. A solução permite que o sistema bancário gerencie contas e saldos fictícios, enquanto o e-commerce processa produtos, carrinhos e pedidos. A integração garante que o pagamento das mercadorias ocorra mediante o débito direto no saldo do usuário dentro do ecossistema bancário.

## 🛠 Tecnologias e Ferramentas (Stack)

O projeto utiliza tecnologias modernas do ecossistema Java para garantir escalabilidade e segurança:

* **Linguagem:** Java 21
* **Framework Base:** Spring Boot 4.x
* **Segurança:** Spring Security + JWT (JSON Web Token)
* **Persistência de Dados:** Spring Data JPA
* **Mensageria:** RabbitMQ (utilizado para o envio assíncrono de e-mails de confirmação)
* **Bancos de Dados:** * H2 (Ambiente de desenvolvimento)
* **Gerenciamento de Dependências:** Maven
* **Testes:** JUnit 5 e Mockito para testes unitários e de integração

## 👥 Equipe e Cronograma

* **Composição:** 4 Integrantes
* [André Vinícius Barros Macambira](https://github.com/AndreVinnis)
* [Andrey](https://github.com/Aster240)
* [Antônio Hortêncio Batista Rocha de Queiroga](https://github.com/antoniohortencio)
* [Cainã Moura Araújo](https://github.com/CMouraAraujo)
* **Prazo de Execução:** 15 dias de desenvolvimento intensivo (Sprints curtas)

## 📖 Documentação (Páginas da Wiki)

Para entender melhor os detalhes técnicos, acesse as seções abaixo:

1.  [**Arquitetura do Sistema**](https://github.com/AndreVinnis/ProjetoFinalAccentureGrupo1/wiki/Arquitetura) — Detalhes sobre as decisões arquiteturais, separação em módulos e protocolos de comunicação interna.
2.  [**Modelagem do Módulo Auth**](https://github.com/AndreVinnis/ProjetoFinalAccentureGrupo1/wiki/Modulo‐Auth) — Diagramas de classes, fluxo de autenticação e atribuição de responsabilidades.
3.  [**Modelagem do Módulo Bancário**](https://github.com/AndreVinnis/ProjetoFinalAccentureGrupo1/wiki/Modulo‐Banking) — Diagramas de classes, fluxo de autenticação e atribuição de responsabilidades.
4.  [**Modelagem do Módulo Ecommerce**](https://github.com/AndreVinnis/ProjetoFinalAccentureGrupo1/wiki/Modulo‐Ecommerce) — Diagramas de classes, fluxo de autenticação e atribuição de responsabilidades.
5.  [**Modelagem do Módulo Mensageria**](https://github.com/AndreVinnis/ProjetoFinalAccentureGrupo1/wiki/Modulo‐Mensageria) — Diagramas de classes, fluxo de autenticação e atribuição de responsabilidades.

---
_⚠️ Esta wiki está em constante atualização e será expandida conforme o refinamento do projeto._