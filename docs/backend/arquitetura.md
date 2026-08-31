# Arquitetura do Backend

O backend segue uma arquitetura em camadas simples, típica de projetos em Apps Script, separando
responsabilidades em arquivos distintos:

- **Code.gs** — camada de entrada (*controller*): recebe requisições HTTP, identifica o usuário
  autenticado a partir do token, e orquestra a resposta.
- **Config.gs** — configuração central: nomes de colunas, equipamentos válidos, tolerâncias do
  isocentro, campos condicionais por equipamento.
- **Validation.gs** — camada de validação: verifica a assinatura do token (sem depender de rede)
  e garante que os dados recebidos estão corretos antes de qualquer gravação.
- **QaService.gs** — camada de serviço/negócio: toda a leitura e escrita na planilha, além do
  cálculo automático de `Status Geral` e da diferença de isocentro.
- **Response.gs** — camada de apresentação: padroniza o formato JSON de toda resposta da API.

## Fluxo de uma requisição

```text
Frontend (fetch/axios)
   |
   |  GET ou POST ?token=<token assinado>
   v
Code.gs (doGet / doPost)
   |-- Validation.gs   -> getAuthenticatedUser(params): valida a assinatura do token
   |                       localmente (HMAC-SHA256, mesmo AUTH_SECRET da API de Auth)
   |-- Validation.gs   -> valida os dados do registro (POST)
   |-- QaService.gs    -> calcula Status Geral e diferença de isocentro;
   |                       sobrescreve Responsável (usuário do token) e Data (Timestamp)
   |-- QaService.gs    -> lê/grava na planilha (Google Sheets)
   |-- Response.gs     -> formata a resposta em JSON padronizado
   v
Resposta JSON (success, message, generatedAt, count, data)
```

!!! info "Sem chamada de rede para validar o token"
    `getAuthenticatedUser(params)` recalcula a assinatura HMAC do token localmente — não faz
    nenhuma requisição HTTP para a API central de Autenticação. Os dois projetos só precisam
    compartilhar o mesmo valor de `AUTH_SECRET` (Script Properties) para que isso funcione. Veja
    o algoritmo completo em [Validation.gs — Validações e token](validation.md).

## Campos calculados vs. campos do usuário

Uma característica central desta versão do backend: vários campos **nunca são aceitos do
cliente**, mesmo que venham no corpo da requisição — o backend sempre os sobrescreve:

| Campo | Fonte real | Onde |
|---|---|---|
| `ID` | Sequencial, calculado no backend | `QaService.gs → getNextId()` |
| `Timestamp` | Data/hora do servidor no momento da criação | `QaService.gs → createQaRecord()` |
| `Data` | Copiada do `Timestamp` na criação; preservada na edição | `QaService.gs` |
| `Responsável` | Nome do usuário autenticado (decodificado do token) | `QaService.gs`, usando `Code.gs → getAuthenticatedUser()` |
| `Status Geral` | Calculado a partir do checklist e da tolerância do isocentro | `QaService.gs → calculateStatusGeral()` |
| `IGRT_Iso ... Dif (mm)` | Calculado a partir do valor medido (cm) enviado pelo cliente | `QaService.gs → calculateIsoDiffMm()` |

!!! danger "Por que isso importa"
    Antes desta versão, tanto `Responsável` quanto `Status Geral` eram digitados livremente no
    formulário — qualquer pessoa com um token válido podia gravar um registro em nome de outra
    pessoa, ou marcar `OK` manualmente mesmo com um teste reprovado. Ambos os casos foram
    fechados adotando o mesmo princípio: **dados que representam uma verdade do sistema nunca
    devem ser confiados ao cliente**, mesmo que o frontend normalmente preencha certo.
