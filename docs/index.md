# QA Diário em Radioterapia — Documentação Técnica

Bem-vindo à documentação técnica do **Sistema de QA Diário em Radioterapia**. Este site reúne a
documentação de manutenção das duas partes independentes do sistema:

<div class="grid cards" markdown>

-   :material-server:{ .lg .middle } **Backend (API REST)**

    ---

    Google Apps Script + Google Sheets. Explica cada arquivo do backend, os endpoints da API,
    autenticação por token e como adicionar uma nova coluna de dados.

    [:octicons-arrow-right-24: Ver documentação do backend](backend/index.md)

-   :material-react:{ .lg .middle } **Frontend (React)**

    ---

    React 18 + TypeScript + Vite. Explica a arquitetura em camadas, onde cada campo aparece no
    código, e como propagar uma mudança de planilha (renomear/adicionar coluna) por todo o projeto.

    [:octicons-arrow-right-24: Ver documentação do frontend](frontend/index.md)

</div>

## Sobre o sistema

O sistema registra, diariamente, os testes de controle de qualidade (QA) realizados em
equipamentos de radioterapia — checklist de segurança, parâmetros ambientais (temperatura,
umidade, pressão do gás) e coordenadas do isocentro — permitindo consulta histórica e
visualização de tendências.

```mermaid
graph LR
    A[Frontend React] -- fetch/axios --> B[API REST<br/>Google Apps Script]
    B -- leitura/escrita --> C[(Google Sheets)]
```

## Como usar esta documentação

- Se você precisa **entender o funcionamento interno da API**, ou **adicionar/renomear uma coluna
  no backend**, comece pela seção [Backend (API)](backend/index.md).
- Se você precisa **entender onde uma coluna aparece no frontend**, ou **propagar uma mudança de
  planilha no React**, comece pela seção [Frontend (React)](frontend/index.md) — ela inclui um
  [modelo de prompt de IA](frontend/prompt-ia.md) pronto para colar em um assistente de código.
- Use a busca (ícone de lupa no topo) para encontrar rapidamente o nome de um campo específico,
  como `"Temperatura (°C)"`.

!!! tip "Regra de ouro"
    Toda alteração de planilha (renomear ou adicionar coluna) deve ser feita **no backend primeiro**
    (`Config.gs`), e só depois propagada ao frontend (`models/Qa.ts`). Os nomes de campo precisam
    ser idênticos, caractere por caractere, nas duas pontas.
