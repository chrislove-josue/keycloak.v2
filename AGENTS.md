# AGENTS.md

## Qu'est-ce que ce dépôt

Un unique thème de connexion Keycloak (thème français/BJCollab, « v2 ») couvrant les flux de connexion, d'inscription et connexes.

- Dossier du thème : `login/` à la racine du dépôt (Keycloak le charge sous le nom du dossier, soit `login` ; `parent=base`).
- Configuration du thème : `login/theme.properties` (`parent=base`, `import=common/keycloak`, overrides de classes PatternFly v5, `darkMode=true`).

## Structure

- `login/*.ftl` – Templates FreeMarker. Les templates de flux (`login.ftl`, `register.ftl`, `login-password.ftl`, …) passent par la macro `registrationLayout` définie dans `template.ftl`, pilotée par des blocs `section` (`header`, `form`, `socialProviders`, `info`).
- Partiels partagés : `field.ftl` (macros input/password/checkbox/clipboard), `buttons.ftl`, `social-providers.ftl`, `divider.ftl`, `footer.ftl`, `qr-code.ftl`, plus les fichiers `*commons.ftl` / `*validation.ftl` par flux.
- `login/messages/messages_en.properties` – ne contient que la clé de métadonnées du thème (`theme.keycloak.v2.login.description=…`).
- `login/messages/messages_fr.properties` – traductions françaises des messages utilisés par les templates (connexion, récupération, WebAuthn/passkeys, TOTP, OAuth, fournisseurs d'identité, etc.).
- `login/resources/css/styles.css` – CSS personnalisé posé sur PatternFly v5 (`var(--pf-v5-…)`, propriétés personnalisées `--keycloak-*`).
- `login/resources/js/` – `password-policy.js` (`validatePassword(password, activePolicies)`), `userProfile.js` (gestion dynamique des champs via MutationObserver).
- `login/resources/img/` – logos, arrière-plans, icônes des fournisseurs sociaux (dont variantes `-light` pour le mode sombre).

## Points d'attention

- Aucun outil de build/lint/test, pas de CI, pas de package.json, pas de scripts. Rien à exécuter ni à vérifier localement ; validation via une instance Keycloak en cours d'exécution avec ce thème installé.
- Les templates sont FreeMarker, rendus à l'exécution par Keycloak – pas de build ni serveur de dev local.
- Style : toutes les classes viennent de PatternFly v5 (`pf-v5-*`) ; les overrides par composant sont déclarés via les clés `kc*` dans `theme.properties`, et le CSS personnalisé dans `styles.css`. Privilégier ces mécanismes plutôt que d'injecter des noms de classes en dur dans les templates.
- Le mode sombre est automatique (`darkMode=true`, classe via `kcDarkModeClass=pf-v5-theme-dark`) via un script inline dans `template.ftl` qui réagit à `prefers-color-scheme`. Les icônes sociales basculent via les sources `<picture>`.
- Les formulaires de connexion/inscription postent vers les actions Keycloak (`${url.loginAction}`, `${url.registrationAction}`) avec `novalidate` ; le wiring du submit repose sur le JS de Keycloak (`onsubmit="login.disabled = true; return true;"`).
- Politique de mot de passe côté client : `password-validation.ftl` construit la liste des politiques actives à partir des `passwordPolicies` du realm et appelle `validatePassword` depuis `password-policy.js` ; les templates d'erreur sont `#errorTemplate` / `#errorItemTemplate`.
- Modules JS référencés par les templates mais absents de ce dépôt : `js/authChecker.js` (`startSessionPolling`, `checkAuthSession`), `js/passwordVisibility.js`, `js/passkeysConditionalAuth.js`.

## Conventions

- Les overrides du thème upstream sont marqués par des commentaires `<!-- template: <keycloak-template>.ftl -->`.
- Réutiliser les clés `msg("...")` existantes du thème `base` de Keycloak avant d'introduire de nouvelles clés de messages.
- Les champs dynamiques du profil utilisateur sont pilotés par des annotations `data-*` émises dans `user-profile-commons.ftl`, gérées par `userProfile.js`.

## Notes pour les agents

- Privilégier la modification des partiels partagés (`field.ftl`, `buttons.ftl`, …) plutôt que la duplication de markup dans les templates de flux.
