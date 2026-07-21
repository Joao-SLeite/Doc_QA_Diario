# A Fonte da Verdade: models/Qa.ts

Assim como `Config.gs` é a fonte da verdade no backend, `src/models/Qa.ts` é a fonte da verdade no
frontend. É nele que a interface `QaRecord` declara, campo a campo, o nome exato (como string
literal, entre aspas) e o tipo de cada coluna:

```typescript
export interface QaRecord {
  ID: number;
  Timestamp: string;
  Data: string;
  Equipamento: string;
  "Responsável": string;
  "Áudio/Visual": ChecklistValue;
  "Temperatura (°C)": number;
  "Umidade (%)": number;
  "Pressão Gás (psi)": number;
  Porta: ChecklistValue;
  "Beam Off": ChecklistValue;
  // ...
  "Status Geral": StatusGeral;
  "Observações": string;
}
```

!!! danger "Regra de ouro"
    O texto entre aspas aqui precisa ser **idêntico, caractere por caractere** (incluindo acentos,
    maiúsculas/minúsculas e unidades entre parênteses) ao nome retornado pela API — que, por sua
    vez, reflete o cabeçalho real da planilha.

    Uma diferença de um único caractere (por exemplo, "Pressão do Gás" no frontend vs. "Pressão
    Gás" na API) faz o campo chegar como `undefined` em tempo de execução, **mesmo que o
    TypeScript compile sem erro nenhum** — porque o TypeScript valida apenas contra o seu próprio
    arquivo de tipos, não contra a API real.

## Tipos auxiliares no mesmo arquivo

```typescript
export type ChecklistValue = "OK" | "NOK";
export type StatusGeral = "OK" | "NOK" | "PENDENTE";

export type QaCreatePayload = Omit<QaRecord, "ID" | "Timestamp">;
export type QaUpdatePayload = Omit<QaRecord, "Timestamp"> & { ID: number };

export const EQUIPAMENTOS = ["Halcyon", "TrueBeam", "VersaHD", "Clinac"] as const;
```

- `QaCreatePayload` e `QaUpdatePayload` são derivados automaticamente de `QaRecord` usando
  utilitários do TypeScript (`Omit`) — então, ao adicionar um campo em `QaRecord`, esses dois tipos
  já o incluem automaticamente, sem precisar de nenhuma edição adicional.
- `EQUIPAMENTOS` é a lista fixa usada no `<select>` de equipamento do formulário — edite aqui se a
  lista de equipamentos mudar.
