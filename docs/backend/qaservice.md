# QaService.gs — Regras de Negócio e Planilha

Contém toda a lógica de acesso à planilha, e as quatro regras de negócio centrais desta versão do
sistema.

## `getQaSheet()` e `getAllQaRecords()`

`getQaSheet()` retorna a aba `SHEET_NAME`, criando-a com o cabeçalho (`COLUMNS`) se ainda não
existir. `getAllQaRecords()` lê todas as linhas a partir da linha 2, convertendo em objetos JSON
usando os **cabeçalhos reais da planilha** (linha 1) — não o array `COLUMNS` — como chaves.

## Regra 1 — Status Geral é sempre calculado

```javascript
function calculateStatusGeral(record) {
  const hasChecklistFailure = CHECKLIST_COLUMNS.some(function (field) {
    return String(record[field]).toUpperCase() === "NOK";
  });
  if (hasChecklistFailure) return "NOK";

  const hasIsoOutOfTolerance = ISOCENTER_FIELDS.some(function (fieldPair) {
    const diffMm = calculateIsoDiffMm(record[fieldPair.input]);
    return !isIsoWithinTolerance(diffMm, record.Equipamento);
  });
  if (hasIsoOutOfTolerance) return "NOK";

  return "OK";
}
```

`NOK` se **qualquer** item de checklist for `NOK`, **ou** se **qualquer** coordenada do isocentro
estiver fora da tolerância do equipamento. `OK` em qualquer outro caso. Chamada em toda criação e
edição — o cliente nunca escolhe esse valor.

## Regra 2 — Diferença do isocentro, calculada em mm {#calculateisodiffmm}

O usuário digita o valor **medido** em cm (pode ser negativo). O backend converte pra módulo em
mm e calcula a diferença contra a referência fixa de 1 cm:

```javascript
function calculateIsoDiffMm(measuredCm) {
  const measuredMm = Math.abs(Number(measuredCm)) * 10;
  return measuredMm - ISOCENTER_EXPECTED_MM;
}

function isIsoWithinTolerance(diffMm, equipamento) {
  const tolerance = ISOCENTER_TOLERANCE_BY_EQUIPMENT[equipamento];
  if (tolerance === undefined) return false; // equipamento desconhecido: reprova por segurança
  return Math.abs(diffMm) <= tolerance;
}
```

**Exemplo prático**: usuário digita `-0.95` no campo Lat → módulo = 0,95 cm = 9,5 mm → diferença
= 9,5 − 10 = **-0,5 mm** → dentro da tolerância de 1 mm (TrueBeam) → contribui para `OK`.

A API **nunca devolve o valor bruto em cm** — só a diferença já calculada, através de
`applyIsoDiffTransform()`:

```javascript
function applyIsoDiffTransform(record) {
  const transformed = {};
  Object.keys(record).forEach(function (key) { transformed[key] = record[key]; });

  ISOCENTER_FIELDS.forEach(function (fieldPair) {
    const measuredCm = transformed[fieldPair.input];
    const diffMm = calculateIsoDiffMm(measuredCm);
    delete transformed[fieldPair.input];
    transformed[fieldPair.diff] = Number(diffMm.toFixed(2));
  });

  return transformed;
}
```

Ou seja: `"IGRT_Iso Lat (cm)"` (armazenado na planilha) vira `"IGRT_Iso Lat Dif (mm)"` na resposta
da API — usada tanto no `GET` quanto na resposta de criação/edição.

!!! info "Editar um registro não recupera o valor em cm"
    Como a API só devolve a diferença calculada, o formulário de edição não consegue
    pré-preencher os campos de isocentro com o valor original digitado — o usuário precisa medir
    e digitar de novo ao corrigir um registro. Foi uma escolha consciente, documentada também no
    lado do frontend.

## Regra 3 — Responsável vem sempre do token

```javascript
function createQaRecord(record, authenticatedUser) {
  const sheet = getQaSheet();
  const newId = getNextId();
  const timestamp = new Date();
  const statusGeral = calculateStatusGeral(record);

  const row = COLUMNS.map(function (column) {
    if (column === "ID") return newId;
    if (column === "Timestamp") return timestamp;
    if (column === "Data") return timestamp;
    if (column === "Status Geral") return statusGeral;
    if (column === "Responsável") return authenticatedUser.fullName;
    return normalizeFieldValue(column, record[column], record);
  });

  sheet.appendRow(row);
  enforceColumnNumberFormats(sheet, sheet.getLastRow());
  return buildRecordFromRow(row);
}
```

`authenticatedUser` vem de `Code.gs`, que já decodificou o token antes de chamar esta função — o
que vier no corpo da requisição para `Responsável` é sempre ignorado.

Na **edição**, o mesmo vale — `Responsável` reflete sempre **quem salvou por último**, não quem
criou o registro originalmente (decisão de produto confirmada explicitamente para este projeto):

```javascript
if (column === "Responsável") return authenticatedUser.fullName;
```

## Regra 4 — Data é copiada do Timestamp

Na criação, `Data` recebe o mesmo valor de `Timestamp` (a formatação de célula, `"yyyy-mm-dd"`,
já esconde a hora — não é preciso truncar nada). Na edição, `Data` é **preservada**, do mesmo
jeito que `Timestamp`:

```javascript
// createQaRecord
if (column === "Data") return timestamp;

// updateQaRecord
const existingData = existingRow[headers.indexOf("Data")];
// ...
if (column === "Data") return existingData;
```

!!! success "Por que Data preserva e Responsável não"
    As duas decisões parecem parecidas, mas representam coisas diferentes: `Data` é um **fato
    físico** (o dia em que o QA foi realmente executado — não muda se alguém corrigir um dado
    depois). `Responsável`, para este projeto, foi definido como "quem confirma os dados por
    último" — reflete sempre a edição mais recente. As duas foram decisões conscientes,
    confirmadas explicitamente durante o desenvolvimento, não um padrão universal.

## `Pessão do Chiller` — campo condicional por equipamento

```javascript
function normalizeFieldValue(column, value, record) {
  if (EQUIPMENT_ONLY_NUMERIC_COLUMNS.hasOwnProperty(column)) {
    const requiredEquipment = EQUIPMENT_ONLY_NUMERIC_COLUMNS[column];
    if (record && record.Equipamento === requiredEquipment) {
      return Number(value);
    }
    return ""; // Não se aplica a este equipamento: célula gravada em branco
  }
  // ...
}
```

Para qualquer equipamento diferente de `Artiste`, a célula é gravada **em branco** (string vazia,
não `0`) — evita confundir "sem chiller" com "chiller a 0 psi".

## `enforceColumnNumberFormats(sheet, rowIndex)`

Força explicitamente o formato de cada célula logo após a gravação — evita que o Google Sheets
reinterprete um número como data em edições manuais futuras:

| Tipo de coluna | Formato aplicado |
|---|---|
| `NUMERIC_COLUMNS` + `EQUIPMENT_ONLY_NUMERIC_COLUMNS` | `"0.00"` (número) |
| `Timestamp` | `"yyyy-mm-dd hh:mm:ss"` |
| `Data` | `"yyyy-mm-dd"` |
| Demais colunas (texto/checklist/status) | `"@"` (texto puro) |

!!! danger "Lição aprendida em produção"
    Nunca edite manualmente uma célula de coluna numérica com um valor que pareça data. Prefira
    sempre editar através do formulário/API, que já aplica `enforceColumnNumberFormats()`
    automaticamente.
