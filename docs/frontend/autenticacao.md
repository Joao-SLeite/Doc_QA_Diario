# Autenticação no Frontend

Diferente de uma versão anterior (token fixo digitado manualmente), a autenticação agora é um
fluxo completo de usuário/senha contra a [API central de Autenticação](../auth-api/index.md).

## Store — `auth.store.ts`

```typescript
interface AuthStoreState {
  token: string | null;
  user: AuthenticatedUser | null;
  isAuthenticated: boolean;
  setSession: (token: string, user: AuthenticatedUser) => void;
  clearSession: () => void;
}

export const useAuthStore = create<AuthStoreState>()(
  persist(
    (set) => ({
      token: null,
      user: null,
      isAuthenticated: false,
      setSession: (token, user) => set({ token, user, isAuthenticated: true }),
      clearSession: () => set({ token: null, user: null, isAuthenticated: false }),
    }),
    { name: AUTH_STORAGE_KEY, storage: createJSONStorage(() => sessionStorage) },
  ),
);
```

Guarda o **usuário autenticado completo** (`fullName`, `accountType`, etc.), não só o token — é o
que permite ao `Sidebar` mostrar o link "Usuários" só para Admins, e ao `QaForm` exibir
"Responsável: {nome do usuário logado}" sem nenhuma chamada extra à API. Persistido
exclusivamente em `sessionStorage` (nunca `localStorage`) — a sessão some ao fechar a aba.

## Hook — `useAuth.ts`

```typescript
export function useAuth() {
  const { token, user, isAuthenticated, setSession, clearSession } = useAuthStore();
  // ...
  const login = useCallback(async (credentials: LoginCredentials) => {
    const auth = await loginRequest(credentials);          // POST à API de Auth
    const { token: newToken, ...authenticatedUser } = auth;
    setSession(newToken, authenticatedUser);
    navigate(ROUTES.DASHBOARD);
  }, [navigate, setSession]);
  // ...
}
```

`loginRequest` chama `services/auth.service.ts → login()`, que faz `authApi.post('', { action:
'login', username, password })`.

## Logout automático em token expirado/inválido

O interceptor de resposta em `services/api.ts` (só na instância `api`, do QA Diário) detecta
`statusCode: 401` e desloga automaticamente:

```typescript
if (body && body.success === false) {
  if (body.statusCode === 401) {
    useAuthStore.getState().clearSession();
    if (window.location.pathname !== ROUTES.LOGIN) {
      window.location.href = ROUTES.LOGIN;
    }
  }
  return Promise.reject(apiError);
}
```

!!! info "Por que checar success === false, não catch de erro HTTP"
    O backend em Apps Script sempre responde HTTP 200 — o status real vem no corpo JSON
    (`success`, `statusCode`). Por isso esse tratamento acontece no branch de **sucesso** do
    Axios, não no branch de erro (que só dispara para falha de rede/timeout).

## Rotas protegidas — `ProtectedRoute` e `AdminRoute`

```typescript title="ProtectedRoute.tsx"
export function ProtectedRoute({ children }: { children: ReactNode }) {
  const isAuthenticated = useAuthStore((state) => state.isAuthenticated);
  if (!isAuthenticated) return <Navigate to={ROUTES.LOGIN} replace />;
  return <>{children}</>;
}
```

```typescript title="AdminRoute.tsx"
export function AdminRoute({ children }: { children: ReactNode }) {
  const user = useAuthStore((state) => state.user);
  if (!user || user.accountType !== 'Admin') return <Navigate to={ROUTES.DASHBOARD} replace />;
  return <>{children}</>;
}
```

A rota `/admin/users` usa os dois, aninhados — primeiro checa se está autenticado, depois se é
Admin:

```typescript title="routes/AppRoutes.tsx"
<Route
  path={ROUTES.ADMIN_USERS}
  element={
    <ProtectedRoute>
      <AdminRoute>
        <Layout><AdminUsers /></Layout>
      </AdminRoute>
    </ProtectedRoute>
  }
/>
```

## Tela `AdminUsers` — criar e resetar senha

`pages/AdminUsers/AdminUsers.tsx`, acessível só para Admins, usa dois formulários (React Hook
Form + `createUser.schema.ts`/`resetPasswordSchema`) com campos `password` + `confirmPassword`,
validados com `.refine()` conferindo se batem. Veja o fluxo completo, incluindo diagrama de
sequência, em [Autenticação Central → Fluxo de senha](../auth-api/senha.md).
