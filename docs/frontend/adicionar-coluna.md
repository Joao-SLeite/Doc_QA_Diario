# Como Adicionar uma Nova Coluna

Cenário: nova coluna **"Dose de Referência (cGy)"**, numérica, adicionada na planilha e já
propagada no backend ([Config.gs → COLUMNS e NUMERIC_COLUMNS](../backend/adicionar-coluna.md)).
Veja o roteiro completo no frontend, camada por camada.

## Passo 1 — `models/Qa.ts`

Adicione a propriedade na interface, com o tipo correspondente:

```typescript hl_lines="4"
export interface QaRecord {
  // ...
  "Pressão Gás (psi)": number;
  "Dose de Referência (cGy)": number;   // <- nova coluna
  Porta: ChecklistValue;
  // ...
}
```

## Passo 2 — `schemas/qa.schema.ts`

Adicione a regra de validação Zod. Para campo numérico, reutilize o helper `numericField` já
existente no arquivo:

```typescript hl_lines="4"
export const qaSchema = z.object({
  // ...
  "Pressão Gás (psi)": numericField,
  "Dose de Referência (cGy)": numericField,   // <- nova coluna
  Porta: checklistSchema,
  // ...
});
```

Se o campo fosse um checklist OK/NOK, use `checklistSchema` no lugar de `numericField`. Se fosse
texto livre obrigatório, use `z.string().trim().min(1, { message: MESSAGES.validation.required })`.

## Passo 3 — `pages/QaForm/QaForm.tsx`

Três alterações no mesmo arquivo:

1. Dentro do `useEffect` de edição, adicionar a linha correspondente no objeto passado a
   `reset({...})`.
2. Adicionar um novo componente `<Input />` (ou `<InputSelect />`, se for uma lista fixa de
   opções) dentro do bloco `<fieldset>` apropriado.
3. Se for um item de checklist, adicionar a entrada correspondente no array `CHECKLIST_FIELDS`,
   no topo do arquivo.

```typescript
// 1) dentro do reset({...}) de edição
"Dose de Referência (cGy)": record["Dose de Referência (cGy)"],

// 2) novo campo de input, dentro do fieldset "Parâmetros Ambientais" (por exemplo)
<Input
  label="Dose de Referência (cGy) *"
  type="number"
  step="0.1"
  error={errors["Dose de Referência (cGy)"]?.message}
  {...register("Dose de Referência (cGy)")}
/>
```

## Passo 4 — `components/QaTable/QaTable.tsx` (opcional)

Só é necessário se você quiser que a nova coluna apareça na tabela do Dashboard:

```typescript
type SortableColumn =
  | "ID" | "Data" | "Equipamento" | "Responsável"
  | "Temperatura (°C)" | "Status Geral"
  | "Dose de Referência (cGy)";   // <- se quiser permitir ordenar por ela

// dentro do <tbody>, na mesma <tr> dos outros campos:
<td>{formatNumber(record["Dose de Referência (cGy)"], 1)}</td>
```

## Passo 5 — `pages/Dashboard/Dashboard.tsx` (opcional)

Só é necessário se você quiser um Card de indicador dedicado a esse campo no topo do Dashboard:

```typescript
<Card
  label="Dose de Referência"
  value={formatNumber(last?.["Dose de Referência (cGy)"], 1)}
  unit="cGy"
/>
```

## Passo 6 — `components/IsoTrendChart/IsoTrendChart.tsx` (só para coordenadas do isocentro)

Esse arquivo só precisa de alteração se a nova coluna for outra coordenada relacionada ao
isocentro que você queira plotar no mesmo gráfico de tendência — não é o caso do exemplo de Dose
de Referência.

---

### Resumo rápido

| Passo | Arquivo | Sempre necessário? |
|---|---|---|
| 1 | `models/Qa.ts` | ✅ Sim |
| 2 | `schemas/qa.schema.ts` | ✅ Sim |
| 3 | `pages/QaForm/QaForm.tsx` | ✅ Sim |
| 4 | `components/QaTable/QaTable.tsx` | ⚠️ Só se aparecer na tabela |
| 5 | `pages/Dashboard/Dashboard.tsx` | ⚠️ Só se aparecer em um Card |
| 6 | `components/IsoTrendChart/IsoTrendChart.tsx` | ❌ Só para coordenadas do isocentro |
| — | `store/qa.store.ts` e `services/qa.service.ts` | ❌ Nunca |

Depois de aplicar as mudanças, siga o [Checklist de Validação](checklist.md).
