# Erros Comuns e Como Diagnosticá-los

| Sintoma | Causa provável | Onde olhar |
|---|---|---|
| Campo aparece como `undefined` na tela, mas o TypeScript não aponta erro nenhum | Nome do campo em `models/Qa.ts` não bate, caractere por caractere, com o nome real retornado pela API | Comparar a resposta real da API (aba Network do navegador) com `models/Qa.ts` |
| Erro de tipo do TS ao compilar, apontando para `QaForm.tsx` ou `QaTable.tsx` | O campo foi renomeado em `models/Qa.ts` mas esqueceram de atualizar um dos usos | Rodar `npx tsc -b` e seguir a lista de erros, arquivo por arquivo |
| Formulário não valida o novo campo (aceita vazio, por exemplo) | Faltou adicionar a regra em `schemas/qa.schema.ts` | `schemas/qa.schema.ts` |
| Campo novo não aparece no formulário, mesmo depois de adicionar o Input | O novo `<Input />` foi adicionado fora do `<form>`, ou o `register()` usa uma string diferente da declarada em `models/Qa.ts` | `pages/QaForm/QaForm.tsx` |

!!! example "Caso real já resolvido neste projeto"
    Já enfrentamos um problema parecido: um toast do React Toastify fechava instantaneamente
    porque uma regra global de CSS (`@media (prefers-reduced-motion: reduce)`) zerava a duração de
    **todas** as animações da página, inclusive a barra de progresso do toast — que é quem dispara
    o fechamento automático. A lição: erros de comportamento nem sempre estão no componente que
    você está olhando; erros de CSS/JS global às vezes "vazam" para bibliotecas de terceiros.
