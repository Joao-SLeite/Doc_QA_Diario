# Campos Automáticos (Data, Responsável, Status Geral)

Três campos de `QaRecord` **não existem** em `QaInputFields`, no schema de validação, nem como
`<input>` registrado no formulário — porque nunca são preenchidos pelo cliente. O backend sempre
os sobrescreve, mesmo que algo venha no corpo da requisição.

| Campo | Preenchido com | Editável pelo usuário? | Muda ao editar um registro? |
|---|---|---|---|
| `Data` | Data do `Timestamp` gerado na criação | Não | Não — preservada |
| `Responsável` | Nome do usuário autenticado no token | Não | **Sim** — reflete quem editou por último |
| `Status Geral` | Calculado (checklist + tolerância do isocentro) | Não | Sim — recalculado a cada salvamento |

## No formulário — exibição somente leitura

`QaForm.tsx` mostra `Data` e `Responsável` como texto informativo, não como `<input>`:

```tsx
<div className={styles.field}>
  <span className={styles.textareaLabel}>Data</span>
  <p className={styles.readonlyDisplay}>
    {isEditMode
      ? formatDateOnlyDash(getRecordById(Number(id))?.Data)
      : formatDateOnlyDash(new Date().toISOString())}
    <span className={styles.readonlyHint}>
      {isEditMode ? "(data original do QA — não editável)" : "(preenchida automaticamente com a data de hoje)"}
    </span>
  </p>
</div>

<div className={styles.field}>
  <span className={styles.textareaLabel}>Responsável</span>
  <p className={styles.readonlyDisplay}>
    {currentUser?.fullName ?? "-"}
    <span className={styles.readonlyHint}>(preenchido automaticamente com o usuário logado)</span>
  </p>
</div>
```

`currentUser` vem de `useAuthStore((state) => state.user)` — o mesmo usuário que a store já
guarda desde o login, sem nenhuma chamada extra à API. Repare que, na criação, a data mostrada é
só um **palpite visual** (`new Date()` do navegador) — o valor que efetivamente é gravado vem do
relógio do servidor, no backend; os dois normalmente coincidem, mas quem manda é sempre o
backend.

`Status Geral` não tem nenhuma exibição no formulário em si — só aparece depois de salvar, na
tabela (`QaTable`) e nos cards do `Dashboard`.

## Por que Data preserva e Responsável não

Duas decisões parecidas, mas conceitualmente diferentes, confirmadas explicitamente durante o
desenvolvimento deste projeto:

- **Data** representa um fato físico — o dia em que o QA foi realmente executado. Editar um
  registro depois (corrigir um número, por exemplo) não muda quando o teste aconteceu.
- **Responsável**, para este projeto, foi definido como "quem confirma os dados por último" —
  reflete sempre a edição mais recente, não necessariamente quem mediu os valores originalmente.

!!! warning "Isso não é universal"
    Se seu domínio precisar de um histórico completo (quem criou **e** quem editou por último),
    a solução seria uma coluna adicional (`Criado Por`), não reaproveitar `Responsável` — mas
    isso está fora do escopo desta versão.

## No backend

Veja a implementação completa em [Backend → QaService.gs](../backend/qaservice.md) — as mesmas
três regras (Regras 1, 3 e 4 daquela página).
