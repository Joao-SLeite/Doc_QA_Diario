# Referência dos Endpoints

## GET — Listar registros

| | |
|---|---|
| **Método** | `GET` |
| **URL** | `{URL_BASE}?token={TOKEN}` |
| **Corpo** | Nenhum |

**Exemplo de resposta (200 OK, `success: true`):**

```json
{
  "success": true,
  "message": "Registros de QA Diário recuperados com sucesso.",
  "generatedAt": "2026-07-18T10:32:00.000Z",
  "count": 1,
  "data": [
    {
      "ID": 8,
      "Timestamp": "2026-07-17T11:00:00.000Z",
      "Data": "2026-07-17T03:00:00.000Z",
      "Equipamento": "Halcyon",
      "Responsável": "João",
      "Áudio/Visual": "OK",
      "Temperatura (°C)": 22.8,
      "Umidade (%)": 48,
      "Pressão Gás (psi)": 92,
      "Porta": "OK", "Beam Off": "OK", "Emergência": "OK",
      "Interfone": "OK", "Câmeras": "OK",
      "Iso Lat (mm)": 0.7, "Iso Vert (mm)": 0.7, "Iso Long (mm)": 0.5,
      "Status Geral": "OK", "Observações": ""
    }
  ]
}
```

## POST — Criar novo registro

Enviar o corpo **sem** o campo `ID`. O backend gera o ID e o Timestamp automaticamente.

```json title="Corpo da requisição (Content-Type: text/plain, contendo JSON)"
{
  "Data": "2026-07-18",
  "Equipamento": "Halcyon",
  "Responsável": "Maria",
  "Áudio/Visual": "OK",
  "Temperatura (°C)": 23.1,
  "Umidade (%)": 47,
  "Pressão Gás (psi)": 91,
  "Porta": "OK", "Beam Off": "OK", "Emergência": "OK",
  "Interfone": "OK", "Câmeras": "OK",
  "Iso Lat (mm)": 0.3, "Iso Vert (mm)": -0.2, "Iso Long (mm)": 0.4,
  "Status Geral": "OK",
  "Observações": ""
}
```

## POST — Editar registro existente

Enviar o corpo **com** o campo `ID` do registro a atualizar. O Timestamp original de criação é
preservado; todos os demais campos são sobrescritos.

```json
{
  "ID": 8,
  "Data": "2026-07-17",
  "Equipamento": "Halcyon"
}
```

## Respostas de erro

=== "Token inválido"

    ```json
    {
      "success": false,
      "message": "Token de autenticação inválido ou ausente.",
      "statusCode": 401,
      "count": 0,
      "data": null
    }
    ```

=== "Dados inválidos"

    ```json
    {
      "success": false,
      "message": "Dados inválidos: O campo \"Equipamento\" é obrigatório. | O campo \"Temperatura (°C)\" deve ser numérico.",
      "statusCode": 422,
      "count": 0,
      "data": null
    }
    ```
