# Boas Práticas de Manutenção e Lições Aprendidas

- **Nomes de coluna devem ser idênticos em `Config.gs` e na planilha física** — uma divergência de
  texto (por exemplo, "Pressão do Gás" vs. "Pressão Gás") não quebra a leitura (que usa os
  cabeçalhos reais), mas pode causar confusão e inconsistência entre documentação e comportamento
  real. Sempre confira a planilha antes de editar `Config.gs`.

- **Nunca edite manualmente uma célula de coluna numérica com um valor que pareça data** (ex:
  "22.08") — o Google Sheets pode reinterpretar o formato da célula. Prefira sempre editar através
  do formulário/API, que já aplica `enforceColumnNumberFormats()` automaticamente.

- **Toda nova versão do backend exige nova implantação** — editar o código no editor do Apps
  Script não atualiza a URL já publicada até que uma nova versão seja implantada.

- **Prefira sempre adicionar colunas ao final das listas em `Config.gs`**, na mesma posição em que
  a coluna foi inserida na planilha, para reduzir o risco de desalinhamento entre índice de array
  e índice de coluna física.

- **Trate o token como uma senha** — evite compartilhá-lo em capturas de tela, repositórios
  públicos ou mensagens não seguras.

!!! quote "Este é um documento vivo"
    Sempre que uma nova lição for aprendida em produção, adicione-a aqui — o objetivo é que quem
    mantiver o sistema no futuro não repita os mesmos problemas.
