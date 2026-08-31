# Segurança e Boas Práticas

- **`AUTH_SECRET` precisa ser idêntico** entre esta API e qualquer API que valide o token dela
  (hoje, o [backend do QA Diário](../backend/validation.md)) — é a única forma de validação
  local funcionar. Trate como uma senha: nunca commite em repositório público, nunca compartilhe
  em capturas de tela.

- **Senha nunca é armazenada nem logada em texto puro** — só o hash (SHA-256 de `salt+senha`) e o
  `salt`. `sanitizeUser()` remove os dois antes de qualquer resposta da API.

- **Rate limiting de login** (`LOGIN_MAX_ATTEMPTS` por `LOGIN_ATTEMPTS_WINDOW_SECONDS`) evita
  ataques de força bruta contra uma conta específica.

- **Sem autocadastro público** — toda conta nasce de um Admin já autenticado, ou do
  `seedDefaultAdmin()` rodado manualmente uma única vez.

- **Log de auditoria** (`AuthLogs`) registra todo login (sucesso/falha), criação de conta e
  reset de senha, com quem fez a ação — importante para investigar qualquer uso indevido.

- **Token com expiração** (`exp`, `TOKEN_EXPIRATION_MS`) — um token vazado tem validade limitada,
  não é permanente.

!!! danger "Troque a senha padrão do Admin imediatamente"
    `DEFAULT_ADMIN_PASSWORD` (usada só na primeira execução de `seedDefaultAdmin()`) fica escrita
    no código-fonte. Assim que o primeiro login for feito, resete essa senha pela tela
    **Usuários**.

!!! warning "Isso não é uma auditoria de segurança completa"
    Este é um sistema de uso interno/departamental, com um modelo de ameaça correspondente. Para
    um contexto de exposição pública mais ampla, avalie itens adicionais como rotação periódica
    de `AUTH_SECRET`, política de expiração de senha, e autenticação multifator.
