# Arquitetura e Camadas

Um campo de dado (coluna da planilha) atravessa, tipicamente, cinco camadas do frontend:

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

Nem todo campo passa pelas cinco camadas — `Data`, `Responsável` e `Status Geral` são **campos
calculados**: existem no tipo de leitura (`QaRecord`), mas não em `QaInputFields` (o que o
formulário envia) nem no schema de validação, já que o cliente nunca os define. Veja
[Campos automáticos](campos-automaticos.md).

## Estrutura de pastas

```text
src/
├── models/          # Tipos TypeScript (Qa.ts, User.ts) — fonte da verdade
├── schemas/          # Validação Zod (qa.schema.ts, login.schema.ts, createUser.schema.ts)
├── services/          # api.ts (2 instâncias Axios), auth.service.ts, qa.service.ts
├── store/          # Zustand: auth.store.ts, qa.store.ts
├── hooks/          # useAuth.ts, useQa.ts
├── components/          # Header, Sidebar, Layout, QaTable, IsoTrendChart,
│                    # ProtectedRoute, AdminRoute, ErrorBoundary...
├── pages/          # Login, Dashboard, QaForm, AdminUsers, NotFound
├── routes/          # Definição de rotas (React Router)
└── constants|messages|utils/
```

!!! tip "Store e Service não entram no fluxo de propagação"
    `store/qa.store.ts` e `services/qa.service.ts` operam de forma genérica sobre o tipo
    `QaRecord`/`QaCreatePayload`/`QaUpdatePayload` inteiros — eles **não precisam de alteração**
    quando uma coluna é renomeada ou adicionada. Veja o porquê em
    [Mapa de Propagação](mapa-propagacao.md#store-e-service).
