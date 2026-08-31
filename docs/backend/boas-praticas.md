# Boas Práticas de Manutenção e Lições Aprendidas

- **Nomes de coluna devem ser idênticos em `Config.gs` e na planilha física** — inclusive a
  grafia "errada" de propósito (`"Pessão"`, sem o "r"). Sempre confira a planilha real antes de
  editar `Config.gs`.

- **Nunca edite manualmente uma célula de coluna numérica com um valor que pareça data** — o
  Google Sheets pode reinterpretar o formato da célula. Prefira sempre editar através do
  formulário/API, que já aplica `enforceColumnNumberFormats()` automaticamente.

- **`AUTH_SECRET` precisa ser idêntico** nas Script Properties do backend do QA Diário **e** da
  API central de Autenticação — sem isso, todo token é rejeitado (401) mesmo sendo válido.

- **Toda nova versão do backend exige nova implantação** — editar o código no editor do Apps
  Script não atualiza a URL já publicada até que uma nova versão seja implantada.

- **Campos calculados nunca devem confiar no cliente** — o padrão estabelecido para `Data`,
  `Responsável` e `Status Geral` (sempre sobrescritos pelo backend, nunca aceitos do corpo da
  requisição) deve ser seguido para qualquer novo campo com a mesma característica.

- **Prefira sempre adicionar colunas ao final das listas em `Config.gs`**, na mesma posição em
  que a coluna foi inserida na planilha, para reduzir o risco de desalinhamento entre índice de
  array e índice de coluna física.

!!! quote "Este é um documento vivo"
    Sempre que uma nova lição for aprendida em produção, adicione-a aqui.
