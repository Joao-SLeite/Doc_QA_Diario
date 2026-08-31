# UserService.gs — Usuários e Senhas

CRUD de usuários: cadastro (com hash de senha), verificação de login, reset de senha. **Nunca**
grava nem devolve a senha em texto puro — só `passwordHash` (SHA-256 de `salt+senha`) e o `salt`
usado, e ambos são removidos antes de qualquer resposta da API (`sanitizeUser`).

## Hash de senha

```javascript
function generateSalt() {
  return Utilities.getUuid();
}

function hashPassword(password, salt) {
  var digestBytes = Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_256, salt + password);
  return digestBytes
    .map(function (byte) { return ('0' + (byte & 0xff).toString(16)).slice(-2); })
    .join('');
}
```

Um `salt` diferente por usuário, gerado via `Utilities.getUuid()`, evita que duas contas com a
mesma senha tenham o mesmo hash — e evita ataques de rainbow table.

## `createUser(payload)`

```javascript
function createUser(payload) {
  var lock = LockService.getScriptLock();
  lock.waitLock(10000);

  try {
    if (findUserByRegistrationNumber(payload.username)) {
      throw new Error('Já existe um usuário cadastrado com este nome de usuário.');
    }

    assertValidPassword(payload.password);

    var salt = generateSalt();
    var passwordHash = hashPassword(payload.password, salt);

    var user = {
      id: getNextUserId(),
      fullName: payload.fullName,
      username: payload.username,
      birthDate: payload.birthDate,
      role: payload.role,
      accountType: payload.accountType,
      passwordHash: passwordHash,
      salt: salt,
      createdAt: new Date(),
    };

    var sheet = getUsersSheet();
    sheet.appendRow(USER_COLUMNS.map(function (col) { return user[col]; }));

    return sanitizeUser(user);
  } finally {
    lock.releaseLock();
  }
}
```

`payload.password` vem do Admin (definida e confirmada na tela) — **não é gerada aqui**. A
resposta não inclui a senha em nenhuma forma, nem hash.

!!! info "LockService evita duplicatas"
    `LockService.getScriptLock()` garante que duas requisições simultâneas com o mesmo
    `username` não criem dois usuários ao mesmo tempo — importante porque Apps Script pode
    processar requisições concorrentes.

## `verifyLogin(username, password)`

```javascript
function verifyLogin(username, password) {
  var user = findUserByRegistrationNumber(username);
  if (!user) return null;

  var computedHash = hashPassword(password, user.salt);
  if (computedHash !== user.passwordHash) return null;

  return sanitizeUser(user);
}
```

Recalcula o hash com o `salt` armazenado e compara — nunca descriptografa nada (SHA-256 não é
reversível).

## `resetUserPassword(username, newPassword)`

```javascript
function resetUserPassword(username, newPassword) {
  assertValidPassword(newPassword);

  // localiza a linha do usuário na planilha...

  var newSalt = generateSalt();
  var newHash = hashPassword(newPassword, newSalt);

  sheet.getRange(sheetRow, passwordHashColIndex + 1).setValue(newHash);
  sheet.getRange(sheetRow, saltColIndex + 1).setValue(newSalt);

  return { username: username, fullName: values[i][fullNameColIndex] };
}
```

`newPassword` também vem do Admin. Gera um **novo** `salt` a cada reset (não reaproveita o
anterior) — mesmo se o Admin definir a mesma senha de novo, o hash resultante muda.

!!! danger "generateTempPassword() foi removida"
    Versões anteriores geravam uma senha aleatória automaticamente (`generateTempPassword()`).
    Essa função não existe mais — nem em `createUser` nem em `resetUserPassword`. Se você
    encontrar uma referência a ela em código antigo, é sinal de que a atualização não foi
    aplicada por completo.

## Rate limiting e log de auditoria

`checkLoginRateLimit`/`registerLoginAttempt`/`resetLoginAttempts` usam `CacheService` para
limitar tentativas de login por usuário (`LOGIN_MAX_ATTEMPTS` dentro de
`LOGIN_ATTEMPTS_WINDOW_SECONDS`, ambos em `Config.gs`). `logAuthEvent()` grava uma linha na aba
`AuthLogs` a cada login, criação de usuário ou reset — sucesso ou falha.
