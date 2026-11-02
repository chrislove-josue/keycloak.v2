# AGENTS.md

## What this repo is

A single Keycloak login theme (French/BJCollab branded, "v2") covering the login, registration and related flows.

- Theme folder: `login/` at the repo root (Keycloak loads it under the folder name, i.e. `login`; `parent=base`).
- Theme config: `login/theme.properties` (`parent=base`, `import=common/keycloak`, PatternFly v5 `kc*` class overrides, `darkMode=true`).

## Layout

- `login/*.ftl` – FreeMarker templates. Flow templates (`login.ftl`, `register.ftl`, `login-password.ftl`, …) render through the `registrationLayout` macro in `template.ftl`, driven by `section` blocks (`header`, `form`, `socialProviders`, `info`).
- Shared partials: `field.ftl` (input/password/checkbox/clipboard macros), `buttons.ftl`, `social-providers.ftl`, `divider.ftl`, `footer.ftl`, `qr-code.ftl`, plus per-flow `*commons.ftl` / `*validation.ftl` files.
- `login/messages/messages_en.properties` – contains only the theme metadata key (`theme.keycloak.v2.login.description=…`). User-facing `msg(...)` keys are inherited from the Keycloak `base` theme, not defined here.
- `login/resources/css/styles.css` – custom CSS layered on PatternFly v5 (`var(--pf-v5-…)`, `--keycloak-*` custom properties).
- `login/resources/js/` – `password-policy.js` (`validatePassword(password, activePolicies)`), `userProfile.js` (MutationObserver-based dynamic field handling).
- `login/resources/img/` – logos, backgrounds, social provider icons (incl. dark-mode `-light` variants).

## Gotchas

- No build/lint/test tooling, no CI, no package.json, no scripts. Nothing to run or verify locally; validation happens via a running Keycloak instance with this theme installed.
- Templates are FreeMarker, rendered at runtime by Keycloak — no compile step or local dev server.
- Styling: all classes come from PatternFly v5 (`pf-v5-*`); per-component overrides are declared as `kc*` keys in `theme.properties` and custom CSS in `styles.css`. Prefer these over hardcoding class names in templates.
- Dark mode is automatic (`darkMode=true`, class from `kcDarkModeClass=pf-v5-theme-dark`) via an inline module script in `template.ftl` reacting to `prefers-color-scheme`. Social icons switch via `<picture>` sources.
- Login/register forms post to Keycloak actions (`${url.loginAction}`, `${url.registrationAction}`) with `novalidate`; submit wiring relies on Keycloak JS (`onsubmit="login.disabled = true; return true;"`).
- Client-side password policy: `password-validation.ftl` builds the active policy list from realm `passwordPolicies` and calls `validatePassword` from `password-policy.js`; error templates are `#errorTemplate` / `#errorItemTemplate`.
- JS modules referenced by templates but not present in this repo: `js/authChecker.js` (`startSessionPolling`, `checkAuthSession`), `js/passwordVisibility.js`, `js/passkeysConditionalAuth.js`.

## Conventions

- Upstream Keycloak overrides are marked with `<!-- template: <keycloak-template>.ftl -->` comments.
- Reuse existing `msg("...")` keys from the Keycloak `base` theme before introducing new message keys.
- Dynamic user-profile fields are driven by `data-*` annotations emitted in `user-profile-commons.ftl`, handled by `userProfile.js`.

## Notes for agents

- Prefer editing shared partials (`field.ftl`, `buttons.ftl`, …) over duplicating markup in flow templates.
