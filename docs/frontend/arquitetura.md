# Arquitetura e Camadas

Um campo de dado (coluna da planilha) atravessa, tipicamente, cinco camadas do frontend, nesta
ordem conceitual:

```text
models/Qa.ts            -> define o TIPO do campo (fonte da verdade)
        |
schemas/qa.schema.ts    -> define a VALIDAÇÃO do campo (Zod)
        |
pages/QaForm/QaForm.tsx -> define o INPUT do formulário (register, label, erro)
        |
components/QaTable.tsx  -> define a COLUNA da tabela no Dashboard
        |
components/IsoTrendChart.tsx  e  pages/Dashboard.tsx
                        -> exibição opcional em gráfico / cards de indicador
```

Nem todo campo passa pelas cinco camadas — campos que não aparecem no gráfico ou nos cards do
Dashboard (como "Observações") só existem nas três primeiras.

## Estrutura de pastas

```text
src/
├── models/          # Tipos TypeScript (fonte da verdade)
├── schemas/          # Validação Zod
├── services/          # Chamadas à API (Axios)
├── store/          # Estado global (Zustand)
├── hooks/          # Hooks personalizados (useAuth, useQa)
├── components/          # Componentes reutilizáveis
├── pages/          # Páginas (Login, Dashboard, QaForm, NotFound)
├── routes/          # Definição de rotas (React Router)
└── constants|messages|utils/
```

!!! tip "Store e Service não entram no fluxo de propagação"
    `store/qa.store.ts` e `services/qa.service.ts` operam de forma genérica sobre o tipo
    `QaRecord` inteiro — eles **não precisam de alteração** quando uma coluna é renomeada ou
    adicionada. Veja o porquê em [Mapa de Propagação](mapa-propagacao.md#store-e-service).
