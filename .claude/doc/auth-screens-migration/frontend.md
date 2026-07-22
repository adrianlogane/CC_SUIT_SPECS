# Implementation Plan: Port Auth Screens (login, forgot-password) into 03-frontEnd

> Scope note: this plan targets the Angular 21 consolidation app at
> `/Users/adrianlogane/Desarrollo/06-ComercialCastro/.worktrees-frontend/auth`
> (worktree of `03-frontEnd`). It is **not** related to the React conventions described
> generically in this agent's persona header — this specific codebase is Angular 21,
> standalone components, signals, Vitest. All conventions below were derived by reading
> the actual target repo and the actual source repo, not assumed from a template.
> No `.claude/sessions/context_session_auth-screens-migration.md` file existed at
> plan time in either the CC_SUIT_SPECS repo or the worktree — proceeding without it.
> **This is a plan only. No files were created/edited in the worktree.**

## 1. What was found in the source (`cc-auth-front`)

Source pages: `src/app/pages/login/` and `src/app/pages/forgot-password/` (Angular 16/17,
NgModule-based, `single-spa`).

### `login/login.component.ts` + `.html`
- Uses `FormBuilder` (`ReactiveFormsModule`) with two controls:
  - `username`: `Validators.required, Validators.email, Validators.minLength(100)`
  - `password`: `Validators.required`
  - **Bug found in source, do not port as-is**: `Validators.minLength(100)` on an email
    field is almost certainly a copy-paste mistake (should probably not be there, or be a
    `maxLength`). Do not replicate it.
  - **Second bug found in source, do not port as-is**: `formIsInvalid()` returns
    `errors.username != null && errors.password != null` — an `&&` where an `||` was
    clearly intended (as written, the form only counts as invalid when *both* fields have
    errors, so a lone invalid email with a valid-looking password would submit anyway).
    Fix this logic in the port (use `||`, or simply rely on `this.loginForm.invalid`).
- Three auth "providers" are branched on: `keycloak` (legacy, default), `custom`
  (username+password against a REST endpoint), and `google` (Google Identity Services
  button, via `google-identity.util.ts` — loads `accounts.google.com/gsi/client` and wires
  a native Google button, then calls `AuthService.loginWithGoogle(idToken)`).
  - The `keycloak` branch also renders a **Microsoft** external-login button
    (`externalLogIn('microsoft')`) that does a full `window.location.href` redirect to an
    IdP-hosted URL returned by `_auth.login(site)`.
  - **None of this (Keycloak redirect, Google Identity SDK, Microsoft external login) is
    in scope for this port.** The new app's `AuthService` is a plain JWT/`email+password`
    REST client (`POST /login`) with no concept of providers, IdP redirects, or Google
    Identity SDK. Do not port `google-identity.util.ts`, the `AuthProvider` branching, or
    the Microsoft/Google buttons. Flag this decision explicitly in your final report:
    Google/Microsoft SSO has no equivalent yet in the new auth model and is out of scope
    unless product explicitly asks for it later.
- On success: source does `window.location.href = this._auth.loggedInRedirectUrl` (full
  page reload, appropriate for single-spa root config). **Do not port this.** New app
  must use `inject(Router).navigateByUrl('/private')` (SPA navigation, no reload).
- On failure: source shows `ModalService.toast({ icon: 'error', title, text })`. New app
  has the equivalent `ToastService.show({ icon: 'error', title, text })` — same shape,
  different service name/import path.
- "Olvidaste tu contraseña" link navigates to `/forgot-password` via `Router.navigate`.
- Uses `AssetsService` for a full-bleed background image (`section.row-fluid.png`) and
  Google/Microsoft logo SVGs. **The new app has no `AssetsService` and no equivalent
  image assets checked into `src/public/`** (verified: `public/` only has favicon +
  manifest). Do not port `AssetsService` or reference missing image paths — build the new
  login/forgot-password screens as a plain centered Tailwind card (see section 4), and
  flag in the report that brand imagery/background assets are an open design item if the
  product wants the same visual treatment as the old MF.
- Spec file `login.component.spec.ts` is a stub (`declarations: [LoginComponent]`, only a
  "should create" test) — not a TDD reference, do not mirror its shallow coverage.

### `forgot-password/forgot-password.component.ts` + `.html`
- Single field: `email` (`Validators.required, Validators.email`).
- On submit: `HttpClient.post(`${environment.APIS.AUTH_SERVICE}/auth/forgot-password`, { email })`.
  Both `next` and `error` callbacks do the exact same thing (set `submitted = true`), with
  a code comment explaining the backend intentionally always returns success to avoid
  leaking which emails are registered (a standard enumeration-prevention pattern).
- After submit, UI swaps to a confirmation panel ("Si el correo existe en nuestro sistema,
  recibirás un enlace... válido por 1 hora") with a "Volver al inicio de sesión" button
  that navigates to `/` (old MF root).
- No Keycloak/Google/Microsoft references in this screen at all — it is a plain REST call.

### Backend contract for forgot-password — **needs a real decision, do not assume with high confidence**
- The source's endpoint is `{OLD_AUTH_SERVICE_BASE}/auth/forgot-password`, but note the
  new app's `AuthService.login()` calls a **bare** `${environment.apiUrl}/login` (no
  `/auth` prefix) and `refresh()` calls `${environment.apiUrl}/refresh`. This tells us the
  new backend's URL convention drops the `/auth` segment used by the old microservice.
  By direct analogy, the new endpoint would most likely be `${environment.apiUrl}/forgot-password`
  (bare, no `/auth` prefix, matching `/login` and `/refresh`) — **but this is an inference
  from a two-data-point pattern, not a confirmed contract.** There is no existing
  `forgot-password` or `reset-password` route anywhere in the new backend as far as this
  plan's research could tell (this plan did not audit the backend repo — that is out of
  this frontend agent's scope). **Flag this explicitly as an open question for
  backend/product before wiring the real HTTP call**, and in the meantime implement the
  `AuthService.requestPasswordReset(email)` method calling the inferred bare path so the
  screen is functionally complete and testable, but call this out prominently in the
  final report as "needs confirmation," not as settled.

## 2. Conventions confirmed by reading the target app (`03-frontEnd` / worktree)

- All routed "page" components in this app use the `XxxPage` class name / `xxx.page.ts`
  file suffix pattern, e.g. `AreasListPage` in
  `src/app/private/operaciones/areas/areas-list.page.ts`, with a separate
  `areas-list.page.html` and `areas-list.page.spec.ts` alongside it, and no `.scss` file
  (styling is Tailwind utility classes only, no per-component stylesheets exist anywhere
  in `private/`). Follow the same for the two new screens: `LoginPage` /
  `login.page.ts` / `login.page.html` / `login.page.spec.ts`, and `ForgotPasswordPage` /
  `forgot-password.page.ts` / `.html` / `.spec.ts`.
- Standalone components (`standalone: true` is implicit/default in Angular 21 — do not
  add the `standalone: true` flag explicitly if the codebase's existing components omit
  it; check `area-form-modal.ts` and `areas-list.page.ts` — both declare
  `standalone: true` explicitly in their `@Component` decorator, so **do include it
  explicitly** to match existing style).
- Forms: this codebase uses **both** patterns depending on complexity —
  `ReactiveFormsModule` + `FormBuilder` (see `area-filters.ts`) for validated forms, and
  plain `FormsModule` + `[(ngModel)]` + manual `errors` object (see `area-form-modal.ts`)
  for simpler cases. Because the source login screen already has meaningful per-field
  validators (`required`, `email`) and validation-state UX to replicate faithfully, **use
  `ReactiveFormsModule` + `FormBuilder`**, matching `area-filters.ts`'s style:
  `private readonly fb = new FormBuilder();` (constructed inline, not `inject(FormBuilder)`
  — that's the exact existing local convention in this repo, follow it) and a `readonly
  xxxForm = this.fb.group({...})` field.
- Error display convention: `@if (errors.fieldName) { <p class="text-xs text-red-600">{{ errors.fieldName }}</p> }`
  — confirmed in `area-form-modal.html`. Use exactly this class (`text-xs text-red-600`),
  not the task brief's `text-red-600 text-xs` (same classes, but match existing ordering
  for consistency, it doesn't matter functionally but keep it visually grep-consistent).
- Control flow: use the new `@if` / `@for` block syntax (not `*ngIf`/`*ngFor`) — confirmed
  used everywhere in `private/` (`area-form-modal.html`, `areas-list.page.html`).
- Buttons/inputs: plain Tailwind, no component library. Primary action button style seen
  repeatedly: `class="rounded bg-brand-blue px-3 py-1 text-white"`; secondary/outline:
  `class="rounded border border-gray-300 px-3 py-1"`; text inputs:
  `class="w-full rounded border border-gray-300 px-2 py-1"`. Reuse these exact utility
  classes for the login/forgot-password inputs and buttons rather than inventing new ones,
  for visual consistency across the app.
- `data-testid` attributes are used on structurally significant elements (modal
  wrappers, backdrops) in `area-form-modal.html` — add `data-testid="login-form"` and
  `data-testid="forgot-password-form"` on the `<form>` elements for consistency and to
  give specs a stable non-text selector if needed (optional but recommended, low cost).
- Services are injected with `inject()`, never constructor injection — confirmed in
  `auth.service.ts`, `areas-list.page.ts`, all of `core/services/*`.
- Spec convention (Vitest + `TestBed`, no `TestBed.configureTestingModule({ declarations })`
  — that pattern is from the old NgModule world and does not apply here): see
  `areas-list.page.spec.ts` for the pattern to mirror — `TestBed.configureTestingModule({
  imports: [ThePageComponent], providers: [provideRouter([]), { provide: X, useValue: mock }] })`,
  then `TestBed.createComponent(...)`, call `fixture.detectChanges()`, assert on component
  public signals/getters and on injected mock calls (`vi.fn()`, `expect(...).toHaveBeenCalledWith(...)`).
  For HTTP-touching specs (`auth.service.spec.ts`), the pattern is
  `provideHttpClient(), provideHttpClientTesting()` + `HttpTestingController` + `httpMock.expectOne(...)`
  + `req.flush(...)` + `httpMock.verify()` in `afterEach`. Component specs for
  Login/ForgotPassword should mock `AuthService`/`Router`/`ToastService` via
  `{ provide: X, useValue: {...} }` — never real HTTP, never real navigation (per the
  task brief, and consistent with `areas-list.page.spec.ts`).
- `AuthTokens` / `JwtPayload` models live in `src/app/core/models/auth-tokens.model.ts`.
  No changes needed there for login. If a password-reset request/response model is
  needed, define it inline in the service method signature (`Observable<void>` is enough
  since the backend intentionally returns no meaningful body — see forgot-password
  behavior above) rather than adding a new model file for a one-field request.
- `environment.ts` (`src/environments/environment.ts`) exposes `apiUrl:
  'https://api-ccsuite.nexia.cl'` — this is the single base URL constant to use, no
  `environment.APIS.*` nesting like the old MF (that structure does not exist in this app).
- `auth.guard.ts` (`src/app/core/guards/auth.guard.ts`) already redirects unauthenticated
  users to `router.navigate(['/login'])` — confirms the login route path **must** be
  exactly `'login'` (not `'auth/login'` or similar) for the guard's redirect to work.
- `app.routes.ts` currently only has the `'private'` branch; it explicitly must not be
  touched by this work (per task brief) — the new `publicRoutes` array is reported back
  for manual merging.
- Brand tokens (already embedded in `src/index.html`, Tailwind CDN-style config, not a
  separate config file): `brand-blue #1b4ddb`, `brand-cyan #4bd6fd`, font families
  `heading: Manrope`, `sans: Inter`, `body: Hanken Grotesk`. Use `bg-brand-blue`,
  `text-brand-blue`, etc. Tailwind utility classes — confirmed already wired into
  `tailwind.config`-equivalent inline config in `index.html`, no import needed in
  components.
- No `.scss` files exist anywhere under `private/` — do not create one for the new
  screens either; Tailwind utilities only, inline in the `.html` templates.

## 3. Files to create

### 3.1 `src/app/core/services/auth.service.ts` — one new method (edit existing file)
Add alongside the existing `login`/`refresh` methods:

```ts
requestPasswordReset(email: string): Observable<void> {
  return this.http.post<void>(`${environment.apiUrl}/forgot-password`, { email });
}
```

- Naming: `requestPasswordReset`, not `forgotPassword`, to read as an action/intent (matches
  existing verb-first method naming style: `login`, `refresh`).
- **Do not** add `tap()`/token storage here — this call never returns tokens.
- **Flag prominently in the report**: the path `${environment.apiUrl}/forgot-password` is
  an inferred convention (dropping the old `/auth` prefix, by analogy with `/login` and
  `/refresh`), not a confirmed backend contract. If backend/product later confirm a
  different path (e.g. `/auth/forgot-password` or `/password-reset`), only this one string
  needs to change.

### 3.2 `src/app/core/services/auth.service.spec.ts` — add one new test block (edit existing file)
Mirror the existing `login`/`refresh` HTTP-testing pattern exactly (same
`provideHttpClient()/provideHttpClientTesting()` setup already in the file):

```ts
it('requests a password reset email', () => {
  service.requestPasswordReset('user@example.com').subscribe();

  const req = httpMock.expectOne(`${environment.apiUrl}/forgot-password`);
  expect(req.request.method).toBe('POST');
  expect(req.request.body).toEqual({ email: 'user@example.com' });
  req.flush(null);
});
```

Write this test FIRST (it will fail — `requestPasswordReset` doesn't exist yet), confirm
the failure, then add the method from 3.1.

### 3.3 `src/app/public/login/login.page.ts` (new)
```ts
import { Component, WritableSignal, inject, signal } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Router, RouterLink } from '@angular/router';
import { first } from 'rxjs';

import { AuthService } from '../../core/services/auth.service';
import { ToastService } from '../../core/services/toast.service';

interface LoginFormErrors {
  email: string | null;
  password: string | null;
}

@Component({
  selector: 'app-login-page',
  standalone: true,
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './login.page.html',
})
export class LoginPage {
  private readonly authService = inject(AuthService);
  private readonly router = inject(Router);
  private readonly toast = inject(ToastService);
  private readonly fb = new FormBuilder();

  private readonly _loading = signal(false);
  private readonly _errors: WritableSignal<LoginFormErrors> = signal({ email: null, password: null });

  readonly loading = this._loading.asReadonly();
  readonly errors = this._errors.asReadonly();

  readonly loginForm = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required]],
  });

  submit(): void {
    this._errors.set(this.buildErrors());
    if (this.loginForm.invalid) {
      return;
    }

    const { email, password } = this.loginForm.getRawValue();
    this._loading.set(true);

    this.authService
      .login(email!, password!)
      .pipe(first())
      .subscribe({
        next: () => {
          this._loading.set(false);
          this.router.navigateByUrl('/private');
        },
        error: () => {
          this._loading.set(false);
          this.toast.show({
            icon: 'error',
            title: 'No se pudo iniciar sesión',
            text: 'Credenciales incorrectas',
          });
        },
      });
  }

  private buildErrors(): LoginFormErrors {
    const emailErrors = this.loginForm.controls.email.errors;
    const passwordErrors = this.loginForm.controls.password.errors;

    return {
      email: emailErrors ? this.messageFor(emailErrors) : null,
      password: passwordErrors ? this.messageFor(passwordErrors) : null,
    };
  }

  private messageFor(errors: Record<string, unknown>): string {
    if (errors['email']) return 'La dirección e-mail no es válida.';
    if (errors['required']) return 'Este campo es requerido.';
    return 'Este campo no es válido.';
  }
}
```

Notes on this design vs. the source:
- Fixed the two bugs noted in section 1 (`minLength(100)`, the `&&`/`||` logic) by relying
  on `this.loginForm.invalid` directly instead of hand-rolled boolean combination.
- `loading` is exposed as a signal (`.asReadonly()`), matching `AreasListPage`'s pattern of
  private writable signal + public readonly getter, rather than the source's plain getter
  over a private signal (both work, but the readonly-signal pattern is what's already
  standard in this repo, e.g. `readonly loading = this._loading.asReadonly();` in
  `AreasListPage`).
- No `provider` branching, no Google/Microsoft, no `AssetsService`, no
  `window.location.href` — all per section 1's scope decisions.
- `RouterLink` imported for the "forgot password" link in the template (simpler than a
  `(click)` handler calling `router.navigate`, and idiomatic Angular).

### 3.4 `src/app/public/login/login.page.html` (new)
```html
<main class="flex min-h-screen items-center justify-center bg-gray-50 p-6">
  <section class="w-full max-w-sm rounded-lg border border-gray-200 bg-white p-6">
    <h1 class="mb-4 text-center font-heading text-2xl font-semibold text-brand-blue">Iniciar sesión</h1>

    <form [formGroup]="loginForm" (ngSubmit)="submit()" data-testid="login-form" class="space-y-3">
      <div>
        <label class="block text-sm" for="login-email">Correo electrónico</label>
        <input
          id="login-email"
          type="email"
          formControlName="email"
          placeholder="nombre@empresa.com"
          class="w-full rounded border border-gray-300 px-2 py-1"
        />
        @if (errors().email) {
          <p class="text-xs text-red-600">{{ errors().email }}</p>
        }
      </div>

      <div>
        <label class="block text-sm" for="login-password">Contraseña</label>
        <input
          id="login-password"
          type="password"
          formControlName="password"
          placeholder="Contraseña"
          class="w-full rounded border border-gray-300 px-2 py-1"
        />
        @if (errors().password) {
          <p class="text-xs text-red-600">{{ errors().password }}</p>
        }
      </div>

      <button
        type="submit"
        [disabled]="loading()"
        class="w-full rounded bg-brand-blue px-3 py-2 text-white disabled:opacity-50"
      >
        {{ loading() ? 'Ingresando…' : 'Ingresar' }}
      </button>
    </form>

    <p class="mt-4 text-center text-sm">
      <a routerLink="/forgot-password" class="text-brand-blue underline">¿Olvidaste tu contraseña?</a>
    </p>
  </section>
</main>
```

### 3.5 `src/app/public/login/login.page.spec.ts` (new — write BEFORE the component)
Mirror `areas-list.page.spec.ts`'s setup style:

```ts
import { TestBed } from '@angular/core/testing';
import { provideRouter, Router } from '@angular/router';
import { of, throwError } from 'rxjs';
import { describe, it, expect, vi, beforeEach } from 'vitest';

import { LoginPage } from './login.page';
import { AuthService } from '../../core/services/auth.service';
import { ToastService } from '../../core/services/toast.service';

function setup(overrides: Partial<AuthService> = {}) {
  const authService: Partial<AuthService> = {
    login: vi.fn().mockReturnValue(of({ accessToken: 'a', refreshToken: 'r' })),
    ...overrides,
  };
  const toastService = { show: vi.fn() };

  TestBed.configureTestingModule({
    imports: [LoginPage],
    providers: [
      provideRouter([]),
      { provide: AuthService, useValue: authService },
      { provide: ToastService, useValue: toastService },
    ],
  });

  const fixture = TestBed.createComponent(LoginPage);
  const router = TestBed.inject(Router);
  vi.spyOn(router, 'navigateByUrl');

  return { fixture, component: fixture.componentInstance, authService, toastService, router };
}

describe('LoginPage', () => {
  beforeEach(() => vi.clearAllMocks());

  it('does not call login and sets validation errors when the form is invalid', () => {
    const { fixture, component, authService } = setup();
    fixture.detectChanges();

    component.loginForm.setValue({ email: 'not-an-email', password: '' });
    component.submit();

    expect(authService.login).not.toHaveBeenCalled();
    expect(component.errors().email).toBeTruthy();
    expect(component.errors().password).toBeTruthy();
  });

  it('logs in and navigates to /private on success', () => {
    const { fixture, component, authService, router } = setup();
    fixture.detectChanges();

    component.loginForm.setValue({ email: 'user@example.com', password: 'secret' });
    component.submit();

    expect(authService.login).toHaveBeenCalledWith('user@example.com', 'secret');
    expect(router.navigateByUrl).toHaveBeenCalledWith('/private');
  });

  it('shows an error toast on invalid credentials', () => {
    const { fixture, component, toastService } = setup({
      login: vi.fn().mockReturnValue(throwError(() => new Error('401'))),
    });
    fixture.detectChanges();

    component.loginForm.setValue({ email: 'user@example.com', password: 'wrong' });
    component.submit();

    expect(toastService.show).toHaveBeenCalledWith(expect.objectContaining({ icon: 'error' }));
  });
});
```

Run `npm test -- --watch=false` right after creating this spec (before `login.page.ts`
exists) to confirm it fails with a clear "cannot find module" / compile error, per TDD
requirement, then implement 3.3/3.4, then re-run to green.

### 3.6 `src/app/public/forgot-password/forgot-password.page.ts` (new)
```ts
import { Component, signal } from '@angular/core';
import { Component as _Component, inject } from '@angular/core'; // (illustrative only — see note below)
```

Actual planned implementation (write this out directly, the snippet above was just noting
not to double-import — use a single clean import block):

```ts
import { Component, inject, signal } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Router, RouterLink } from '@angular/router';
import { first } from 'rxjs';

import { AuthService } from '../../core/services/auth.service';

@Component({
  selector: 'app-forgot-password-page',
  standalone: true,
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './forgot-password.page.html',
})
export class ForgotPasswordPage {
  private readonly authService = inject(AuthService);
  private readonly router = inject(Router);
  private readonly fb = new FormBuilder();

  private readonly _loading = signal(false);
  private readonly _submitted = signal(false);

  readonly loading = this._loading.asReadonly();
  readonly submitted = this._submitted.asReadonly();

  readonly forgotPasswordForm = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
  });

  submit(): void {
    if (this.forgotPasswordForm.invalid) {
      return;
    }

    this._loading.set(true);
    const { email } = this.forgotPasswordForm.getRawValue();

    this.authService
      .requestPasswordReset(email!)
      .pipe(first())
      .subscribe({
        // Backend intentionally always reports success to avoid leaking which emails
        // are registered — show the same confirmation regardless of outcome.
        next: () => this.finish(),
        error: () => this.finish(),
      });
  }

  private finish(): void {
    this._loading.set(false);
    this._submitted.set(true);
  }

  backToLogin(): void {
    this.router.navigateByUrl('/login');
  }
}
```

(Ignore the illustrative two-line snippet above the real block — that was a note-to-self
about not double-importing `Component`; only emit the second, complete code block when
implementing.)

### 3.7 `src/app/public/forgot-password/forgot-password.page.html` (new)
```html
<main class="flex min-h-screen items-center justify-center bg-gray-50 p-6">
  <section class="w-full max-w-sm rounded-lg border border-gray-200 bg-white p-6">
    <h1 class="mb-4 text-center font-heading text-2xl font-semibold text-brand-blue">
      Recuperar contraseña
    </h1>

    @if (!submitted()) {
      <p class="mb-4 text-sm">Ingresa tu correo para recibir un enlace de restablecimiento de contraseña.</p>

      <form [formGroup]="forgotPasswordForm" (ngSubmit)="submit()" data-testid="forgot-password-form" class="space-y-3">
        <div>
          <label class="block text-sm" for="forgot-password-email">Correo electrónico</label>
          <input
            id="forgot-password-email"
            type="email"
            formControlName="email"
            placeholder="nombre@empresa.com"
            class="w-full rounded border border-gray-300 px-2 py-1"
          />
          @if (forgotPasswordForm.controls.email.touched && forgotPasswordForm.controls.email.invalid) {
            <p class="text-xs text-red-600">Ingresa un correo electrónico válido.</p>
          }
        </div>

        <button
          type="submit"
          [disabled]="loading()"
          class="w-full rounded bg-brand-blue px-3 py-2 text-white disabled:opacity-50"
        >
          {{ loading() ? 'Enviando…' : 'Enviar enlace' }}
        </button>
      </form>
    } @else {
      <p class="mb-4 text-sm">
        Si el correo existe en nuestro sistema, recibirás un enlace para restablecer tu
        contraseña (válido por 1 hora).
      </p>
      <button type="button" (click)="backToLogin()" class="w-full rounded bg-brand-blue px-3 py-2 text-white">
        Volver al inicio de sesión
      </button>
    }

    <p class="mt-4 text-center text-sm">
      <a routerLink="/login" class="text-brand-blue underline">Volver al inicio de sesión</a>
    </p>
  </section>
</main>
```
(The extra bottom link is harmless with the button in the `else` branch — consider
dropping the redundant "Volver al inicio de sesión" `<a>` when `submitted()` is true, to
avoid showing it twice; keep it only for the initial form state, or wrap it in
`@if (!submitted())`.)

### 3.8 `src/app/public/forgot-password/forgot-password.page.spec.ts` (new — write FIRST)
Same structure as 3.5, mocking `AuthService.requestPasswordReset`:

```ts
import { TestBed } from '@angular/core/testing';
import { provideRouter, Router } from '@angular/router';
import { of, throwError } from 'rxjs';
import { describe, it, expect, vi, beforeEach } from 'vitest';

import { ForgotPasswordPage } from './forgot-password.page';
import { AuthService } from '../../core/services/auth.service';

function setup(overrides: Partial<AuthService> = {}) {
  const authService: Partial<AuthService> = {
    requestPasswordReset: vi.fn().mockReturnValue(of(undefined)),
    ...overrides,
  };

  TestBed.configureTestingModule({
    imports: [ForgotPasswordPage],
    providers: [provideRouter([]), { provide: AuthService, useValue: authService }],
  });

  const fixture = TestBed.createComponent(ForgotPasswordPage);
  const router = TestBed.inject(Router);
  vi.spyOn(router, 'navigateByUrl');

  return { fixture, component: fixture.componentInstance, authService, router };
}

describe('ForgotPasswordPage', () => {
  beforeEach(() => vi.clearAllMocks());

  it('does not submit when the email is invalid', () => {
    const { fixture, component, authService } = setup();
    fixture.detectChanges();

    component.forgotPasswordForm.setValue({ email: 'not-an-email' });
    component.submit();

    expect(authService.requestPasswordReset).not.toHaveBeenCalled();
  });

  it('shows the confirmation panel after a successful request', () => {
    const { fixture, component, authService } = setup();
    fixture.detectChanges();

    component.forgotPasswordForm.setValue({ email: 'user@example.com' });
    component.submit();

    expect(authService.requestPasswordReset).toHaveBeenCalledWith('user@example.com');
    expect(component.submitted()).toBe(true);
  });

  it('shows the confirmation panel even when the backend call fails (no email enumeration)', () => {
    const { fixture, component } = setup({
      requestPasswordReset: vi.fn().mockReturnValue(throwError(() => new Error('network'))),
    });
    fixture.detectChanges();

    component.forgotPasswordForm.setValue({ email: 'user@example.com' });
    component.submit();

    expect(component.submitted()).toBe(true);
  });

  it('navigates to /login when going back', () => {
    const { fixture, component, router } = setup();
    fixture.detectChanges();

    component.backToLogin();

    expect(router.navigateByUrl).toHaveBeenCalledWith('/login');
  });
});
```

### 3.9 `src/app/public/public.routes.ts` (new)
```ts
import { Routes } from '@angular/router';

export const publicRoutes: Routes = [
  {
    path: 'login',
    loadComponent: () => import('./login/login.page').then((m) => m.LoginPage),
  },
  {
    path: 'forgot-password',
    loadComponent: () => import('./forgot-password/forgot-password.page').then((m) => m.ForgotPasswordPage),
  },
];
```

## 4. Exact top-level route entries to report for manual merge into `app.routes.ts`

Per the task brief, do **not** touch `src/app/app.routes.ts` — report these two entries
(equivalent in shape to how `private` routes are nested, but flat/top-level, no
`authGuard`):

```ts
{
  path: 'login',
  loadComponent: () => import('./public/login/login.page').then((m) => m.LoginPage),
},
{
  path: 'forgot-password',
  loadComponent: () => import('./public/forgot-password/forgot-password.page').then((m) => m.ForgotPasswordPage),
},
```

Alternative (arguably cleaner, matches the `public.routes.ts` file created in 3.9 and
avoids duplicating the loadComponent wiring): merge as a single top-level entry using
`loadChildren`:

```ts
{
  path: '',
  loadChildren: () => import('./public/public.routes').then((m) => m.publicRoutes),
},
```

Recommend the `loadChildren` form since `public.routes.ts` (3.9) already exists as a
deliverable either way — whoever merges into `app.routes.ts` should pick one of the two
(don't do both), and should also decide whether unauthenticated `''` (empty path) should
redirect to `/login` (not in scope for this port — flag it as a follow-up if there's no
existing redirect for the app root).

## 5. Sequencing / TDD checklist (in order)

1. `auth.service.spec.ts`: add the `requestPasswordReset` test (3.2). Run
   `npm test -- --watch=false`, confirm it fails (method doesn't exist / compile error).
2. `auth.service.ts`: add `requestPasswordReset` (3.1). Re-run, confirm green. Commit
   (`feat(auth): add requestPasswordReset to AuthService`).
3. `login.page.spec.ts` (3.5) first, confirm red, then `login.page.ts` (3.3) +
   `login.page.html` (3.4), confirm green. Commit (`feat(auth): port login screen`).
4. `forgot-password.page.spec.ts` (3.8) first, confirm red, then
   `forgot-password.page.ts` (3.6) + `.html` (3.7), confirm green. Commit
   (`feat(auth): port forgot-password screen`).
5. `public.routes.ts` (3.9). No spec strictly required for a routes file with no logic,
   but running `npm run build` afterward is the verification that the lazy imports
   resolve correctly. Commit (`feat(auth): add public routes for login and forgot-password`)
   — or fold into the login commit if preferred, but per the task brief's "one commit per
   screen" note, a separate small commit for the routes file is also acceptable.
6. Final verification: `npm test -- --watch=false` and `npm run build`, both must pass,
   before considering the work done.

Remember the Node version preamble before every npm/ng command:
```
export NVM_DIR="$HOME/.nvm"; [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"; nvm use 22.15.0
```

## 6. Summary of open questions / explicit flags for the final report

1. **Forgot-password backend contract is NOT confirmed.** Implemented against
   `POST ${environment.apiUrl}/forgot-password` by analogy with `/login` and `/refresh`
   dropping the old `/auth` prefix — this is an inference, not a verified contract. Needs
   real backend confirmation before this is production-ready.
2. Google Sign-In and Microsoft/Keycloak external login from the source are intentionally
   **not** ported — the new auth model has no provider concept. Flag as a deliberate scope
   cut, not an oversight.
3. No background image / logo assets exist in the new app's `public/` folder — the new
   screens are plain Tailwind cards, not a pixel-perfect visual port of the old MF's
   branded background. Flag as an open design/asset item if visual parity is desired.
4. Two bugs in the source login component were identified and intentionally NOT
   reproduced: the `minLength(100)` validator on the email field, and the `&&` vs `||`
   logic bug in `formIsInvalid()`.
