# Architettura — Sviluppo & CI/CD

## GitHub

**Repo:** `github.com/[org]/tenda-padre-nostro-website`  
**Visibilità:** Private  
**Piano:** Free (include Dependabot, secret scanning, GitHub Actions)

### Struttura branch

| Branch | Scopo | Deploy target |
|--------|-------|---------------|
| `main` | Produzione | Aruba `/public_html/` |
| `preview` | Staging e test | Aruba `/public_html/staging/` |
| `feature/*` | Sviluppo nuove funzionalità | Nessun deploy automatico |

### Feature di sicurezza attive

- **Dependabot security updates**: PR automatica per patch di sicurezza
- **Secret scanning**: blocca push se rileva API key, token, password nel codice
- **Branch protection su `main`**: nessun push diretto, solo merge da PR con CI verde

### Secrets configurati

| Nome secret | Usato da | Dove trovarlo |
|-------------|----------|---------------|
| `ANTHROPIC_API_KEY` | content-agent.js | console.anthropic.com |
| `ARUBA_FTP_HOST` | deploy.yml | Pannello Aruba → FTP |
| `ARUBA_FTP_USER` | deploy.yml | Pannello Aruba → FTP |
| `ARUBA_FTP_PASSWORD` | deploy.yml | Pannello Aruba → FTP |
| `SUPABASE_URL` | scripts GDPR | Supabase dashboard |
| `SUPABASE_SERVICE_ROLE_KEY` | scripts GDPR, Edge Functions | Supabase dashboard → API |
| `TELEGRAM_BOT_TOKEN` | deploy.yml, maintenance.yml | @BotFather su Telegram |
| `TELEGRAM_CHAT_ID` | deploy.yml, maintenance.yml | `/getUpdates` API Telegram |

---

## GitHub Actions — Workflow

### `deploy.yml` — Pipeline principale

Si attiva su: push a `main` o `preview`, PR su `main`, `workflow_dispatch`.

**Job in sequenza:**

1. `ai-content` — Agenti Claude generano JSON contenuto
2. `build` — Astro compila HTML/CSS/JS, npm audit
3. `deploy-staging` — FTP upload su Aruba staging
4. `test` — Playwright E2E, Lighthouse CI, html-validate
5. `security` — OWASP ZAP baseline scan
6. `deploy-prod` — FTP upload su Aruba produzione (solo da `main`)
7. `health-check` — Verifica HTTP 200 post-deploy
8. `notify` — Messaggio Telegram con esito

### `maintenance.yml` — Manutenzione settimanale

Si attiva ogni lunedì alle 08:00 UTC.

**Job:**

1. `scan-upgrades` — Controlla pacchetti npm outdated → apre issue GitHub
2. `security-scan` — npm audit → alert Telegram se HIGH/CRITICAL
3. `gdpr-retention` — Cancella/anonimizza dati scaduti da Supabase

---

## Astro 4

**Versione Node.js richiesta:** 20 LTS  
**Comando build:** `npm run build`  
**Output:** `dist/` (HTML/CSS/JS puri, nessun runtime)

### Struttura progetto

```
src/
├── content/
│   ├── source/          ← file progetto (dati.txt, testimonianze.txt, ecc.)
│   └── generated/       ← output agenti AI (non committato, generato a runtime)
├── pages/               ← pagine del sito
├── components/          ← componenti Astro
├── layouts/             ← layout pagine
└── scripts/             ← script client-side

scripts/
├── agents/
│   ├── content-agent.js     ← genera testi sito
│   ├── image-agent.js       ← genera alt-text foto
│   ├── qa-agent.js          ← valida qualità contenuto
│   └── docs-agent.js        ← aggiorna documentazione
└── gdpr/
    └── retention-cleanup.js ← cancella dati scaduti

tests/
├── homepage.spec.ts
├── eventi.spec.ts
├── testimonianze.spec.ts    ← verifica integrità citazioni
├── form-contatto.spec.ts
└── accessibility.spec.ts

docs/                        ← generato dagli agenti AI
├── CHANGELOG.md
├── RUNBOOK.md
├── DECISIONS.md
└── SECURITY.md
```

---

## Agenti Claude AI

Tutti usano il modello `claude-sonnet-4-6` via Anthropic API.

### Agente Contenuto
- **Input:** `src/content/source/` (tutti i file progetto)
- **Output:** `src/content/generated/site-content.json`
- **Fa:** genera testi homepage, chi siamo, meta SEO in italiano
- **Non fa:** riscrive le testimonianze (le copia verbatim)

### Agente Immagini
- **Input:** nomi file foto DJI + contesto associazione
- **Output:** JSON con alt-text e didascalie per ogni immagine
- **Fa:** genera testo accessibile e descrittivo in italiano

### Agente QA Testi
- **Input:** output agente contenuto
- **Output:** JSON con flag `OK` / `WARN` / `BLOCK` per ogni sezione
- **Fa:** verifica coerenza tono, lunghezze, completezza
- **Blocca build:** se almeno un flag è `BLOCK`

### Agente Documentazione
- **Input:** diff del commit + stato build
- **Output:** aggiornamenti a `docs/CHANGELOG.md`, `docs/RUNBOOK.md`
- **Quando gira:** dopo ogni deploy su `main` riuscito
- **Non gestisce:** Wiki GitHub (quella la aggiorna l'operatore)
