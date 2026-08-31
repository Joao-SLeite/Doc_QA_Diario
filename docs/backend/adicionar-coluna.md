# Como Adicionar uma Nova Coluna — Passo a Passo

Esta é a operação de manutenção mais comum no sistema. Como o backend não é dinâmico por design
(isso permite validação forte e tipos explícitos), uma nova coluna precisa ser declarada em
pontos específicos. Abaixo, um roteiro completo usando como exemplo uma coluna hipotética
**"Dose de Referência (cGy)"**, do tipo numérico e obrigatório para todo equipamento.

## Passo 1 — Adicionar a coluna na planilha

Insira a nova coluna na planilha, na posição desejada. **A ordem importa**: ela deve corresponder
à posição em que você vai declarar a coluna no array `COLUMNS` no próximo passo.

## Passo 2 — Config.gs (obrigatório)

Adicione o nome exato da coluna em `COLUMNS`, na mesma posição da planilha:

```javascript hl_lines="4"
const COLUMNS = [
  "ID", "Timestamp", "Data", "Equipamento", "Responsável",
  "Pessão do Gás SF6", "Temperatura Chiller", "Pessão do Chiller",
  "Dose de Referência (cGy)",   // <- nova coluna
  "Temperatura Sala", "Umidade Sala", "..."
];
```

Em seguida, classifique a coluna:

- **Numérica, obrigatória para todo equipamento** → adicione em `NUMERIC_COLUMNS`.
- **Numérica, só para um equipamento específico** → adicione em `EQUIPMENT_ONLY_NUMERIC_COLUMNS`
  (mesmo padrão de `"Pessão do Chiller"`).
- **Checklist OK/NOK** → adicione em `CHECKLIST_COLUMNS`.
- **Texto livre** → não precisa entrar em nenhuma lista auxiliar.

```javascript hl_lines="4"
const NUMERIC_COLUMNS = [
  "Pessão do Gás SF6", "Temperatura Chiller",
  "Dose de Referência (cGy)",   // <- nova coluna numérica
  "Temperatura Sala", "Umidade Sala", "..."
];
```

!!! success "Não precisa editar QaService.gs nem Validation.gs"
    `QaService.gs` e `Validation.gs` leem essas listas dinamicamente — não é necessário editá-los
    para os casos comuns (campo numérico, condicional por equipamento, ou checklist).

## Passo 3 — Validation.gs (apenas em casos especiais)

Só é necessário editar este arquivo se a nova coluna exigir uma regra **fora do padrão** — por
exemplo, uma lista fixa de valores permitidos diferente de OK/NOK (como `EQUIPAMENTOS` ou
`STATUS_VALUES`). Siga o padrão já usado para a validação de `Equipamento`.

## Passo 4 — QaService.gs (só se a coluna precisar ser calculada, não digitada)

Se a nova coluna deve ser **preenchida automaticamente pelo backend** (como `Data`,
`Responsável` e `Status Geral` hoje), adicione um `if (column === "...")` dentro do
`COLUMNS.map()` de `createQaRecord`/`updateQaRecord`, seguindo o mesmo padrão dessas três. Se for
um campo normal, digitado pelo usuário, **nenhuma alteração é necessária aqui**.

## Passo 5 — Nenhuma alteração necessária em Code.gs ou Response.gs

Esses dois arquivos são agnósticos à estrutura de dados.

## Passo 6 — Publicar nova versão

**Implantar → Gerenciar implantações → Editar (ícone de lápis) → Versão: Nova versão →
Implantar.** Sem esse passo, as alterações no código não entram em vigor na URL já publicada.

## Passo 7 — Atualizar o frontend

Veja o guia completo em [Frontend → Adicionar uma nova coluna](../frontend/adicionar-coluna.md).

---

### Resumo rápido

| Passo | Arquivo | Sempre necessário? |
|---|---|---|
| 1 | Planilha (Google Sheets) | ✅ Sim |
| 2 | `Config.gs` | ✅ Sim |
| 3 | `Validation.gs` | ⚠️ Só em casos especiais (lista fixa de valores) |
| 4 | `QaService.gs` | ⚠️ Só se o campo for calculado, não digitado |
| 5 | `Code.gs` / `Response.gs` | ❌ Nunca |
| 6 | Nova implantação | ✅ Sim |
| 7 | Frontend | ✅ Sim (se o campo precisa ser visível/editável) |
