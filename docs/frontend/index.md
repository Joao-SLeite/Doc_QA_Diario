# Visão Geral do Frontend

O frontend é um projeto **React 18 + TypeScript** (modo *strict*) **+ Vite**, que consome duas
APIs REST via Axios: o [backend do QA Diário](../backend/index.md) e a
[API central de Autenticação](../auth-api/index.md).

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
| HTTP client | Axios (duas instâncias — QA Diário e Auth) |
| Formulários | React Hook Form + Zod |
| Estado global | Zustand (persist em Session Storage) |
| Notificações | React Toastify |
| Ícones | React Icons |
| Gráficos | ApexCharts |
| Estilização | CSS Modules (sem bibliotecas de UI) |

## Duas APIs, dois clientes Axios

```javascript title="services/api.ts"
export const api = axios.create({ baseURL: import.meta.env.VITE_API_URL, ... });      // QA Diário
export const authApi = axios.create({ baseURL: import.meta.env.VITE_AUTH_API_URL, ... }); // Auth
```

Só `api` (QA Diário) tem o interceptor que injeta o token automaticamente e desloga em caso de
401 — `authApi` é chamada explicitamente com ou sem token, dependendo da ação (login não precisa
de token; `createUser`/`resetPassword`/`listUsers` precisam). Veja mais em
[Autenticação no frontend](autenticacao.md).

!!! warning "Content-Type: text/plain, não application/json"
    As duas instâncias usam `Content-Type: text/plain;charset=utf-8`, mesmo enviando JSON no
    corpo. Não é engano: `application/json` faz o navegador disparar uma requisição de
    *preflight* (`OPTIONS`) antes do POST — e Web Apps do Apps Script não respondem a `OPTIONS`.
    `text/plain` evita esse preflight; o Apps Script lê o corpo do mesmo jeito (`e.postData.contents`),
    então nada muda do lado do backend.

!!! tip "Por onde começar"
    Se você só precisa **adicionar ou renomear uma coluna**, vá direto para
    [Adicionar uma nova coluna](adicionar-coluna.md) ou
    [Renomear uma coluna existente](renomear-coluna.md).
