# Arquitetura do Backend

O backend segue uma arquitetura em camadas simples, típica de projetos em Apps Script, separando
responsabilidades em arquivos distintos:

- **Code.gs** — camada de entrada (*controller*): recebe requisições HTTP e orquestra a resposta.
- **Config.gs** — configuração central: nomes de colunas, token, listas de valores válidos.
- **Validation.gs** — camada de validação: garante que os dados recebidos estão corretos antes de
  qualquer gravação.
- **QaService.gs** — camada de serviço/negócio: toda a leitura e escrita na planilha (Google
  Sheets) acontece aqui.
- **Response.gs** — camada de apresentação: padroniza o formato JSON de toda resposta da API.

## Fluxo de uma requisição

```text
Frontend (fetch/axios)
   |
   |  GET ou POST ?token=...
   v
Code.gs (doGet / doPost)
   |-- Validation.gs   -> valida token e dados
   |-- QaService.gs    -> lê/grava na planilha (Google Sheets)
   |-- Response.gs     -> formata a resposta em JSON padronizado
   v
Resposta JSON (success, message, generatedAt, count, data)
```

## Por que essa separação importa

Cada camada tem uma única razão para mudar:

| Camada | Muda quando... |
|---|---|
| `Config.gs` | Uma coluna é renomeada/adicionada, ou o token precisa trocar. |
| `Validation.gs` | Uma nova regra de negócio precisa ser aplicada a um campo específico. |
| `QaService.gs` | A forma de ler/gravar na planilha muda (ex: nova lógica de formatação). |
| `Code.gs` | Um novo endpoint HTTP precisa ser criado (raro). |
| `Response.gs` | O formato padrão de resposta da API muda (raro). |

Isso explica por que, na maioria das manutenções do dia a dia (como adicionar uma coluna),
**apenas `Config.gs` precisa ser editado** — os demais arquivos leem suas listas dinamicamente.
