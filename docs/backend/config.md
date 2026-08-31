# Config.gs — Configuração Central

Este é o arquivo mais importante para manutenção: ele centraliza tudo o que pode mudar com
frequência, para que os demais arquivos nunca precisem ser tocados por causa de um ajuste de
configuração.

## `SHEET_NAME`

Nome da aba dentro da planilha onde os registros são armazenados. Se a aba não existir, o sistema
a cria automaticamente na primeira execução, já com o cabeçalho correto (só a linha de nomes de
coluna — nada mais).

```javascript
const SHEET_NAME = "QA_Diario";
```

## `COLUMNS`

Array com o nome exato de cada coluna, **na mesma ordem em que aparecem na planilha** (coluna A
até Z). Este array é a **fonte da verdade** da estrutura de dados.

```javascript
const COLUMNS = [
  "ID", "Timestamp", "Data", "Equipamento", "Responsável",
  "Pessão do Gás SF6", "Temperatura Chiller", "Pessão do Chiller",
  "Temperatura Sala", "Umidade Sala",
  "Mesa", "Gantry", "Colimadores", "MLC",
  "Luzes de Alerta", "Beam Off_Console", "Beam Off_Porta",
  "Sistema Audio_Visual", "Sistema Anti_Colisão", "Telêmetro", "Lasers",
  "IGRT_Iso Lat (cm)", "IGRT_Iso Vert (cm)", "IGRT_Iso Long (cm)",
  "Status Geral", "Observações"
];
```

!!! warning "Grafia proposital"
    `"Pessão do Gás SF6"` e `"Pessão do Chiller"` estão escritos exatamente como na planilha
    real — **sem o "r" de "Pressão"**. Não é erro de digitação: é a grafia real do cabeçalho, e
    precisa bater caractere por caractere com o que está na planilha e com o `models/Qa.ts` do
    frontend.

## `CHECKLIST_COLUMNS`

Colunas que aceitam apenas `"OK"` ou `"NOK"` — testes de funcionalidades mecânicas, de segurança,
e os equipamentos de localização do isocentro (Telêmetro, Lasers):

```javascript
const CHECKLIST_COLUMNS = [
  "Mesa", "Gantry", "Colimadores", "MLC",
  "Luzes de Alerta", "Beam Off_Console", "Beam Off_Porta",
  "Sistema Audio_Visual", "Sistema Anti_Colisão", "Telêmetro", "Lasers"
];
```

## `NUMERIC_COLUMNS`

Colunas numéricas obrigatórias para **todo** equipamento. Note que não inclui `"Pessão do
Chiller"` (condicional — ver abaixo) nem diretamente as coordenadas do isocentro em si (que têm
regra própria de tolerância, mas ainda são validadas como número aqui):

```javascript
const NUMERIC_COLUMNS = [
  "Pessão do Gás SF6", "Temperatura Chiller",
  "Temperatura Sala", "Umidade Sala",
  "IGRT_Iso Lat (cm)", "IGRT_Iso Vert (cm)", "IGRT_Iso Long (cm)"
];
```

## `EQUIPMENT_ONLY_NUMERIC_COLUMNS`

Colunas numéricas que só se aplicam a um equipamento específico — obrigatórias apenas quando
`Equipamento` do registro bate com o valor. Para qualquer outro equipamento, a coluna é ignorada
na validação e gravada em branco.

```javascript
const EQUIPMENT_ONLY_NUMERIC_COLUMNS = {
  "Pessão do Chiller": "Artiste"
};
```

!!! tip "Extensível"
    Hoje só existe uma coluna condicional (`Pessão do Chiller`, só para a Artiste). Adicionar
    outra coluna condicional a um equipamento específico no futuro é só uma nova entrada neste
    objeto — nenhuma outra alteração de código é necessária.

## `EQUIPAMENTOS`

Lista fechada de equipamentos válidos. Qualquer `Equipamento` fora desta lista é rejeitado.

```javascript
const EQUIPAMENTOS = ["TrueBeam", "Artiste"];
```

## `STATUS_VALUES`

```javascript
const STATUS_VALUES = ["OK", "NOK"];
```

!!! danger "Não existe mais PENDENTE"
    Versões anteriores deste sistema (com uma planilha fictícia de teste) tinham um terceiro
    estado, `"PENDENTE"`. A planilha real define o tipo desta coluna como **"OK ou NOK" apenas**
    — e o valor é sempre calculado automaticamente (ver [QaService.gs](qaservice.md)), nunca
    aceito como entrada do usuário.

## `ISOCENTER_EXPECTED_MM` e `ISOCENTER_TOLERANCE_BY_EQUIPMENT`

O usuário digita, em cm, o valor **medido** do isocentro (pode ser negativo). O backend converte
para módulo em mm e compara contra uma referência fixa de 1 cm — com uma tolerância que depende
do equipamento:

```javascript
const ISOCENTER_EXPECTED_MM = 10; // 1 cm

const ISOCENTER_TOLERANCE_BY_EQUIPMENT = {
  "TrueBeam": 1,
  "Artiste": 2
};
```

Esse é o **único** lugar do sistema onde uma tolerância numérica é aplicada — os demais campos
numéricos (pressão, temperatura, umidade) são apenas registrados, sem faixa de aceitação.

## `ISOCENTER_FIELDS`

Mapa entre o nome do campo de entrada (em cm) e o nome do campo de diferença calculada (em mm)
que a API devolve no lugar do valor bruto:

```javascript
const ISOCENTER_FIELDS = [
  { input: "IGRT_Iso Lat (cm)",  diff: "IGRT_Iso Lat Dif (mm)" },
  { input: "IGRT_Iso Vert (cm)", diff: "IGRT_Iso Vert Dif (mm)" },
  { input: "IGRT_Iso Long (cm)", diff: "IGRT_Iso Long Dif (mm)" }
];
```

Veja o cálculo completo em [QaService.gs → calculateIsoDiffMm](qaservice.md#calculateisodiffmm).

!!! tip "Consequência prática"
    Porque `Validation.gs` e `QaService.gs` leem essas listas dinamicamente (em vez de ter os
    nomes de coluna escritos diretamente em seu código), adicionar uma coluna numérica ou de
    checklist normalmente exige editar **apenas este arquivo**. Veja o passo a passo completo em
    [Adicionar uma nova coluna](adicionar-coluna.md).
