# Validation.gs — Regras de Validação

## `isTokenValid(params)`

Compara o parâmetro `token` recebido na requisição com `API_TOKEN` (definido em `Config.gs`).
Retorna `true`/`false`. É chamada no início de **todo** `doGet()` e `doPost()` em `Code.gs` —
nenhuma operação passa sem essa checagem.

## `validateQaRecord(record)`

Executa, em sequência, todas as regras de validação de um registro recebido via POST, acumulando
mensagens de erro em um array:

- **Campos de texto obrigatórios** (Data, Equipamento, Responsável): não podem estar vazios.
- **Campos de checklist**: devem existir e ser exatamente `"OK"` ou `"NOK"`.
- **Campos numéricos** (percorre automaticamente `NUMERIC_COLUMNS`): devem existir e ser
  conversíveis para número.
- **Status Geral**: deve ser um dos valores em `STATUS_VALUES`.
- **ID** (apenas em edição): se informado, deve ser numérico.

Retorna `{ valid: boolean, errors: string[] }`. Se `valid` for `false`, `Code.gs` interrompe a
operação e devolve HTTP 422 (no corpo JSON) com todas as mensagens de erro concatenadas.

```javascript
function validateQaRecord(record) {
  const errors = [];

  const requiredTextFields = ["Data", "Equipamento", "Responsável"];
  requiredTextFields.forEach(function (field) {
    if (!record[field] || String(record[field]).trim() === "") {
      errors.push('O campo "' + field + '" é obrigatório.');
    }
  });

  // ...checklist, numéricos e status seguem o mesmo padrão...

  return { valid: errors.length === 0, errors: errors };
}
```

!!! tip "Quando editar este arquivo"
    Só é necessário mexer aqui se a nova coluna exigir uma regra **fora do padrão** — por exemplo,
    um campo de texto obrigatório que não seja numérico nem checklist. Campos numéricos e de
    checklist já são validados automaticamente, desde que estejam listados em `Config.gs`.
