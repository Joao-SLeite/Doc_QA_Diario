# Code.gs — Endpoints da API

Ponto de entrada exigido pelo Google Apps Script ao publicar o projeto como Web App. Contém
apenas dois handlers, ambos protegidos por `try/catch`.

## `doGet(e)`

1. Valida o token via `isTokenValid()`.
2. Chama `getAllQaRecords()`.
3. Devolve a lista completa via `buildSuccessResponse()`.

## `doPost(e)`

```javascript
function doPost(e) {
  try {
    const params = (e && e.parameter) || {};

    const authenticatedUser = getAuthenticatedUser(params);
    if (!authenticatedUser) {
      return buildErrorResponse("Token de autenticação inválido, ausente ou expirado.", 401);
    }

    if (!e.postData || !e.postData.contents) {
      return buildErrorResponse("Corpo da requisição ausente.", 400);
    }

    let record;
    try {
      record = JSON.parse(e.postData.contents);
    } catch (parseError) {
      return buildErrorResponse("JSON inválido no corpo da requisição.", 400);
    }

    const validation = validateQaRecord(record);
    if (!validation.valid) {
      return buildErrorResponse("Dados inválidos: " + validation.errors.join(" | "), 422);
    }

    const isEdit = record.ID !== undefined && record.ID !== null && String(record.ID).trim() !== "";
    let result;

    if (isEdit) {
      result = updateQaRecord(record, authenticatedUser);
      return buildSuccessResponse("Registro atualizado com sucesso.", result);
    } else {
      result = createQaRecord(record, authenticatedUser);
      return buildSuccessResponse("Registro criado com sucesso.", result);
    }

  } catch (error) {
    return buildErrorResponse("Erro ao processar a requisição POST: " + error.message, 500);
  }
}
```

!!! info "doPost usa getAuthenticatedUser, não isTokenValid"
    Diferente de `doGet`, o `doPost` precisa saber **quem** está fazendo a requisição — não só se
    o token é válido — porque `createQaRecord`/`updateQaRecord` usam `authenticatedUser.fullName`
    para preencher `Responsável` automaticamente. Por isso chama `getAuthenticatedUser(params)`
    diretamente, em vez de `isTokenValid(params)`.

!!! info "Um único endpoint para criar e editar"
    A decisão entre criar ou editar é inteiramente baseada na presença do campo `ID` no corpo da
    requisição — não existem endpoints HTTP separados.
