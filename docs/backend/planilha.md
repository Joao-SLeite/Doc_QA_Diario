# Estrutura Atual da Planilha

Cada linha representa um QA Diário. A ordem abaixo corresponde exatamente à ordem física das
colunas (A até S) e ao array `COLUMNS` em `Config.gs`.

| Col. | Nome da Coluna | Tipo | Gerado por |
|---|---|---|---|
| A | `ID` | Número (sequencial) | Backend (automático) |
| B | `Timestamp` | Data/Hora | Backend (automático) |
| C | `Data` | Data | Usuário |
| D | `Equipamento` | Texto | Usuário |
| E | `Responsável` | Texto | Usuário |
| F | `Áudio/Visual` | OK / NOK | Usuário |
| G | `Temperatura (°C)` | Número | Usuário |
| H | `Umidade (%)` | Número | Usuário |
| I | `Pressão Gás (psi)` | Número | Usuário |
| J | `Porta` | OK / NOK | Usuário |
| K | `Beam Off` | OK / NOK | Usuário |
| L | `Emergência` | OK / NOK | Usuário |
| M | `Interfone` | OK / NOK | Usuário |
| N | `Câmeras` | OK / NOK | Usuário |
| O | `Iso Lat (mm)` | Número | Usuário |
| P | `Iso Vert (mm)` | Número | Usuário |
| Q | `Iso Long (mm)` | Número | Usuário |
| R | `Status Geral` | OK / NOK / PENDENTE | Usuário |
| S | `Observações` | Texto (opcional) | Usuário |

!!! tip "Mantenha esta tabela atualizada"
    Sempre que uma coluna for adicionada ou renomeada seguindo o guia
    [Adicionar uma nova coluna](adicionar-coluna.md), atualize esta página também — ela é a
    referência rápida que qualquer pessoa da equipe vai consultar primeiro.
