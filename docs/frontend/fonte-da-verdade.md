# A Fonte da Verdade: models/Qa.ts

`src/models/Qa.ts` é a fonte da verdade dos nomes/tipos de campo no frontend — o equivalente ao
`Config.gs` do backend.

## Duas interfaces, não uma — a assimetria do isocentro

Diferente de um modelo simples onde "o que a API devolve" e "o que o formulário envia" são o
mesmo formato, aqui existem **duas interfaces distintas**, porque as coordenadas do isocentro têm
formatos diferentes em cada direção:

```typescript
/** O que a API DEVOLVE (GET, ou resposta de criação/edição). */
export interface QaRecord {
  ID: number;
  Timestamp: string;
  Data: string;
  Equipamento: Equipamento;
  "Responsável": string;
  "Pessão do Gás SF6": number;
  "Temperatura Chiller": number;
  "Pessão do Chiller": number | "";
  "Temperatura Sala": number;
  "Umidade Sala": number;
  Mesa: ChecklistValue;
  // ...demais checklists...
  "IGRT_Iso Lat Dif (mm)": number;   // <- diferença calculada, em mm
  "IGRT_Iso Vert Dif (mm)": number;
  "IGRT_Iso Long Dif (mm)": number;
  "Status Geral": StatusGeral;
  "Observações": string;
}

/** O que o FORMULÁRIO ENVIA (criação ou edição). */
export interface QaInputFields {
  Equipamento: Equipamento;
  "Pessão do Gás SF6": number;
  "Temperatura Chiller": number;
  "Pessão do Chiller"?: number | "";
  "Temperatura Sala": number;
  "Umidade Sala": number;
  Mesa: ChecklistValue;
  // ...demais checklists...
  "IGRT_Iso Lat (cm)": number;   // <- valor medido, em cm (pode ser negativo)
  "IGRT_Iso Vert (cm)": number;
  "IGRT_Iso Long (cm)": number;
  "Observações": string;
}
```

Repare o que **não** existe em `QaInputFields`: `ID`, `Timestamp`, `Data`, `Responsável` e
`Status Geral`. Nenhum desses cinco é digitado pelo usuário — são todos preenchidos
automaticamente pelo backend (`ID`/`Timestamp` sempre existiram assim; `Data`, `Responsável` e
`Status Geral` passaram a funcionar assim nesta versão). Veja
[Campos automáticos](campos-automaticos.md).

!!! danger "Regra de ouro"
    Todo nome de campo (entre aspas, quando tiver espaço/acento/parênteses) precisa ser
    **idêntico, caractere por caractere**, ao que a API realmente usa. Uma diferença de um
    caractere faz o campo chegar como `undefined` em runtime, **mesmo que o TypeScript compile
    sem erro nenhum** — porque o TypeScript só valida contra o próprio arquivo de tipos, não
    contra a API real.

## Tipos auxiliares

```typescript
export type ChecklistValue = "OK" | "NOK";
export type StatusGeral = "OK" | "NOK"; // sem "PENDENTE"

export const EQUIPAMENTOS = ["TrueBeam", "Artiste"] as const;
export type Equipamento = (typeof EQUIPAMENTOS)[number];

export const CHILLER_EQUIPMENT: Equipamento = "Artiste";

export type QaCreatePayload = QaInputFields;
export type QaUpdatePayload = QaInputFields & { ID: number };
```

`CHILLER_EQUIPMENT` centraliza qual equipamento exige `"Pessão do Chiller"` — usado tanto no
formulário (mostrar/esconder o campo) quanto no schema de validação (obrigatório condicional).
