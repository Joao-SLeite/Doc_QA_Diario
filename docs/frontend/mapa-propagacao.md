# Mapa de Propagação — Onde Cada Campo Aparece

A tabela abaixo foi extraída diretamente do código-fonte atual do projeto (via busca no
repositório), mostrando, para os campos mais representativos, todos os arquivos onde o nome do
campo aparece literalmente como string.

| Arquivo | O que contém |
|---|---|
| `src/models/Qa.ts` | Declaração do tipo do campo na interface `QaRecord`. |
| `src/schemas/qa.schema.ts` | Regra de validação Zod (numérica, checklist OK/NOK, enum de status, texto). |
| `src/pages/QaForm/QaForm.tsx` | `defaultValues`/`reset()` no carregamento de edição, `register()` do input, label visível, referência ao erro (`errors["Campo"]`). |
| `src/components/QaTable/QaTable.tsx` | Tipo `SortableColumn` (se a coluna for ordenável), definição de cabeçalho da tabela, célula de exibição (`<td>`). |
| `src/components/IsoTrendChart/IsoTrendChart.tsx` | Apenas para os 3 campos de isocentro: nome da série do gráfico ApexCharts. |
| `src/pages/Dashboard/Dashboard.tsx` | Apenas para campos exibidos em Card de indicador: label, valor, filtro de busca da tabela. |
| `src/pages/QaForm/QaForm.tsx` (`CHECKLIST_FIELDS`) | Apenas para campos de checklist: array com a lista de itens OK/NOK exibidos no formulário. |
| `src/store/qa.store.ts` e `src/services/qa.service.ts` | **NÃO precisam de alteração** — código genérico, opera sobre `QaRecord` inteiro. |

!!! tip "Dica prática"
    Para encontrar todas as ocorrências de um campo específico no seu editor, use
    `Ctrl+Shift+F` (Buscar no projeto inteiro) no VS Code, digitando o nome exato entre aspas, por
    exemplo: `"Temperatura (°C)"`. Isso encontra literalmente todos os pontos que precisam ser
    atualizados juntos.

## Store e Service {#store-e-service}

Uma dúvida comum: já que `store/qa.store.ts` e `services/qa.service.ts` também lidam com os
registros de QA, eles não deveriam aparecer na lista de arquivos a alterar?

A resposta é **não**, e vale entender o porquê: esses dois arquivos foram escritos de forma
**genérica**, operando sempre sobre o registro inteiro (`QaRecord`) e nunca sobre um campo
específico. Eles importam os tipos de `models/Qa.ts` e o TypeScript propaga qualquer campo novo ou
renomeado automaticamente por toda a cadeia — sem exigir nenhuma edição manual.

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

As únicas propriedades individuais referenciadas nesses dois arquivos são `ID` (para localizar um
registro) e `Timestamp` (para ordenar por data) — ambos campos estruturais, gerados
automaticamente pelo backend, que não fazem parte de uma alteração comum de planilha.

!!! success "Conclusão prática"
    Ao renomear ou adicionar uma coluna de dado (temperatura, checklist, isocentro, ou qualquer
    campo preenchido pelo usuário), `store/qa.store.ts` e `services/qa.service.ts` podem ser
    **ignorados com segurança** — eles não precisam de nenhuma edição.
