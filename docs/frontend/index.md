# Visão Geral do Frontend

O frontend é um projeto **React 18 + TypeScript** (modo *strict*) **+ Vite**, que consome a API
REST do backend (Google Apps Script) via Axios.

Diferente do backend — que lê os cabeçalhos da planilha dinamicamente em tempo de execução —, o
frontend é **fortemente tipado**: cada nome de coluna da planilha existe como uma string literal
espalhada por vários arquivos TypeScript, verificada em tempo de compilação. Isso traz segurança
(o projeto não compila se um campo for usado errado), mas exige que, ao renomear ou adicionar uma
coluna, **vários arquivos sejam atualizados em conjunto**, e não apenas um.

Esta seção tem um foco prático: para cada tipo de alteração na planilha, mostra exatamente quais
arquivos abrir e o que mudar em cada um, além de fornecer um comando de busca e um
[modelo de prompt de IA](prompt-ia.md) para automatizar o processo.

## Stack utilizada

| Camada | Tecnologia |
|---|---|
| Framework | React 18 |
| Linguagem | TypeScript (strict) |
| Build tool | Vite |
| Roteamento | React Router DOM v6 |
| HTTP client | Axios |
| Formulários | React Hook Form + Zod |
| Estado global | Zustand (persist em Session Storage) |
| Notificações | React Toastify |
| Ícones | React Icons |
| Gráficos | ApexCharts |
| Estilização | CSS Modules (sem bibliotecas de UI) |

!!! tip "Por onde começar"
    Se você só precisa **adicionar ou renomear uma coluna**, vá direto para
    [Adicionar uma nova coluna](adicionar-coluna.md) ou
    [Renomear uma coluna existente](renomear-coluna.md) — os guias listam exatamente quais
    arquivos tocar.
