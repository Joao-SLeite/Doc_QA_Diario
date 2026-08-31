# Checklist de Validação Pós-Alteração

Depois de editar os arquivos, rode esta sequência antes de considerar a alteração concluída:

```bash
# 1. Verifica erros de tipo (o mesmo modo usado no yarn build)
npx tsc -b

# 2. Verifica problemas de lint (variáveis não usadas, uso de 'any', etc.)
npx eslint src --ext ts,tsx

# 3. Garante que o build de produção completo funciona
yarn build

# 4. Roda localmente e testa manualmente o formulário (criar e editar)
yarn dev
```

- ✅ **`tsc -b` sem erros** confirma que todos os arquivos que referenciam o campo estão
  consistentes entre si.
- ✅ **`eslint` sem erros** confirma que não sobrou nenhum import não utilizado nem tipo `any`
  implícito.
- ✅ **`yarn build`** é o teste mais completo — se passar, o projeto está pronto para deploy
  (Netlify, etc.).
- ✅ **Teste manual** é insubstituível: cadastre um registro novo e edite um existente, conferindo
  que o novo campo é salvo e recuperado corretamente pela API.

!!! tip "Ordem recomendada"
    Rode `tsc -b` primeiro — ele é o mais rápido e aponta exatamente qual arquivo esqueceu de ser
    atualizado, arquivo por arquivo, antes de você gastar tempo com o build completo.

!!! warning "Backend também precisa de nova implantação"
    Se a alteração envolveu `Config.gs`/`QaService.gs`/`Validation.gs` do backend do QA Diário,
    ou qualquer arquivo da [API de Autenticação](../auth-api/index.md), lembre de publicar uma
    **nova versão** de cada projeto Apps Script alterado (Implantar → Gerenciar implantações →
    Editar → Nova versão) — o frontend validado aqui não adianta nada se o backend ainda estiver
    rodando a versão antiga.
