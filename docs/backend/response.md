# Response.gs — Padronização de Respostas

Garante que toda resposta da API, seja sucesso ou erro, siga exatamente o mesmo formato JSON. Isso
evita que o frontend precise tratar formatos diferentes dependendo do endpoint.

## `buildSuccessResponse(message, data)`

Monta a resposta de sucesso, calculando automaticamente o campo `count` (quantidade de itens, se
`data` for uma lista) e `generatedAt` (timestamp da resposta).

```json
{
  "success": true,
  "message": "Registros de QA Diário recuperados com sucesso.",
  "generatedAt": "2026-07-18T10:32:00.000Z",
  "count": 11,
  "data": [ { "ID": 1, "...": "..." } ]
}
```

## `buildErrorResponse(message, statusCode)`

Monta a resposta de erro. Importante: como o Google Apps Script sempre responde HTTP 200 (mesmo em
erros de negócio), o campo `statusCode` dentro do corpo JSON é quem informa o tipo de erro (401
para token inválido, 422 para dados inválidos, etc.).

```json
{
  "success": false,
  "message": "Token de autenticação inválido ou ausente.",
  "generatedAt": "2026-07-18T10:32:00.000Z",
  "count": 0,
  "data": null,
  "statusCode": 401
}
```

!!! info "Por que HTTP sempre 200?"
    O Google Apps Script Web App não permite controlar livremente o status code HTTP da resposta —
    por isso a API sempre responde 200, e o cliente (frontend) deve checar o campo `success` e o
    `statusCode` dentro do corpo JSON para saber o resultado real da operação.
