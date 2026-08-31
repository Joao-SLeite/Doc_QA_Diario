# Code.gs — Endpoints

Únicos pontos de entrada HTTP desta API.

## `doGet(e)` — `whoami` e `listUsers`

| Action | O que faz | Quem pode chamar |
|---|---|---|
| `whoami` | Devolve os dados do usuário autenticado pelo token — usado pelo frontend para restaurar sessão ao recarregar a página. | Qualquer usuário autenticado |
| `listUsers` | Lista todos os usuários cadastrados (sanitizados, sem senha/hash). | Só `accountType === 'Admin'` |

```javascript
if (params.action === 'listUsers') {
  var requester = getAuthenticatedUser(params);
  if (!requester) {
    return buildErrorResponse('Token de autenticação inválido ou ausente.', 401);
  }
  if (requester.accountType !== 'Admin') {
    return buildErrorResponse('Apenas administradores podem listar usuários.', 403);
  }
  return buildSuccessResponse('Usuários carregados com sucesso.', listUsersSanitized());
}
```

## `doPost(e)` — `login`, `createUser`, `resetPassword`

### `handleLogin(body)`

Valida o payload, checa rate limiting, verifica a senha (`verifyLogin`), e — se válido — gera o
token e registra o evento de auditoria:

```javascript
function handleLogin(body) {
  var validation = validateLoginPayload(body);
  if (!validation.valid) {
    return buildErrorResponse('Dados inválidos: ' + validation.errors.join(' | '), 422);
  }

  if (!checkLoginRateLimit(body.username)) {
    return buildErrorResponse('Muitas tentativas de login. Tente novamente em alguns minutos.', 429);
  }

  var user = verifyLogin(body.username, body.password);

  if (!user) {
    registerLoginAttempt(body.username);
    logAuthEvent(body.username, '', 'login', false, 'Credenciais inválidas.');
    return buildErrorResponse('Usuário ou senha inválida.', 401);
  }

  resetLoginAttempts(body.username);

  var token = generateToken({
    userId: user.id, username: user.username,
    fullName: user.fullName, accountType: user.accountType,
  });

  logAuthEvent(user.username, user.fullName, 'login', true, '');
  return buildSuccessResponse('Login realizado com sucesso.', Object.assign({}, user, { token: token }));
}
```

### `handleCreateUser(body, params)` e `handleResetPassword(body, params)`

Ambos exigem que quem está chamando já seja um Admin autenticado:

```javascript
var requester = getAuthenticatedUser(params);
if (!requester) {
  return buildErrorResponse('Token de autenticação inválido ou ausente.', 401);
}
if (requester.accountType !== 'Admin') {
  return buildErrorResponse('Apenas administradores podem criar usuários.', 403);
}
```

`handleCreateUser` repassa `body` inteiro para `createUser(body)` — como o frontend já envia
`password` dentro do mesmo objeto, nenhuma alteração extra foi necessária aqui além da validação.
`handleResetPassword` passa explicitamente a nova senha:

```javascript
result = resetUserPassword(body.username, body.password);
```

!!! success "Log de auditoria em toda operação sensível"
    Login (sucesso ou falha), criação de usuário e reset de senha são todos registrados via
    `logAuthEvent()`, com quem fez a ação (`requester`), o alvo, e o resultado.
