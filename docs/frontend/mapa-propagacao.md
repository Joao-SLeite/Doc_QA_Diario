# Mapa de Propagação — Onde Cada Campo Aparece

Para os campos **digitados pelo usuário** (checklist, temperaturas, isocentro em cm, etc.), a
tabela abaixo mostra todos os arquivos onde o nome do campo aparece literalmente como string.

| Arquivo | O que contém |
|---|---|
| `src/models/Qa.ts` | Declaração do tipo em `QaRecord` (leitura) e/ou `QaInputFields` (escrita). |
| `src/schemas/qa.schema.ts` | Regra de validação Zod (numérica, checklist OK/NOK, enum de equipamento, condicional). |
| `src/pages/QaForm/QaForm.tsx` | `reset()` no carregamento de edição, `register()` do input, label visível, referência ao erro. |
| `src/components/QaTable/QaTable.tsx` | Tipo `SortableColumn` (se ordenável), cabeçalho, célula de exibição. |
| `src/components/IsoTrendChart/IsoTrendChart.tsx` | Apenas para os 3 campos de isocentro: nome da série do gráfico. |
| `src/pages/Dashboard/Dashboard.tsx` | Apenas para campos exibidos em Card: label, valor, filtro de busca da tabela. |
| `src/store/qa.store.ts` e `src/services/qa.service.ts` | **NÃO precisam de alteração** — código genérico, opera sobre o registro inteiro (ver 4.1). |

!!! tip "Dica prática"
    Use `Ctrl+Shift+F` (Buscar no projeto inteiro) no VS Code, digitando o nome exato entre
    aspas, ex: `"Pessão do Gás SF6"`.

## Store e Service {#store-e-service}

`store/qa.store.ts` e `services/qa.service.ts` são genéricos — operam sempre sobre o registro
inteiro (`QaRecord`/`QaCreatePayload`/`QaUpdatePayload`), nunca sobre um campo específico:

```typescript title="store/qa.store.ts — nenhum nome de campo aparece aqui, só os TIPOS"
import type { QaCreatePayload, QaRecord, QaUpdatePayload } from "@/models/Qa";

createRecord: async (payload: QaCreatePayload) => {
  const created = await createQaRecord(payload);   // genérico: aceita o objeto inteiro
  set((state) => ({ records: [...state.records, created] }));
  return created;
},

getRecordById: (id: number) => {
  return get().records.find((r) => r.ID === id);   // só usa ID, que nunca muda
}
```

!!! success "Conclusão prática"
    Ao renomear ou adicionar uma coluna de dado digitado pelo usuário, `store/qa.store.ts` e
    `services/qa.service.ts` podem ser **ignorados com segurança**.

## E os campos automáticos (Data, Responsável, Status Geral)?

Esses três **não aparecem** em `QaInputFields`, `qa.schema.ts` nem no `register()` do formulário
— porque nunca são digitados. Eles têm seu próprio mapa de propagação, mais curto, em
[Campos automáticos](campos-automaticos.md).
