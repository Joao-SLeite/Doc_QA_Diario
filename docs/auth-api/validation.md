# Validation.gs — Token Assinado (HMAC)

Duas responsabilidades: gerar/verificar o token assinado, e validar os payloads recebidos pelos
endpoints.

## Como o token funciona

Um token é uma string no formato `payloadBase64.assinaturaBase64`:

- **payload**: JSON com `userId`, `username`, `fullName`, `accountType` e `exp` (timestamp de
  expiração), codificado em base64 "URL-safe".
- **assinatura**: HMAC-SHA256 do payload, usando `AUTH_SECRET` como chave — também em base64
  URL-safe, sem padding (`=`).

```javascript
function generateToken(claims) {
  var payload = Object.assign({}, claims, { exp: Date.now() + TOKEN_EXPIRATION_MS });
  var payloadBase64 = base64UrlEncode(JSON.stringify(payload));
  var signatureBytes = Utilities.computeHmacSha256Signature(payloadBase64, getAuthSecret());
  var signatureBase64 = Utilities.base64EncodeWebSafe(signatureBytes).replace(/=+$/, '');
  return payloadBase64 + '.' + signatureBase64;
}
```

```javascript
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

!!! danger "Replicado, byte-idêntico, em toda API que confia neste token"
    `getAuthSecret()`, `base64UrlEncode()`, `base64UrlDecode()`, `verificarToken()`,
    `isTokenValid()` e `getAuthenticatedUser()` precisam existir **exatamente iguais** em
    qualquer outra API que aceite este token — como o
    [backend do QA Diário](../backend/validation.md). O motivo: cada API valida o token
    **localmente**, recalculando a assinatura — não existe uma chamada de rede pra "perguntar" à
    API central se o token é válido. Isso só funciona se as duas implementações da assinatura
    baterem, byte a byte.

## Validação de payloads

```javascript
function validateCreateUserPayload(payload) {
  var errors = [];
  // fullName (mín. 3 caracteres), username, birthDate, role, accountType (User|Admin)...

  if (!payload.password || String(payload.password).length < MIN_PASSWORD_LENGTH) {
    errors.push('Senha é obrigatória (mínimo ' + MIN_PASSWORD_LENGTH + ' caracteres).');
  }

  return { valid: errors.length === 0, errors: errors };
}

function validateResetPasswordPayload(payload) {
  var errors = [];
  // username obrigatório...

  if (!payload.password || String(payload.password).length < MIN_PASSWORD_LENGTH) {
    errors.push('Nova senha é obrigatória (mínimo ' + MIN_PASSWORD_LENGTH + ' caracteres).');
  }

  return { valid: errors.length === 0, errors: errors };
}
```

Ambas exigem `password` — não existe mais fluxo de senha auto-gerada. `MIN_PASSWORD_LENGTH` é
definida em `Config.gs`.

!!! warning "Segunda camada de defesa"
    Mesmo que `validateCreateUserPayload`/`validateResetPasswordPayload` não rejeitassem uma
    senha curta, `UserService.gs` também valida (`assertValidPassword()`) antes de gravar — é
    proposital ter as duas camadas, para o backend nunca confiar cegamente em uma única checagem.
