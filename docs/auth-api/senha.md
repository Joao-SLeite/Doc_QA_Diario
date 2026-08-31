# Fluxo de Senha (Criação e Reset)

A decisão mais importante desta versão da API de Auth: **quem define a senha é sempre o Admin**,
não o backend. Não existe mais senha auto-gerada em nenhum fluxo.

## Por que essa mudança

Na primeira versão, `createUser`/`resetUserPassword` geravam uma senha aleatória e a devolviam
**uma única vez** na resposta, cabendo ao Admin repassar ao usuário por fora do sistema (não há
email cadastrado). Funcionava, mas exigia um passo manual extra (copiar a senha gerada e enviar
por WhatsApp/verbalmente) logo depois de um fluxo que já tinha vários passos.

A decisão do projeto foi simplificar: o Admin já está, fisicamente ou por telefone, em contato
com a pessoa que vai usar a conta — então ele mesmo digita a senha combinada, com confirmação,
direto na tela.

## Criação de usuário

```mermaid
sequenceDiagram
    participant Admin
    participant Frontend
    participant API as API de Auth

    Admin->>Frontend: Preenche dados + senha + confirmar senha
    Frontend->>Frontend: Valida senha === confirmarSenha (Zod)
    Frontend->>API: POST { action: "createUser", ...dados, password }
    API->>API: validateCreateUserPayload (inclui checar password)
    API->>API: createUser(payload) — hash da senha, grava
    API-->>Frontend: Usuário criado (sem senha/hash na resposta)
    Frontend-->>Admin: Toast de sucesso
```

## Reset de senha

Mesmo padrão — o Admin define a **nova** senha do usuário-alvo, com confirmação:

```mermaid
sequenceDiagram
    participant Admin
    participant Frontend
    participant API as API de Auth

    Admin->>Frontend: Seleciona usuário → Resetar senha
    Admin->>Frontend: Digita nova senha + confirmar
    Frontend->>API: POST { action: "resetPassword", username, password }
    API->>API: validateResetPasswordPayload
    API->>API: resetUserPassword(username, newPassword) — novo salt + hash
    API-->>Frontend: { username, fullName } (sem senha)
    Frontend-->>Admin: Toast de sucesso
```

## Validação de senha (dupla camada)

| Camada | Onde | O que checa |
|---|---|---|
| 1 — Frontend | `schemas/createUser.schema.ts` (Zod, `.refine()`) | `password === confirmPassword`, tamanho mínimo |
| 2 — Backend (validação) | `Validation.gs` (`validateCreateUserPayload`/`validateResetPasswordPayload`) | Tamanho mínimo (`MIN_PASSWORD_LENGTH`) |
| 3 — Backend (serviço) | `UserService.gs` (`assertValidPassword`) | Mesma checagem, como última linha de defesa |

!!! warning "Por que três camadas para a mesma regra"
    A camada 1 (frontend) existe para dar feedback imediato ao usuário. As camadas 2 e 3
    (backend) existem porque o frontend **nunca** deve ser a única linha de defesa — alguém
    poderia chamar a API diretamente, pulando a validação do frontend. Isso segue o mesmo
    princípio já visto no [backend do QA Diário](../backend/arquitetura.md#campos-calculados-vs-campos-do-usuario):
    nunca confiar cegamente no cliente para regras que importam.

## Configuração necessária

```javascript title="Config.gs da API de Auth"
const MIN_PASSWORD_LENGTH = 6; // ajuste o valor se quiser outra regra
```

!!! danger "Erro comum: MIN_PASSWORD_LENGTH not defined"
    Se `Config.gs` não tiver essa constante (ou tiver com o nome digitado errado, ex:
    `MIN_PASSAWORD_LENGHT`), tanto a criação quanto o reset de senha quebram imediatamente —
    porque as duas ações compartilham a mesma checagem. Confira a grafia exata:
    `MIN_PASSWORD_LENGTH`.
