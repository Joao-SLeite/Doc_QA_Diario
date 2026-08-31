# Como Renomear uma Coluna Existente

Cenário: a coluna que hoje se chama `"Pessão do Gás SF6"` vai passar a se chamar `"Pressão do Gás
SF6"` (corrigindo a grafia) — tanto na planilha quanto no backend
([Config.gs](../backend/config.md)). O frontend precisa acompanhar essa mudança nos mesmos
pontos.

## Passo 1 — `models/Qa.ts`

Essa coluna aparece nas **duas** interfaces (é digitada pelo usuário e devolvida sem
transformação):

```typescript
// QaRecord e QaInputFields — Antes
"Pessão do Gás SF6": number;

// Depois
"Pressão do Gás SF6": number;
```

## Passo 2 — `schemas/qa.schema.ts`

```typescript
// Antes
"Pessão do Gás SF6": numericField,

// Depois
"Pressão do Gás SF6": numericField,
```

## Passo 3 — `pages/QaForm/QaForm.tsx`

```typescript
// no <Input .../> do formulário
error={errors["Pressão do Gás SF6"]?.message}
{...register("Pressão do Gás SF6")}
```

Esse campo não aparece no `reset()` de edição (não é um campo automático), então não há mais
nenhum outro ponto a mudar neste arquivo.

## Passo 4 — `components/QaTable/QaTable.tsx` (se a coluna aparecer na tabela)

Hoje `"Pessão do Gás SF6"` não é uma coluna exibida na tabela — então não precisaria de alteração
aqui. Se fosse uma coluna exibida (como `"Temperatura Sala"`), seria necessário atualizar também
o tipo `SortableColumn` e a célula correspondente.

## Passo 5 — `pages/Dashboard/Dashboard.tsx` (se o campo aparecer em um Card)

```tsx
// Antes
<Card label="Pessão do Gás SF6" value={formatNumber(last?.["Pessão do Gás SF6"], 1)} unit="psi" />

// Depois
<Card label="Pressão do Gás SF6" value={formatNumber(last?.["Pressão do Gás SF6"], 1)} unit="psi" />
```

O `label` (texto visível) é independente do nome interno do campo.

## Checklist final

Depois de aplicar as mudanças, siga o [Checklist de Validação](checklist.md).
