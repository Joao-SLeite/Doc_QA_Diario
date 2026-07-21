# Visão Geral do Backend

O backend é composto por **Google Apps Script**, conectado a uma planilha do **Google Sheets**,
publicado como um Web App que expõe uma API REST consumida pelo frontend.

O objetivo funcional do sistema é registrar, diariamente, os testes de controle de qualidade (QA)
realizados em equipamentos de radioterapia — checklist de segurança, parâmetros ambientais
(temperatura, umidade, pressão do gás) e coordenadas do isocentro — permitindo consulta histórica
e visualização de tendências.

## Estrutura de arquivos

| Arquivo | Responsabilidade |
|---|---|
| `Config.gs` | Constantes globais: token, nomes de colunas, listas de valores válidos. |
| `Response.gs` | Monta as respostas JSON padronizadas (sucesso e erro). |
| `Validation.gs` | Valida token de autenticação e dados de um registro de QA. |
| `QaService.gs` | CRUD completo na planilha: leitura, criação, edição, formatação de células. |
| `Code.gs` | Pontos de entrada HTTP: `doGet()` e `doPost()`. |

Essa separação segue o princípio de responsabilidade única: se um dia a fonte de dados mudar (por
exemplo, de Google Sheets para um banco de dados), apenas o `QaService.gs` precisaria ser
reescrito — os demais arquivos permaneceriam intactos.

!!! tip "Por onde começar"
    Se você só precisa **adicionar ou renomear uma coluna**, vá direto para
    [Adicionar uma nova coluna](adicionar-coluna.md) — o guia lista exatamente quais arquivos
    tocar. As páginas anteriores explicam o funcionamento interno para quem for além disso.
