# Erros Comuns e Como Diagnosticá-los

| Sintoma | Causa provável | Onde olhar |
|---|---|---|
| Campo aparece como `undefined` na tela, mas o TypeScript não aponta erro nenhum | Nome do campo em `models/Qa.ts` não bate, caractere por caractere, com o nome real retornado pela API | Comparar a resposta real da API (aba Network do navegador) com `models/Qa.ts` |
| Erro de tipo do TS ao compilar, apontando para `QaForm.tsx` ou `QaTable.tsx` | O campo foi renomeado em `models/Qa.ts` mas esqueceram de atualizar um dos usos | Rodar `npx tsc -b` e seguir a lista de erros, arquivo por arquivo |
| Formulário não valida o novo campo (aceita vazio, por exemplo) | Faltou adicionar a regra em `schemas/qa.schema.ts` | `schemas/qa.schema.ts` |
| Campo novo não aparece no formulário, mesmo depois de adicionar o Input | O novo `<Input />` foi adicionado fora do `<form>`, ou o `register()` usa uma string diferente da declarada em `models/Qa.ts` | `pages/QaForm/QaForm.tsx` |
| Login/criar usuário/resetar senha falha com "X is not defined" | Constante faltando no `Config.gs` da **API de Auth** (ex: `MIN_PASSWORD_LENGTH`) | [Auth → Fluxo de senha](../auth-api/senha.md) |
| Todo POST falha com erro de CORS no navegador | `Content-Type` da instância Axios está como `application/json` em vez de `text/plain` | `services/api.ts` — ver [Visão Geral do Frontend](index.md) |
| Editar um registro não recupera os campos de isocentro (Iso Lat/Vert/Long) | **Esperado, não é bug** — a API só devolve a diferença calculada (mm), nunca o valor bruto em cm | [Campos automáticos](campos-automaticos.md) |
| Chamadas à API disparando repetidamente, muito mais rápido que o esperado | Componente remontando em loop (ex: efeito com dependência instável, ou auto-refresh mal configurado) | Aba Network do DevTools — se o initiator repete o mesmo arquivo/linha em alta frequência, é sinal de remontagem, não de um único fetch lento |

!!! example "Caso real já resolvido neste projeto"
    Um toast do React Toastify fechava instantaneamente porque uma regra global de CSS
    (`@media (prefers-reduced-motion: reduce)`) zerava a duração de **todas** as animações da
    página, inclusive a barra de progresso do toast — que é quem dispara o fechamento
    automático. A lição: erros de comportamento nem sempre estão no componente que você está
    olhando; regras de CSS/JS globais às vezes "vazam" para bibliotecas de terceiros.

!!! example "Outro caso real: dois nomes de campo divergentes"
    Em uma versão anterior deste projeto, o backend usava `"Pressão do Gás (psi)"` enquanto o
    frontend esperava `"Pressão Gás (psi)"` — os dois times corrigiram em momentos diferentes, e
    o campo ficou `undefined` silenciosamente por um tempo até alguém notar. É exatamente o tipo
    de erro que o [Mapa de Propagação](mapa-propagacao.md) existe para evitar.
