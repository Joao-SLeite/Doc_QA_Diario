# Autenticação por Token

A autenticação é simples e *stateless*: um token fixo, definido em `Config.gs`, deve acompanhar
toda requisição como parâmetro de query string.

```text
GET  https://SEU_DOMINIO/exec?token=sirio123
POST https://SEU_DOMINIO/exec?token=sirio123
```

Não há sessão, expiração ou múltiplos usuários — é um modelo adequado para uso interno/
departamental, mas **não deve ser considerado seguro para exposição pública ampla**.

!!! warning "Recomendações de segurança"
    1. Use um token longo e aleatório, não uma palavra previsível.
    2. Restrinja o compartilhamento da URL de implantação.
    3. Considere, no futuro, um esquema de autenticação por usuário caso o sistema cresça.

## Como o frontend usa o token

No projeto React, o token é digitado pelo usuário na tela de Login, validado contra a API, e então
salvo em `sessionStorage` via Zustand — sendo injetado automaticamente em toda requisição
subsequente por um interceptor do Axios. Veja mais em
[Frontend → Visão Geral](../frontend/index.md).
