# Referência dos Endpoints

## GET — Listar registros

| | |
|---|---|
| **Método** | `GET` |
| **URL** | `{URL_BASE}?token={TOKEN_ASSINADO}` |
| **Corpo** | Nenhum |

O `TOKEN_ASSINADO` vem do login na [API central de Autenticação](../auth-api/index.md) — não é
mais um valor fixo.

**Exemplo de resposta (200 OK, `success: true`):**

```json
{
  "success": true,
  "message": "Registros de QA Diário recuperados com sucesso.",
  "generatedAt": "2026-08-30T10:32:00.000Z",
  "count": 1,
  "data": [
    {
      "ID": 19,
      "Timestamp": "2026-08-30T13:17:49.000Z",
      "Data": "2026-08-30T13:17:49.000Z",
      "Equipamento": "Artiste",
      "Responsável": "João Paulo",
      "Pessão do Gás SF6": 92,
      "Temperatura Chiller": 22.5,
      "Pessão do Chiller": 42.5,
      "Temperatura Sala": 22.5,
      "Umidade Sala": 42.5,
      "Mesa": "OK", "Gantry": "OK", "Colimadores": "OK", "MLC": "OK",
      "Luzes de Alerta": "OK", "Beam Off_Console": "OK", "Beam Off_Porta": "OK",
      "Sistema Audio_Visual": "OK", "Sistema Anti_Colisão": "OK",
      "Telêmetro": "OK", "Lasers": "OK",
      "IGRT_Iso Lat Dif (mm)": -0.5,
      "IGRT_Iso Vert Dif (mm)": 0.3,
      "IGRT_Iso Long Dif (mm)": -0.2,
      "Status Geral": "OK",
      "Observações": "teste"
    }
  ]
}
```

!!! info "Isocentro em mm, não em cm"
    Repare que a resposta traz `"IGRT_Iso Lat Dif (mm)"`, não `"IGRT_Iso Lat (cm)"` — é a
    diferença já calculada pelo backend, não o valor bruto digitado. Veja
    [QaService.gs](qaservice.md#calculateisodiffmm).

!!! info "Pessão do Chiller em branco para TrueBeam"
    Para registros de `TrueBeam`, `"Pessão do Chiller"` vem como `""` (string vazia), não `0` —
    esse campo só se aplica à `Artiste`.

## POST — Criar novo registro

Enviar o corpo **sem** o campo `ID`. O backend gera o `ID`; `Timestamp`, `Data`, `Responsável` e
`Status Geral` são todos preenchidos automaticamente — **não envie nenhum deles**.

```json title="Corpo da requisição (Content-Type: text/plain, contendo JSON)"
{
  "Equipamento": "TrueBeam",
  "Pessão do Gás SF6": 91,
  "Temperatura Chiller": 22.1,
  "Temperatura Sala": 22.3,
  "Umidade Sala": 47,
  "Mesa": "OK", "Gantry": "OK", "Colimadores": "OK", "MLC": "OK",
  "Luzes de Alerta": "OK", "Beam Off_Console": "OK", "Beam Off_Porta": "OK",
  "Sistema Audio_Visual": "OK", "Sistema Anti_Colisão": "OK",
  "Telêmetro": "OK", "Lasers": "OK",
  "IGRT_Iso Lat (cm)": 0.95,
  "IGRT_Iso Vert (cm)": -0.98,
  "IGRT_Iso Long (cm)": 1.02,
  "Observações": ""
}
```

Note que aqui as três coordenadas do isocentro vão **em cm** (o valor medido) — diferente do que
o GET devolve. Veja o porquê em
[QaService.gs → Regra 2](qaservice.md#calculateisodiffmm).

Como `Equipamento` é `TrueBeam`, `"Pessão do Chiller"` nem precisa ser enviado (é ignorado se
vier, já que não se aplica a esse equipamento).

## POST — Editar registro existente

Enviar o corpo **com** o campo `ID`. `Timestamp` e `Data` originais são preservados;
`Responsável` é atualizado para quem está editando agora; `Status Geral` é recalculado.

```json
{
  "ID": 19,
  "Equipamento": "Artiste",
  "Pessão do Chiller": 41.8,
  "...": "(demais campos, iguais ao exemplo de criação)"
}
```

## Respostas de erro

=== "Token inválido/expirado"

    ```json
    {
      "success": false,
      "message": "Token de autenticação inválido, ausente ou expirado.",
      "statusCode": 401,
      "count": 0,
      "data": null
    }
    ```

=== "Dados inválidos"

    ```json
    {
      "success": false,
      "message": "Dados inválidos: O campo \"Equipamento\" é obrigatório. | O campo \"Pessão do Chiller\" é obrigatório para o equipamento Artiste.",
      "statusCode": 422,
      "count": 0,
      "data": null
    }
    ```
