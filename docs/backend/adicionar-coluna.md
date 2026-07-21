# Como Adicionar uma Nova Coluna — Passo a Passo

Esta é a operação de manutenção mais comum no sistema. Como o backend não é dinâmico por design
(isso permite validação forte e tipos explícitos), uma nova coluna precisa ser declarada em pontos
específicos. Abaixo, um roteiro completo usando como exemplo uma coluna hipotética **"Dose de
Referência (cGy)"**, do tipo numérico.

## Passo 1 — Adicionar a coluna na planilha

Insira a nova coluna na planilha, na posição desejada. **A ordem importa**: ela deve corresponder
à posição em que você vai declarar a coluna no array `COLUMNS` no próximo passo.

## Passo 2 — Config.gs (obrigatório)

Este é o único arquivo que **sempre** precisa ser alterado. Adicione o nome exato da coluna em
`COLUMNS`, na mesma posição da planilha:

```javascript hl_lines="6"
const COLUMNS = [
  "ID", "Timestamp", "Data", "Equipamento", "Responsável",
  "Áudio/Visual", "Temperatura (°C)", "Umidade (%)",
  "Pressão Gás (psi)",
  "Dose de Referência (cGy)",   // <- nova coluna
  "Porta", "Beam Off", "..."
];
```

Em seguida, classifique a coluna em uma das listas auxiliares, conforme o tipo:

- **Numérica** → adicione em `NUMERIC_COLUMNS` (validação e formatação de número são aplicadas
  automaticamente).
- **Checklist OK/NOK** → adicione em `CHECKLIST_COLUMNS`.
- **Texto livre** → não precisa entrar em nenhuma lista auxiliar; será tratada como texto por
  padrão.

```javascript hl_lines="4"
const NUMERIC_COLUMNS = [
  "Temperatura (°C)", "Umidade (%)", "Pressão Gás (psi)",
  "Dose de Referência (cGy)",   // <- nova coluna numérica
  "Iso Lat (mm)", "Iso Vert (mm)", "Iso Long (mm)"
];
```

!!! success "Não precisa editar QaService.gs nem Validation.gs"
    Após esta alteração, `QaService.gs` e `Validation.gs` já tratam a nova coluna automaticamente —
    ambos leem essas listas dinamicamente, então **não é necessário editá-los** para os casos
    comuns (campo numérico ou checklist).

## Passo 3 — Validation.gs (apenas em casos especiais)

Só é necessário editar este arquivo se a nova coluna exigir uma regra de validação **fora do
padrão** — por exemplo, um campo de texto obrigatório (que não seja numérico nem checklist), ou
uma lista fixa de valores permitidos (como é feito hoje para `Status Geral`). Nesses casos,
adicione a regra dentro de `validateQaRecord()`, seguindo o padrão já usado para
`requiredTextFields` ou para `STATUS_VALUES`.

## Passo 4 — Nenhuma alteração necessária em Code.gs ou Response.gs

Esses dois arquivos são agnósticos à estrutura de dados — eles apenas orquestram o fluxo (receber
requisição, validar, chamar o serviço, formatar resposta) e não fazem referência a nomes de
colunas específicos.

## Passo 5 — Publicar nova versão

No editor do Apps Script: **Implantar → Gerenciar implantações → Editar (ícone de lápis) →
Versão: Nova versão → Implantar**. Sem esse passo, as alterações no código não entram em vigor na
URL pública já publicada.

## Passo 6 — Atualizar o frontend

Embora este guia trate apenas do backend, o frontend (formulário, tabela, modelos TypeScript)
também precisa conhecer a nova coluna para exibi-la e permitir seu preenchimento. Veja o guia
completo em [Frontend → Adicionar uma nova coluna](../frontend/adicionar-coluna.md).

---

### Resumo rápido

| Passo | Arquivo | Sempre necessário? |
|---|---|---|
| 1 | Planilha (Google Sheets) | ✅ Sim |
| 2 | `Config.gs` | ✅ Sim |
| 3 | `Validation.gs` | ⚠️ Só em casos especiais |
| 4 | `Code.gs` / `Response.gs` | ❌ Nunca |
| 5 | Nova implantação | ✅ Sim |
| 6 | Frontend | ✅ Sim (se o campo precisa ser visível/editável) |
