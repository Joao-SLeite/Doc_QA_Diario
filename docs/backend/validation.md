# Validation.gs — Validações e Token

Contém duas famílias de funções: validação do **token assinado** (compartilhado com a API central
de Autenticação) e validação dos **dados de um registro** de QA Diário.

## Autenticação — token assinado (HMAC-SHA256)

Diferente de um token fixo (usado em versões anteriores deste sistema), o token agora é **emitido
pela API central de Autenticação** e contém dados do usuário (`userId`, `username`, `fullName`,
`accountType`) mais uma expiração (`exp`), assinados com HMAC-SHA256.

```javascript
function getAuthSecret() {
  var secret = PropertiesService.getScriptProperties().getProperty('AUTH_SECRET');
  if (!secret) {
    throw new Error('AUTH_SECRET não configurado nas Propriedades do Script.');
  }
  return secret;
}

function verificarToken(token) {
  if (!token || token.indexOf('.') === -1) return null;

  var parts = token.split('.');
  var payloadBase64 = parts[0];
  var signatureBase64 = parts[1];

  var expectedSignatureBytes = Utilities.computeHmacSha256Signature(payloadBase64, getAuthSecret());
  var expectedSignatureBase64 = Utilities.base64EncodeWebSafe(expectedSignatureBytes).replace(/=+$/, '');

  if (signatureBase64 !== expectedSignatureBase64) return null;

  var payload;
  try {
    payload = JSON.parse(base64UrlDecode(payloadBase64));
  } catch (err) {
    return null;
  }

  if (!payload.exp || Date.now() > payload.exp) return null;

  return payload;
}
```

!!! danger "Byte-idêntico entre as duas APIs"
    `getAuthSecret()`, `base64UrlDecode()`, `verificarToken()`, `isTokenValid()` e
    `getAuthenticatedUser()` precisam ser **idênticos**, caractere por caractere, ao mesmo
    conjunto de funções na [API central de Autenticação](../auth-api/validation.md). Qualquer
    alteração em uma precisa ser replicada na outra — senão a verificação do token para de bater
    (a assinatura HMAC não vai coincidir).

### `isTokenValid(params)` e `getAuthenticatedUser(params)`

```javascript
function isTokenValid(params) {
  if (!params || !params.token) return false;
  return verificarToken(params.token) !== null;
}

function getAuthenticatedUser(params) {
  if (!params || !params.token) return null;
  return verificarToken(params.token);
}
```

`Code.gs` usa `getAuthenticatedUser()` (não só `isTokenValid()`) em `doPost`, porque precisa do
`fullName` do usuário para preencher automaticamente o campo `Responsável` — ver
[QaService.gs](qaservice.md).

## Validação do registro — `validateQaRecord(record)`

Executa, em sequência, as regras de validação de um registro recebido via POST:

- **Equipamento**: obrigatório, precisa estar em `EQUIPAMENTOS` (`TrueBeam` ou `Artiste`).
- **Checklist** (`CHECKLIST_COLUMNS`): cada campo deve existir e ser `"OK"` ou `"NOK"`.
- **Numéricos obrigatórios** (`NUMERIC_COLUMNS`): devem existir e ser conversíveis para número.
- **Numéricos condicionais** (`EQUIPMENT_ONLY_NUMERIC_COLUMNS`): só validados se o `Equipamento`
  do registro exigir aquele campo (ex.: `Pessão do Chiller`, só para `Artiste`).
- **ID** (edição): se informado, deve ser numérico.

```javascript
Object.keys(EQUIPMENT_ONLY_NUMERIC_COLUMNS).forEach(function (field) {
  const requiredEquipment = EQUIPMENT_ONLY_NUMERIC_COLUMNS[field];
  const appliesToThisRecord = record.Equipamento === requiredEquipment;
  const value = record[field];
  const isEmpty = value === undefined || value === null || String(value).trim() === "";

  if (appliesToThisRecord) {
    if (isEmpty) {
      errors.push('O campo "' + field + '" é obrigatório para o equipamento ' + requiredEquipment + '.');
    } else if (isNaN(Number(value))) {
      errors.push('O campo "' + field + '" deve ser numérico.');
    }
  }
  // Para outros equipamentos, o campo é ignorado mesmo que venha preenchido.
});
```

!!! warning "Três campos que NÃO são validados aqui — de propósito"
    `Data`, `Responsável` e `Status Geral` **não aparecem** em nenhuma regra de
    `validateQaRecord()`. Não é uma omissão: nenhum dos três é aceito do cliente. `Data` é
    copiada do `Timestamp`; `Responsável` vem do usuário autenticado no token; `Status Geral` é
    sempre calculado. Validar a presença de um campo que o cliente não deveria enviar não faz
    sentido — veja [QaService.gs](qaservice.md) para onde cada um é de fato preenchido.
