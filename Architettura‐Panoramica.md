# Architettura — Panoramica

## Principio fondamentale

Il sito è un'applicazione **completamente statica**: Astro genera HTML/CSS/JS puro a build time su GitHub Actions, e Aruba serve quei file senza eseguire nessun codice server. Tutta la logica applicativa (pagamenti, database, email, agenti AI) vive in servizi cloud esterni specializzati.

Questo approccio garantisce:
- **Sicurezza**: nessun runtime server-side = superficie di attacco minima
- **Performance**: file statici = caricamento istantaneo, nessuna query a database per ogni visita
- **Manutenibilità**: un operatore solo può gestire tutto senza competenze DevOps avanzate
- **Costi**: hosting base sufficiente, si paga solo per i servizi che si usano

---

## Schema pipeline di deployment

```
Operatore modifica file sorgente
        ↓
   Git push → GitHub
        ↓
   GitHub Actions si avvia
        ↓
   [1] Agenti Claude AI
       legge file progetto → genera JSON contenuto
        ↓
   [2] Build Astro
       JSON → HTML/CSS/JS statici nella cartella dist/
        ↓
   [3] Deploy staging su Aruba
       FTP upload in /public_html/staging/
        ↓
   [4] Test automatici
       Playwright E2E + Lighthouse CI + html-validate + link checker
        ↓
   [5] Scan sicurezza
       OWASP ZAP baseline scan su URL staging
        ↓
   [6] Deploy produzione (solo se tutti i gate passano)
       FTP upload in /public_html/
        ↓
   [7] Health check post-deploy
        ↓
   [8] Agente documentazione
       aggiorna CHANGELOG.md, RUNBOOK.md
        ↓
   Notifica Telegram → operatore
```

Un gate fallito blocca il processo e notifica l'operatore senza toccare la produzione.

---

## Componenti e responsabilità

| Categoria | Componente | Responsabilità | Costo |
|-----------|------------|----------------|-------|
| **CI/CD** | GitHub | Version control, secret management, Dependabot | €0 |
| **CI/CD** | GitHub Actions | Orchestrazione pipeline completo | €0 |
| **Build** | Astro 4 | Static site generator, zero runtime | €0 |
| **AI** | Claude API | Generazione contenuti, QA, documentazione | ~€3/mese |
| **Hosting** | Aruba Shared | Serve file statici, SSL, FTP | €3-5/mese |
| **Hosting** | Cloudflare | CDN, DDoS protection (opzionale) | €0 |
| **Database** | Supabase PostgreSQL | Dati strutturati, consensi GDPR, audit log | €0→€25/mese |
| **Backend** | Supabase Edge Functions | Webhook Stripe, generazione pass, email trigger | Incluso Pro |
| **Auth** | Supabase Auth | Area riservata volontari/famiglie | Incluso |
| **Pagamenti** | Stripe | Carte, Apple/Google Pay, SEPA, donazioni | 1.5%+€0.25/tx |
| **Shop** | Snipcart | Carrello prodotti artigianali | €20/mese |
| **Email** | Brevo | Newsletter, email transazionali, double opt-in | €0 |
| **Notifiche** | Telegram Bot | Alert operativi per l'operatore | €0 |
| **Media** | Cloudinary | DAM: foto, locandine, catalogo shop | €0 |
| **Mappe** | Google Maps API | Sede e location eventi | €0 |
| **Wallet** | PassKit | Apple Wallet e Google Wallet per eventi | €20/mese |
| **Monitoring** | UptimeRobot | Uptime check ogni 5 min, alert | €0 |
| **Sicurezza** | OWASP ZAP | Scan vulnerabilità pre-deploy | €0 |
| **Sicurezza** | Lighthouse CI | Performance, accessibilità, SEO gate | €0 |
| **Sicurezza** | Dependabot | Aggiornamenti dipendenze automatici | €0 |

---

## Dati mai esposti al browser

Per sicurezza e compliance PCI DSS, questi dati non passano mai dal browser dell'utente:

- Dati di pagamento → gestiti interamente da Stripe (redirect a Checkout)
- Service role key Supabase → solo in GitHub Secrets e Edge Functions
- API key Claude, Brevo, PassKit → solo in GitHub Secrets
- Webhook secret Stripe → verificato crittograficamente in Edge Function

---

## Dove vivono i dati (data residency)

Tutti i dati personali degli utenti sono memorizzati in Unione Europea:

| Dato | Sistema | Sede fisica |
|------|---------|-------------|
| Iscritti newsletter, consensi | Supabase | Francoforte, DE (eu-central-1) |
| Registrazioni eventi | Supabase | Francoforte, DE |
| Email utenti | Brevo | UE (Francia) |
| Dati pagamento | Stripe | UE (non memorizzati da noi) |
| Foto e media | Cloudinary | UE con DPA |

---

## Costi per fase

| Fase | Funzionalità attive | Costo fisso/mese |
|------|--------------------|--------------------|
| 1 — Ora | Sito + newsletter | ~€8 |
| 2 — 2-3 mesi | + Donazioni + form contatti | ~€10 + tx Stripe |
| 3 — 4-6 mesi | + Gestione eventi | ~€35 + tx Stripe |
| 4 — 6-12 mesi | + Wallet pass + area riservata | ~€55 + tx Stripe |
| 5 — Anno 2 | + Shop online | ~€75 + tx Stripe |

---

*Vedi il [diagramma visivo interattivo](https://dberga1.github.io/ltdpn-web-docs/docs/diagramma-architettura.html) per la rappresentazione grafica completa con connessioni e costi.*
