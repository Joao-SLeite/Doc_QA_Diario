# Modelo de Prompt de IA — Pronto para Usar

Copie o modelo abaixo, preencha os campos entre colchetes `[ ]` descrevendo a alteração real que
você precisa, e cole em uma conversa com uma IA de código (Claude, ChatGPT, etc.) junto com os
arquivos do projeto — ou peça para a IA localizar os arquivos no repositório aberto, se estiver
usando um assistente com acesso ao código (como Claude Code).

```text title="Prompt — copie e preencha"
Preciso alterar uma coluna da planilha do sistema "QA Diário em Radioterapia" e propagar
essa mudança no frontend (React + TypeScript + Vite). O frontend NÃO é dinâmico: cada nome
de coluna existe como string literal em vários arquivos, então preciso que você atualize
TODOS os pontos relevantes de forma consistente.

TIPO DE ALTERAÇÃO: [ escolha um: "renomear coluna existente" ou "adicionar nova coluna" ]

SE FOR RENOMEAR:
  Nome atual do campo (exatamente como está em src/models/Qa.ts): ["Nome Atual (unidade)"]
  Novo nome do campo: ["Novo Nome (unidade)"]

SE FOR ADICIONAR:
  Nome do novo campo (como deve aparecer, entre aspas, igual ao cabeçalho da planilha/API):
    ["Nome do Campo (unidade)"]
  Tipo do campo: [ numérico / checklist OK-NOK / texto livre / lista fixa de opções ]
  Se for lista fixa de opções, quais são os valores permitidos: [ex: "OK", "NOK", "PENDENTE"]
  É obrigatório no formulário? [ sim / não ]
  Deve aparecer como coluna na tabela do Dashboard? [ sim / não ]
  Deve aparecer como Card de indicador no topo do Dashboard? [ sim / não, e se sim, com qual
    label/unidade visível ]
  Em qual seção (fieldset) do formulário deve entrar? [ex: "Parâmetros Ambientais"]

ARQUIVOS QUE PODEM PRECISAR DE ALTERAÇÃO (atualize todos os que se aplicarem ao meu caso):
  - src/models/Qa.ts
  - src/schemas/qa.schema.ts
  - src/pages/QaForm/QaForm.tsx
  - src/components/QaTable/QaTable.tsx
  - src/pages/Dashboard/Dashboard.tsx
  - src/components/IsoTrendChart/IsoTrendChart.tsx (apenas se envolver coordenadas do isocentro)

IMPORTANTE:
  1. Não altere nenhum outro campo além do solicitado.
  2. Não invente valores de exemplo, unidades ou opções que eu não informei — se faltar alguma
     informação, pergunte antes de aplicar a mudança.
  3. Ao final, rode (ou me diga como rodar) "npx tsc -b", "npx eslint src" e "yarn build"
     para confirmar que o projeto continua compilando sem erros.
  4. Me devolva um resumo, arquivo por arquivo, do que foi alterado.
```

!!! tip "Por que este prompt funciona bem"
    Ele obriga a IA (ou você mesmo, seguindo manualmente) a decidir, **antes** de tocar no código,
    onde exatamente o campo deve aparecer (tabela? card? obrigatório?) — evitando que decisões de
    produto sejam "adivinhadas" no meio da implementação, o que costuma gerar retrabalho.

Veja um exemplo do prompt já preenchido em [Exemplo Prático Completo](exemplo-pratico.md).
