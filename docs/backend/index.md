# Visão Geral do Backend

O backend é composto por **Google Apps Script**, conectado a uma planilha do **Google Sheets**,
publicado como um Web App que expõe uma API REST consumida pelo frontend.

O objetivo funcional do sistema é registrar, diariamente, os testes de controle de qualidade (QA)
realizados em dois aceleradores lineares — **TrueBeam** e **Artiste** — cobrindo condições
ambientais (pressão do gás SF6, temperatura/pressão do chiller, temperatura e umidade da sala),
testes de funcionalidades mecânicas e de segurança (checklist OK/NOK), e localização do isocentro
via IGRT (Lat/Vert/Long).

## Estrutura de arquivos

| Arquivo | Responsabilidade |
|---|---|
| `Config.gs` | Constantes globais: nome da aba, colunas, equipamentos válidos, tolerâncias. |
| `Response.gs` | Monta as respostas JSON padronizadas (sucesso e erro). |
| `Validation.gs` | Valida o token (assinado, compartilhado com a API de Auth) e os dados de um registro de QA. |
| `QaService.gs` | CRUD completo na planilha: leitura, criação, edição, cálculo de Status Geral e tolerância do isocentro. |
| `Code.gs` | Pontos de entrada HTTP: `doGet()` e `doPost()`. |

Essa separação segue o princípio de responsabilidade única: se um dia a fonte de dados mudar (por
exemplo, de Google Sheets para um banco de dados), apenas o `QaService.gs` precisaria ser
reescrito — os demais arquivos permaneceriam intactos.

!!! info "Este backend não gerencia usuários"
    Login, criação de conta e senha são responsabilidade de um projeto **separado**, a
    [API central de Autenticação](../auth-api/index.md). Este backend só **valida** o token
    emitido por ela — não cria, não armazena, não verifica credenciais de usuário.

!!! tip "Por onde começar"
    Se você só precisa **adicionar ou renomear uma coluna**, vá direto para
    [Adicionar uma nova coluna](adicionar-coluna.md) — o guia lista exatamente quais arquivos
    tocar. As páginas anteriores explicam o funcionamento interno para quem for além disso.
