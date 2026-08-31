# Documentação — QA Diário em Radioterapia

Site de documentação técnica (MkDocs + Material) do backend do QA Diário (Google Apps Script),
da API central de Autenticação (Google Apps Script, projeto separado) e do frontend (React) do
Sistema de QA Diário em Radioterapia.

## Como rodar localmente

```bash
# 1. Crie um ambiente virtual (opcional, mas recomendado)
python3 -m venv .venv
source .venv/bin/activate      # no Windows: .venv\Scripts\activate

# 2. Instale as dependências
pip install -r requirements.txt

# 3. Rode o servidor de desenvolvimento (com live-reload)
mkdocs serve
```

Abra `http://127.0.0.1:8000` no navegador. Qualquer alteração nos arquivos `.md` atualiza a página
automaticamente.

## Como gerar o site estático (build)

```bash
mkdocs build
```

Isso gera a pasta `site/` com HTML/CSS/JS puros, prontos para hospedar em qualquer lugar (não
precisa de Python nem servidor especial para servir o resultado).

## Como publicar

### Opção 1 — Netlify / Vercel (recomendado)

1. Configure o **build command** como `pip install -r requirements.txt && mkdocs build`.
2. Configure o **publish directory** como `site`.

### Opção 2 — GitHub Pages (um comando)

```bash
mkdocs gh-deploy
```

Isso builda o site e publica automaticamente na branch `gh-pages` do repositório Git (é necessário
que o projeto já esteja versionado em um repositório com remote configurado).

### Opção 3 — Qualquer hospedagem estática

Rode `mkdocs build` e envie o conteúdo da pasta `site/` para qualquer servidor de arquivos
estáticos (S3, servidor Nginx/Apache, etc.).

## Estrutura do projeto

```text
Doc_QA_Diario/
├── mkdocs.yml              # Configuração do site (tema, navegação, plugins)
├── requirements.txt
├── .github/workflows/deploy-docs.yml   # Deploy automático via GitHub Actions
├── docs/
│   ├── index.md            # Página inicial
│   ├── stylesheets/
│   │   └── extra.css       # Pequenos ajustes visuais sobre o tema Material
│   ├── backend/             # Documentação do backend do QA Diário (Apps Script)
│   ├── auth-api/             # Documentação da API central de Autenticação (Apps Script)
│   └── frontend/             # Documentação do frontend (React)
```

## Como adicionar uma nova página

1. Crie o arquivo `.md` dentro de `docs/backend/`, `docs/auth-api/` ou `docs/frontend/` (ou uma
   nova pasta, se for um novo tópico).
2. Adicione uma entrada correspondente em `nav:` dentro de `mkdocs.yml`, apontando para o caminho
   do arquivo.
3. Rode `mkdocs serve` para conferir o resultado.

## Recursos do tema habilitados

- 🔍 Busca com destaque de termos
- 🌗 Alternância entre tema claro/escuro
- 📋 Botão de copiar em blocos de código
- 🗂️ Abas de conteúdo (usadas, por exemplo, nas respostas de erro da API)
- 💡 Admonitions (`!!! tip`, `!!! warning`, `!!! danger`, etc.) para destacar avisos importantes
