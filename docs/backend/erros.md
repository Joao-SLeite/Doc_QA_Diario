# Tratamento de Erros e Casos de Borda

| Situação | Comportamento da API |
|---|---|
| Token ausente, inválido ou expirado | `success: false`, `statusCode: 401`, nenhuma operação é executada. |
| Corpo do POST ausente | `success: false`, `statusCode: 400` ("Corpo da requisição ausente."). |
| JSON malformado no corpo do POST | `success: false`, `statusCode: 400` ("JSON inválido no corpo da requisição."). |
| Campo obrigatório ausente/inválido | `success: false`, `statusCode: 422`, com a lista de todos os erros encontrados. |
| `Pessão do Chiller` ausente para `Artiste` | `success: false`, `statusCode: 422` — mensagem específica citando o equipamento. |
| `Equipamento` fora de `TrueBeam`/`Artiste` | `success: false`, `statusCode: 422`. |
| ID não encontrado (edição) | Exceção capturada por `Code.gs`, retornada como `statusCode: 500` com a mensagem do erro. |
| Erro inesperado em qualquer camada | Capturado pelo `try/catch` de `doGet`/`doPost`, retornado como `statusCode: 500`. |

!!! info "Lembrete"
    O HTTP sempre responde 200 — o status real da operação está sempre no campo `statusCode`
    dentro do corpo JSON. Veja [Response.gs](response.md) para mais detalhes.

!!! warning "Token expirado é diferente de token nunca válido"
    Como o token tem uma claim `exp` (expiração), um usuário logado há muito tempo pode passar a
    receber 401 mesmo sem nenhuma ação inválida — é esperado, e significa que precisa fazer login
    de novo na [API central de Autenticação](../auth-api/index.md).
