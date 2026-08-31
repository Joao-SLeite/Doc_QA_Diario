# QA Diário em Radioterapia — Documentação Técnica

Bem-vindo à documentação técnica do **Sistema de QA Diário em Radioterapia**. Este site reúne a
documentação de manutenção das três partes independentes do sistema:

<div class="grid cards" markdown>

-   :material-server:{ .lg .middle } **Backend QA Diário (API REST)**

    ---

    Google Apps Script + Google Sheets. Cada arquivo do backend explicado, os endpoints, o
    cálculo automático de Status Geral e tolerância do isocentro, e como adicionar uma nova
    coluna de dados.

    [:octicons-arrow-right-24: Ver documentação do backend](backend/index.md)

-   :material-shield-key:{ .lg .middle } **Autenticação Central (API)**

    ---

    Google Apps Script + Google Sheets, projeto separado. Login por usuário/senha, token
    assinado (HMAC-SHA256) compartilhado entre APIs, criação e reset de senha por um Admin.

    [:octicons-arrow-right-24: Ver documentação da API de Auth](auth-api/index.md)

-   :material-react:{ .lg .middle } **Frontend (React)**

    ---

    React 18 + TypeScript + Vite. Arquitetura em camadas, autenticação por sessão, campos
    preenchidos automaticamente (Data, Responsável, Status Geral), e como propagar uma mudança
    de planilha por todo o projeto.

    [:octicons-arrow-right-24: Ver documentação do frontend](frontend/index.md)

</div>

## Sobre o sistema

O sistema registra, diariamente, os testes de controle de qualidade (QA) realizados em dois
aceleradores lineares de radioterapia — **TrueBeam** e **Artiste** —, cobrindo condições
ambientais, testes de funcionalidades mecânicas e de segurança, e localização do isocentro
(IGRT), permitindo consulta histórica e visualização de tendências.

```mermaid
graph LR
    A[Frontend React] -- login usuário/senha --> B[API Central<br/>de Autenticação]
    B -- token assinado --> A
    A -- fetch/axios + token --> C[API REST<br/>QA Diário]
    C -- valida token localmente<br/>mesmo AUTH_SECRET --> C
    C -- leitura/escrita --> D[(Google Sheets<br/>QA Diário)]
    B -- leitura/escrita --> E[(Google Sheets<br/>Usuários)]
```

Um detalhe de arquitetura importante: a API do QA Diário **não chama** a API central a cada
requisição — ela valida o token localmente, recalculando a assinatura HMAC com o mesmo
`AUTH_SECRET` configurado nas duas APIs. Isso evita uma dependência de rede entre as duas APIs
em todo request. Veja mais em [Autenticação Central → Visão Geral](auth-api/index.md).

## Como usar esta documentação

- Se você precisa **entender o funcionamento interno da API do QA Diário**, ou **adicionar/
  renomear uma coluna**, comece pela seção [Backend QA Diário](backend/index.md).
- Se você precisa mexer em **login, criação de usuário ou reset de senha**, comece pela seção
  [Autenticação Central](auth-api/index.md).
- Se você precisa **entender onde uma coluna aparece no frontend**, comece pela seção
  [Frontend (React)](frontend/index.md) — ela inclui um
  [modelo de prompt de IA](frontend/prompt-ia.md) pronto para colar em um assistente de código.
- Use a busca (ícone de lupa no topo) para encontrar rapidamente o nome de um campo específico,
  como `"Pessão do Gás SF6"`.

!!! tip "Regra de ouro"
    Toda alteração de planilha (renomear ou adicionar coluna) deve ser feita **no backend
    primeiro** (`Config.gs`), e só depois propagada ao frontend (`models/Qa.ts`). Os nomes de
    campo precisam ser idênticos, caractere por caractere, nas duas pontas.

!!! warning "Dois backends diferentes, dois AUTH_SECRET iguais"
    O backend do QA Diário e a API central de Autenticação são **projetos Apps Script
    separados**, com URLs de implantação diferentes. Ambos precisam da mesma Script Property
    `AUTH_SECRET` configurada — é isso que permite que o QA Diário valide o token sem chamar a
    API central.
