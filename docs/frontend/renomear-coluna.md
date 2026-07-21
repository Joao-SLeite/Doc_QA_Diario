# Como Renomear uma Coluna Existente

Cenário: a coluna que hoje se chama `"Pressão Gás (psi)"` vai passar a se chamar `"Pressão do Gás
(psi)"` — tanto na planilha quanto no backend ([Config.gs](../backend/config.md)). O frontend
precisa acompanhar essa mudança nos mesmos pontos.

## Passo 1 — `models/Qa.ts`

```typescript
// Antes
"Pressão Gás (psi)": number;

// Depois
"Pressão do Gás (psi)": number;
```

## Passo 2 — `schemas/qa.schema.ts`

```typescript
// Antes
"Pressão Gás (psi)": numericField,

// Depois
"Pressão do Gás (psi)": numericField,
```

## Passo 3 — `pages/QaForm/QaForm.tsx`

Três pontos dentro do mesmo arquivo: o preenchimento em modo de edição (dentro do `reset({...})`),
o `register()` do input, e a referência ao erro:

```typescript
// dentro do reset({...}) dos dados de edição
"Pressão do Gás (psi)": record["Pressão do Gás (psi)"],

// no <Input .../> do formulário
error={errors["Pressão do Gás (psi)"]?.message}
{...register("Pressão do Gás (psi)")}
```

## Passo 4 — `components/QaTable/QaTable.tsx` (se a coluna aparecer na tabela)

Nesse caso específico a Pressão do Gás não é uma coluna exibida na tabela nem ordenável — então
esse arquivo não precisaria de alteração. Se o campo renomeado **fosse** uma coluna da tabela
(como "Temperatura (°C)"), seria necessário atualizar também o tipo `SortableColumn`, o array
`COLUMNS` local do componente e a célula `{record["..."]}`.

## Passo 5 — `pages/Dashboard/Dashboard.tsx` (se o campo aparecer em um Card)

```typescript
// Antes
<Card label="Pressão do Gás" value={formatNumber(last?.["Pressão Gás (psi)"], 0)} unit="psi" />

// Depois
<Card label="Pressão do Gás" value={formatNumber(last?.["Pressão do Gás (psi)"], 0)} unit="psi" />
```

!!! info "O label é independente do nome interno"
    Note que o `label` (texto visível na tela) é independente do nome interno do campo — só
    precisa ser atualizado se você também quiser mudar o que aparece visualmente para o usuário.

## Checklist final

Depois de aplicar as mudanças, siga o [Checklist de Validação](checklist.md) antes de considerar a
alteração concluída.
