# Estrutura Atual da Planilha

Cada linha representa um QA Diário, realizado em um dos dois equipamentos (`TrueBeam` ou
`Artiste`). A ordem abaixo corresponde exatamente à ordem física das colunas (A até Z) e ao array
`COLUMNS` em `Config.gs`.

| Col. | Nome da Coluna | Tipo | Gerado por |
|---|---|---|---|
| A | `ID` | Número (sequencial) | Backend (automático) |
| B | `Timestamp` | Data/Hora | Backend (automático) |
| C | `Data` | Data | Backend (automático — copiado do Timestamp) |
| D | `Equipamento` | `TrueBeam` \| `Artiste` | Usuário |
| E | `Responsável` | Texto | Backend (automático — usuário autenticado) |
| F | `Pessão do Gás SF6` | Número | Usuário |
| G | `Temperatura Chiller` | Número | Usuário |
| H | `Pessão do Chiller` | Número (só `Artiste`, senão vazio) | Usuário (condicional) |
| I | `Temperatura Sala` | Número | Usuário |
| J | `Umidade Sala` | Número | Usuário |
| K | `Mesa` | OK / NOK | Usuário |
| L | `Gantry` | OK / NOK | Usuário |
| M | `Colimadores` | OK / NOK | Usuário |
| N | `MLC` | OK / NOK | Usuário |
| O | `Luzes de Alerta` | OK / NOK | Usuário |
| P | `Beam Off_Console` | OK / NOK | Usuário |
| Q | `Beam Off_Porta` | OK / NOK | Usuário |
| R | `Sistema Audio_Visual` | OK / NOK | Usuário |
| S | `Sistema Anti_Colisão` | OK / NOK | Usuário |
| T | `Telêmetro` | OK / NOK | Usuário |
| U | `Lasers` | OK / NOK | Usuário |
| V | `IGRT_Iso Lat (cm)` | Número (pode ser negativo) | Usuário — API devolve como `IGRT_Iso Lat Dif (mm)` |
| W | `IGRT_Iso Vert (cm)` | Número (pode ser negativo) | Usuário — API devolve como `IGRT_Iso Vert Dif (mm)` |
| X | `IGRT_Iso Long (cm)` | Número (pode ser negativo) | Usuário — API devolve como `IGRT_Iso Long Dif (mm)` |
| Y | `Status Geral` | OK / NOK | Backend (automático — ver [cálculo](qaservice.md)) |
| Z | `Observações` | Texto (opcional) | Usuário |

## Grupos de teste (contexto da planilha modelo original)

A planilha modelo usada para desenhar esta estrutura organizava as colunas em 4 grupos — útil
como referência de domínio, mesmo não existindo fisicamente como agrupamento na aba real:

| Grupo | Colunas |
|---|---|
| Condições Ambientais | F–J |
| Testes de Funcionalidades Mecânicas | K–N |
| Testes de Funcionalidades de Segurança | O–S |
| Testes de Funcionalidades de Localização do Isocentro | T–X (inclui Telêmetro e Lasers, além do IGRT) |

!!! tip "Mantenha esta tabela atualizada"
    Sempre que uma coluna for adicionada ou renomeada seguindo o guia
    [Adicionar uma nova coluna](adicionar-coluna.md), atualize esta página também.
