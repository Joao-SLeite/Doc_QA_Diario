# Exemplo Prático Completo

Preenchendo o [modelo de prompt](prompt-ia.md) para o caso real usado como exemplo neste site
(nova coluna "Dose de Referência (cGy)"), o prompt preenchido ficaria assim:

```text title="Exemplo preenchido"
Preciso alterar uma coluna da planilha do sistema "QA Diário em Radioterapia" e propagar
essa mudança no frontend (React + TypeScript + Vite). [...]

TIPO DE ALTERAÇÃO: adicionar nova coluna

SE FOR ADICIONAR:
  Nome do novo campo: "Dose de Referência (cGy)"
  Tipo do campo: numérico
  Obrigatório para todo equipamento, ou só para um específico? todos
  É calculado pelo backend ou digitado pelo usuário? digitado
  Deve aparecer como coluna na tabela do Dashboard? não
  Deve aparecer como Card de indicador no topo do Dashboard? sim, label "Dose de
    Referência", unidade "cGy"
  Em qual seção do formulário deve entrar? "Condições Ambientais"

[... restante do modelo igual ...]
```

Esse nível de detalhe evita que a IA (ou você mesmo, seguindo manualmente) precise adivinhar
decisões de produto — como se o campo deve ou não aparecer no Dashboard, ou se ele é calculado ou
digitado —, reduzindo o risco de retrabalho.

## Onde ver o resultado completo desse exemplo

O passo a passo completo de código para esse mesmo exemplo está detalhado em:

- [Backend → Adicionar uma nova coluna](../backend/adicionar-coluna.md)
- [Frontend → Adicionar uma nova coluna](adicionar-coluna.md)

## Um segundo exemplo — campo condicional por equipamento

Se, em vez disso, o novo campo só se aplicasse a um equipamento (como aconteceu de verdade com
`"Pessão do Chiller"`, só para a `Artiste`), a seção preenchida mudaria assim:

```text
  Obrigatório para todo equipamento, ou só para um específico? só para: Artiste
```

Isso direciona a implementação para `EQUIPMENT_ONLY_NUMERIC_COLUMNS` no backend
([Config.gs](../backend/config.md)) e para a mesma lógica condicional de exibição/validação já
usada no frontend (`CHILLER_EQUIPMENT`, `showChillerField` em `QaForm.tsx`, `.superRefine()` em
`qa.schema.ts`) — em vez de um campo simples e incondicional.
