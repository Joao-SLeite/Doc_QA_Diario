# Exemplo Prático Completo

Preenchendo o [modelo de prompt](prompt-ia.md) para o caso real usado como exemplo neste site
(nova coluna "Dose de Referência (cGy)"), o prompt preenchido ficaria assim:

```text title="Exemplo preenchido"
Preciso alterar uma coluna da planilha do sistema "QA Diário em Radioterapia" e propagar
essa mudança no frontend (React + TypeScript + Vite). [...]

TIPO DE ALTERAÇÃO: adicionar nova coluna

SE FOR ADICIONAR:
  Nome do novo campo: "Dose de Referência (cGy)"
  Tipo do campo: numérico
  É obrigatório no formulário? sim
  Deve aparecer como coluna na tabela do Dashboard? não
  Deve aparecer como Card de indicador no topo do Dashboard? sim, label "Dose de
    Referência", unidade "cGy"
  Em qual seção do formulário deve entrar? "Parâmetros Ambientais"

[... restante do modelo igual ...]
```

Esse nível de detalhe evita que a IA (ou você mesmo, seguindo manualmente) precise adivinhar
decisões de produto — como se o campo deve ou não aparecer no Dashboard —, reduzindo o risco de
retrabalho.

## Onde ver o resultado completo desse exemplo

O passo a passo completo de código para esse mesmo exemplo (Dose de Referência) está detalhado em:

- [Backend → Adicionar uma nova coluna](../backend/adicionar-coluna.md)
- [Frontend → Adicionar uma nova coluna](adicionar-coluna.md)
