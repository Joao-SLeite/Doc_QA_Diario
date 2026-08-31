# Como Adicionar uma Nova Coluna

Cenário: nova coluna **"Dose de Referência (cGy)"**, numérica, obrigatória para todo
equipamento, já propagada no backend
([Config.gs → COLUMNS e NUMERIC_COLUMNS](../backend/adicionar-coluna.md)).

## Passo 1 — `models/Qa.ts`

Adicione em **`QaRecord`** (leitura) e em **`QaInputFields`** (escrita) — para a maioria dos
campos, o nome e o tipo são os mesmos nas duas interfaces (só o isocentro tem essa assimetria):

```typescript
export interface QaRecord {
  // ...
  "Pessão do Gás SF6": number;
  "Dose de Referência (cGy)": number;   // <- nova coluna
  Mesa: ChecklistValue;
  // ...
}

export interface QaInputFields {
  // ...
  "Pessão do Gás SF6": number;
  "Dose de Referência (cGy)": number;   // <- nova coluna
  Mesa: ChecklistValue;
  // ...
}
```

## Passo 2 — `schemas/qa.schema.ts`

```typescript
export const qaSchema = z.object({
  // ...
  "Pessão do Gás SF6": numericField,
  "Dose de Referência (cGy)": numericField,   // <- nova coluna
  Mesa: checklistSchema,
  // ...
});
```

Se o campo fosse condicional a um equipamento (como `"Pessão do Chiller"`), use `.superRefine()`
seguindo o padrão já existente no arquivo — veja [Fonte da Verdade](fonte-da-verdade.md).

## Passo 3 — `pages/QaForm/QaForm.tsx`

Adicione um `<Input />` (ou `<InputSelect />`, se for lista fixa) dentro do `<fieldset>`
apropriado:

```tsx
<Input
  label="Dose de Referência (cGy) *"
  type="number"
  step="0.1"
  error={errors["Dose de Referência (cGy)"]?.message}
  {...register("Dose de Referência (cGy)")}
/>
```

Se for um item de checklist, adicione a entrada correspondente no array de checklist do topo do
arquivo (`MECHANICAL_CHECKLIST_FIELDS`, `SAFETY_CHECKLIST_FIELDS` ou `ISO_CHECKLIST_FIELDS`,
conforme o grupo).

## Passo 4 — `components/QaTable/QaTable.tsx` (opcional)

Só necessário se a nova coluna deve aparecer na tabela do Dashboard — adicione ao tipo
`SortableColumn`, ao cabeçalho, e à célula correspondente.

## Passo 5 — `pages/Dashboard/Dashboard.tsx` (opcional)

```tsx
<Card label="Dose de Referência" value={formatNumber(last?.["Dose de Referência (cGy)"], 1)} unit="cGy" />
```

## Passo 6 — `components/IsoTrendChart/IsoTrendChart.tsx` (só para isocentro)

Só se a nova coluna for outra coordenada relacionada ao isocentro — não é o caso deste exemplo.

---

### Resumo rápido

| Passo | Arquivo | Sempre necessário? |
|---|---|---|
| 1 | `models/Qa.ts` | ✅ Sim (nas duas interfaces, exceto se envolver isocentro) |
| 2 | `schemas/qa.schema.ts` | ✅ Sim |
| 3 | `pages/QaForm/QaForm.tsx` | ✅ Sim |
| 4 | `components/QaTable/QaTable.tsx` | ⚠️ Só se aparecer na tabela |
| 5 | `pages/Dashboard/Dashboard.tsx` | ⚠️ Só se aparecer em um Card |
| 6 | `components/IsoTrendChart/IsoTrendChart.tsx` | ❌ Só para coordenadas do isocentro |
| — | `store/qa.store.ts` e `services/qa.service.ts` | ❌ Nunca |

Depois de aplicar as mudanças, siga o [Checklist de Validação](checklist.md).
