# Config.gs — Configuração Central

Este é o arquivo mais importante para manutenção: ele centraliza tudo o que pode mudar com
frequência, para que os demais arquivos nunca precisem ser tocados por causa de um ajuste de
configuração.

## `API_TOKEN`

Token exigido em toda requisição, enviado pelo frontend como `?token=...` na query string.

```javascript
const API_TOKEN = 'SEU_TOKEN_AQUI';
```

!!! warning "Segurança"
Trate o token como uma senha. Evite compartilhá-lo em capturas de tela, repositórios públicos
ou mensagens não seguras. Prefira um valor longo e aleatório em produção.

## `SHEET_NAME`

Nome da aba dentro da planilha onde os registros são armazenados. Se a aba não existir, o sistema
a cria automaticamente na primeira execução, já com o cabeçalho correto.

```javascript
const SHEET_NAME = 'QA_Diario';
```

## `COLUMNS`

Array com o nome exato de cada coluna, **na mesma ordem em que aparecem na planilha** (coluna A,
B, C...). Este array é a **fonte da verdade** da estrutura de dados: é usado tanto para gravar
registros na ordem certa quanto para determinar quais colunas existem.

```javascript
const COLUMNS = [
    'ID',
    'Timestamp',
    'Data',
    'Equipamento',
    'Responsável',
    'Áudio/Visual',
    'Temperatura (°C)',
    'Umidade (%)',
    'Pressão Gás (psi)',
    'Porta',
    'Beam Off',
    'Emergência',
    'Interfone',
    'Câmeras',
    'Iso Lat (mm)',
    'Iso Vert (mm)',
    'Iso Long (mm)',
    'Status Geral',
    'Observações',
];
```

## `CHECKLIST_COLUMNS`, `NUMERIC_COLUMNS` e `STATUS_VALUES`

Três listas auxiliares usadas por `Validation.gs` e `QaService.gs` para saber, automaticamente,
como tratar cada coluna: como checklist (OK/NOK), como número, ou validar contra uma lista fixa de
status.

```javascript
const CHECKLIST_COLUMNS = [
    'Áudio/Visual',
    'Porta',
    'Beam Off',
    'Emergência',
    'Interfone',
    'Câmeras',
];

const NUMERIC_COLUMNS = [
    'Temperatura (°C)',
    'Umidade (%)',
    'Pressão Gás (psi)',
    'Iso Lat (mm)',
    'Iso Vert (mm)',
    'Iso Long (mm)',
];

const STATUS_VALUES = ['OK', 'NOK', 'PENDENTE'];
```

!!! tip "Consequência prática"
Porque `Validation.gs` e `QaService.gs` leem essas listas dinamicamente (em vez de ter os
nomes de coluna escritos diretamente em seu código), adicionar uma coluna numérica ou de
checklist normalmente exige editar **apenas este arquivo**. Veja o passo a passo completo em
[Adicionar uma nova coluna](adicionar-coluna.md).
