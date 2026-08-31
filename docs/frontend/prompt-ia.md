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
  Obrigatório para todo equipamento, ou só para um equipamento específico (como
    "Pessão do Chiller", só para Artiste)? [ todos / só para: ___ ]
  Se for lista fixa de opções, quais são os valores permitidos: [ex: "OK", "NOK"]
  É calculado pelo backend (como Data/Responsável/Status Geral) ou digitado pelo usuário?
    [ calculado / digitado ]
  Deve aparecer como coluna na tabela do Dashboard? [ sim / não ]
  Deve aparecer como Card de indicador no topo do Dashboard? [ sim / não, e se sim, com qual
    label/unidade visível ]
  Em qual seção (fieldset) do formulário deve entrar? [ex: "Condições Ambientais"]

ARQUIVOS QUE PODEM PRECISAR DE ALTERAÇÃO (atualize todos os que se aplicarem ao meu caso):
  - src/models/Qa.ts (QaRecord e/ou QaInputFields)
  - src/schemas/qa.schema.ts
  - src/pages/QaForm/QaForm.tsx
  - src/components/QaTable/QaTable.tsx
  - src/pages/Dashboard/Dashboard.tsx
  - src/components/IsoTrendChart/IsoTrendChart.tsx (apenas se envolver coordenadas do isocentro)
  - backend: Config.gs (sempre), Validation.gs e QaService.gs (só se o campo for condicional
    por equipamento ou calculado pelo backend)

IMPORTANTE:
  1. Não altere nenhum outro campo além do solicitado.
  2. Não invente valores de exemplo, unidades ou opções que eu não informei — se faltar alguma
     informação, pergunte antes de aplicar a mudança.
  3. Se o campo for calculado pelo backend, NÃO adicione um <input> editável no formulário —
     siga o padrão de exibição somente leitura já usado para Data e Responsável.
  4. Ao final, rode (ou me diga como rodar) "npx tsc -b", "npx eslint src" e "yarn build"
     para confirmar que o projeto continua compilando sem erros.
  5. Me devolva um resumo, arquivo por arquivo, do que foi alterado.
```

!!! tip "Por que este prompt funciona bem"
    Ele obriga a IA (ou você mesmo, seguindo manualmente) a decidir, **antes** de tocar no
    código, onde exatamente o campo deve aparecer e se é calculado ou digitado — evitando que
    decisões de produto sejam "adivinhadas" no meio da implementação.

Veja um exemplo do prompt já preenchido em [Exemplo Prático Completo](exemplo-pratico.md).
