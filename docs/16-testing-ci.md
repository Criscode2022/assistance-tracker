---
title: Testing · GitHub Actions
---

# Testing · GitHub Actions

Workflow: `.github/workflows/test.yml`. Se dispara en `push` y `pull_request`.

## Job `unit-and-integration-tests`

```yaml
- name: Setup Chrome
  uses: browser-actions/setup-chrome@v1
- name: Install dependencies
  run: npm ci --include=optional
- name: Run unit tests
  run: npm run test:ci
  env:
    CHROME_BIN: chrome
    CI: true
- name: Run integration tests
  run: npm run test:integration
  env:
    CHROME_BIN: chrome
    CI: true
```

`ChromeHeadlessCI` (en `karma.conf.js`) añade `--no-sandbox` y `--disable-dev-shm-usage` para el runner de Ubuntu. `CI=true` elige ese launcher.

## Job `e2e-tests`

```yaml
- name: Install Playwright browser
  run: npm run e2e:install
- name: Run E2E tests
  run: npm run e2e:ci
  env:
    CI: true
```

Chromium se instala en el runner; no se sube al repo. `retries: 2` y un solo worker solo en CI (`playwright.config.ts`). Reporter `github` para anotaciones en el PR.

## Job `maestro`

```yaml
- name: Install Maestro
  run: |
    curl -fsSL https://get.maestro.mobile.dev | bash
    echo "$HOME/.maestro/bin" >> "$GITHUB_PATH"
- name: Start the app
  run: npm start > dev-server.log 2>&1 &   # y espera a que :4200 responda
- name: Run the Maestro flows
  run: maestro test --headless --screen-size 1280x1400 .maestro/
```

Corre los 6 flujos de `.maestro/` ([e2e](./15-testing-e2e.md#maestro)) contra `ng serve` en :4200. `MAESTRO_VERSION: 2.12.1` fija la versión del CLI, y `actions/setup-java` pone Java 21, sin el que Maestro no arranca. Chromium va headless en una ventana de 1280×1400: Maestro no puede hacer scroll dentro de `ion-content`, y a esa altura Configuración cabe entera. Si un flujo falla, el job sube las capturas y los logs de `~/.maestro/tests` como artefacto `maestro-debug`.

## Por qué no hay errores de entorno

| Riesgo | Mitigación |
|--------|------------|
| Neon Auth / Data API no están en Actions | `createMockNeonService` en unit/integración; e2e 100 % localStorage |
| Chrome headless en Ubuntu | `browser-actions/setup-chrome` + flags CI + `CHROME_BIN` |
| `ng serve` tarda | `webServer.timeout: 120000` |
| Lockfile desfasado | `npm ci --include=optional` |
| Fechas / i18n flaky | `timezoneId: Europe/Madrid`, `locale: es-ES`, reloj de Jasmine en 2026-05-15 |

Si un e2e rojo es de Ionic, el primer sitio a mirar es el helper `gotoTab` (espera `ion-tab-bar`) y si la semilla se aplicó **antes** del primer `goto`.
