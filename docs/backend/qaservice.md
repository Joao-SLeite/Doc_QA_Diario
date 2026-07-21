# QaService.gs — Regras de Negócio e Planilha

Contém toda a lógica de acesso à planilha. É o único arquivo que efetivamente lê ou escreve
células do Google Sheets.

## `getQaSheet()`

Retorna a referência da aba definida em `SHEET_NAME`. Se ela não existir, cria automaticamente com
o cabeçalho de `COLUMNS` e congela a primeira linha.

## `getAllQaRecords()`

Lê todas as linhas da planilha (a partir da linha 2) e as converte em um array de objetos JSON,
usando os **cabeçalhos reais da planilha** (linha 1) como chaves — não usa o array `COLUMNS` do
`Config.gs` para isso, então mesmo que o texto de um cabeçalho na planilha esteja diferente, a
leitura sempre reflete o que está fisicamente lá.

## `createQaRecord(record)` e `updateQaRecord(record)`

Ambas usam o array `COLUMNS` (`Config.gs`) para montar a linha na **ordem correta de colunas**
antes de gravar — por isso é essencial que a ordem de `COLUMNS` corresponda exatamente à ordem
física das colunas na planilha.

- **createQaRecord**: gera um novo ID sequencial (maior ID existente + 1), define o Timestamp como
  o momento atual, grava a linha com `appendRow()` e aplica formatação numérica explícita.
- **updateQaRecord**: localiza a linha pelo ID, preserva o Timestamp original de criação,
  sobrescreve os demais campos e reaplica a formatação numérica.

## `enforceColumnNumberFormats(sheet, rowIndex)`

Função de proteção adicionada para evitar um problema real observado em produção: o Google Sheets
pode, em certas condições (colagens, edições manuais), reinterpretar um número como data. Esta
função força explicitamente o formato de cada célula logo após a gravação:

| Tipo de coluna | Formato aplicado |
|---|---|
| Colunas em `NUMERIC_COLUMNS` | `"0.00"` (número) |
| `Timestamp` | `"yyyy-mm-dd hh:mm:ss"` |
| `Data` | `"yyyy-mm-dd"` |
| Demais colunas (texto/checklist/status) | `"@"` (texto puro) |

```javascript
function enforceColumnNumberFormats(sheet, rowIndex) {
  COLUMNS.forEach(function (column, index) {
    const columnIndex = index + 1;
    const cell = sheet.getRange(rowIndex, columnIndex);

    if (NUMERIC_COLUMNS.indexOf(column) !== -1) {
      cell.setNumberFormat("0.00");
    } else if (column === "Timestamp") {
      cell.setNumberFormat("yyyy-mm-dd hh:mm:ss");
    } else if (column === "Data") {
      cell.setNumberFormat("yyyy-mm-dd");
    } else {
      cell.setNumberFormat("@");
    }
  });
}
```

!!! danger "Lição aprendida em produção"
    Nunca edite manualmente uma célula de coluna numérica com um valor que pareça data (ex:
    `"22.08"`) — o Google Sheets pode reinterpretar o formato da célula, fazendo um valor de
    temperatura virar uma data. Prefira sempre editar através do formulário/API, que já aplica
    `enforceColumnNumberFormats()` automaticamente.

## `normalizeFieldValue(column, value)`

Normaliza um valor antes de gravar: converte para `Number()` se a coluna estiver em
`NUMERIC_COLUMNS`, converte para maiúsculas se for checklist ou Status Geral, e trata valores
vazios/indefinidos como string vazia.
