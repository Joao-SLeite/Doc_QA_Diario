# Tratamento de Erros e Casos de Borda

| Situação | Comportamento da API |
|---|---|
| Token ausente ou incorreto | `success: false`, `statusCode: 401`, nenhuma operação é executada. |
| Corpo do POST ausente | `success: false`, `statusCode: 400` ("Corpo da requisição ausente."). |
| JSON malformado no corpo do POST | `success: false`, `statusCode: 400` ("JSON inválido no corpo da requisição."). |
| Campo obrigatório ausente/inválido | `success: false`, `statusCode: 422`, com a lista de todos os erros encontrados. |
| ID não encontrado (edição) | Exceção capturada por `Code.gs`, retornada como `statusCode: 500` com a mensagem do erro. |
| Erro inesperado em qualquer camada | Capturado pelo `try/catch` de `doGet`/`doPost`, retornado como `statusCode: 500`. |

!!! info "Lembrete"
    O HTTP sempre responde 200 — o status real da operação está sempre no campo `statusCode`
    dentro do corpo JSON. Veja [Response.gs](response.md) para mais detalhes.
