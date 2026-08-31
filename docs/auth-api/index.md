# Visão Geral da API Central de Autenticação

Projeto Apps Script **separado** do backend do QA Diário, conectado à sua própria planilha
(usuários e log de autenticação). Centraliza login, criação de contas e reset de senha para
todas as aplicações que compartilham o mesmo `AUTH_SECRET` — hoje, o QA Diário; no futuro,
qualquer outro sistema construído com a mesma arquitetura.

## Por que uma API separada

- Um único lugar para gerenciar quem tem acesso a quais sistemas.
- As demais APIs (como o QA Diário) **não guardam senha nenhuma** — só validam a assinatura do
  token, localmente, sem depender de rede.
- Trocar ou desativar um usuário acontece em um único lugar.

## Estrutura de arquivos

| Arquivo | Responsabilidade |
|---|---|
| `Config.gs` | Constantes: nomes de aba, `AUTH_SECRET`, `MIN_PASSWORD_LENGTH`, tipos de conta, admin padrão. |
| `Validation.gs` | Geração/verificação do token assinado (HMAC-SHA256) e validação de payloads. |
| `UserService.gs` | CRUD de usuários: hash de senha, criação, login, reset de senha, log de auditoria. |
| `Code.gs` | Endpoints HTTP: `login`, `createUser`, `resetPassword`, `whoami`, `listUsers`. |

## Sem autocadastro público

**Não existe** endpoint HTTP para criar o primeiro usuário. Contas só são criadas por um Admin já
autenticado (`action: "createUser"`). O primeiro Admin do sistema é criado rodando
`seedDefaultAdmin()` manualmente, uma única vez, pelo editor do Apps Script — não é exposto via
HTTP, então ninguém de fora do editor consegue chamá-lo.

```javascript
// Rode isso UMA VEZ, selecionando "seedDefaultAdmin" no menu de funções do editor:
function seedDefaultAdmin() {
  if (findUserByRegistrationNumber(DEFAULT_ADMIN_USERNAME)) {
    Logger.log('Admin padrão já existe — nada a fazer.');
    return;
  }
  // ... cria o usuário com DEFAULT_ADMIN_USERNAME / DEFAULT_ADMIN_PASSWORD
}
```

!!! danger "Troque a senha padrão imediatamente"
    `DEFAULT_ADMIN_PASSWORD` fica escrita no código-fonte do `Config.gs`. Assim que fizer o
    primeiro login, use a tela **Usuários → Resetar senha** para trocá-la.

## Fluxo de senha (a diferença mais importante desta versão)

Diferente de uma primeira versão deste sistema (que gerava senha automaticamente), **quem define
a senha é sempre o Admin**, no momento de criar ou resetar a conta — com confirmação, direto na
tela. O backend nunca gera nem devolve senha nenhuma. Veja o fluxo completo em
[Fluxo de senha](senha.md).

!!! tip "Por onde começar"
    Se você só precisa entender o token compartilhado com as outras APIs, vá direto para
    [Validation.gs — Token assinado](validation.md). Se é sobre como a senha funciona, vá para
    [Fluxo de senha](senha.md).
