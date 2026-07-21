# Code.gs — Endpoints da API

Ponto de entrada exigido pelo Google Apps Script ao publicar o projeto como Web App. Contém apenas
dois handlers, ambos protegidos por `try/catch`: qualquer exceção não tratada nas camadas
inferiores é convertida em uma resposta de erro HTTP 500 (no corpo JSON), em vez de quebrar a
execução silenciosamente.

## `doGet(e)`

1. Valida o token via `isTokenValid()`.
2. Chama `getAllQaRecords()`.
3. Devolve a lista completa via `buildSuccessResponse()`.

## `doPost(e)`

1. Valida o token.
2. Faz o parse do corpo (`e.postData.contents`) como JSON.
3. Executa `validateQaRecord()`; se inválido, retorna HTTP 422.
4. Decide entre **criação** e **edição** checando se o campo `ID` foi enviado e é válido.
5. Chama `createQaRecord()` ou `updateQaRecord()` conforme o caso.

```javascript
function doPost(e) {
  try {
    const params = (e && e.parameter) || {};
    if (!isTokenValid(params)) {
      return buildErrorResponse("Token de autenticação inválido ou ausente.", 401);
    }

    const record = JSON.parse(e.postData.contents);
    const validation = validateQaRecord(record);
    if (!validation.valid) {
      return buildErrorResponse("Dados inválidos: " + validation.errors.join(" | "), 422);
    }

    const isEdit = record.ID !== undefined && record.ID !== null && String(record.ID).trim() !== "";
    const result = isEdit ? updateQaRecord(record) : createQaRecord(record);

    return buildSuccessResponse(
      isEdit ? "Registro atualizado com sucesso." : "Registro criado com sucesso.",
      result
    );
  } catch (error) {
    return buildErrorResponse("Erro ao processar a requisição POST: " + error.message, 500);
  }
}
```

!!! info "Um único endpoint para criar e editar"
    A decisão entre criar ou editar é inteiramente baseada na presença do campo `ID` no corpo da
    requisição — não existem endpoints HTTP separados (não há distinção entre "POST /create" e
    "POST /update"; ambos usam o mesmo endpoint POST).
