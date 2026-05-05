# Roadmap

## Fase 1 — Sito base + Newsletter
**Timeline:** Ora (settimane 1-4)  
**Costo mensile a regime:** ~€8/mese  
**Prerequisiti:** nessuno

### Da fare
- [ ] Backup WordPress esistente (database SQL + file)
- [X] Creazione repository GitHub
- [ ] Inizializzazione progetto Astro 4
- [ ] Migrazione contenuti da WordPress a file sorgente
- [X] Configurazione GitHub Actions (pipeline base)
- [ ] Setup agenti Claude (contenuto, immagini, QA)
- [ ] Upload foto DJI su Cloudinary con ottimizzazione
- [ ] Configurazione Aruba: svuotare public_html, caricare .htaccess
- [ ] Primo deploy manuale e verifica funzionamento
- [ ] Attivazione GitHub Actions per deploy automatico
- [ ] Setup Brevo: liste, template double opt-in, email transazionale
- [ ] Setup UptimeRobot e bot Telegram
- [ ] Pubblicazione privacy policy e cookie policy
- [ ] Verifica Lighthouse CI ≥ 90 su tutti gli indicatori

### Dipendenze tecniche
Nessuna dipendenza esterna bloccante. Tutto può procedere in parallelo.

---

## Fase 2 — Donazioni + Form contatti
**Timeline:** 2-3 mesi dopo fase 1  
**Costo mensile aggiuntivo:** commissioni Stripe (nessun costo fisso)  
**Prerequisiti:** Privacy policy pubblicata, DPA Stripe firmato

### Da fare
- [ ] Creazione account Stripe in modalità test
- [ ] Configurazione prodotti Stripe: donazione one-off, mensile, annuale
- [ ] Creazione Supabase project (free plan, Francoforte)
- [ ] Definizione schema database (tabelle consensi, iscritti, contatti)
- [ ] Implementazione Row Level Security
- [ ] Pagina "Sostienici" con form donazione → redirect Stripe Checkout
- [ ] Stripe Customer Portal per gestione abbonamenti
- [ ] Edge Function `stripe-webhook` con verifica firma HMAC
- [ ] Email ricevuta donazione via Brevo
- [ ] Test end-to-end in modalità Stripe Test
- [ ] Switch a Stripe Live e verifica transazione reale
- [ ] Aggiornamento registro trattamenti GDPR

### Dipendenze tecniche
- Supabase free plan sufficiente (no Edge Functions ancora)
- La Edge Function webhook richiede Supabase Pro → valutare upgrade

---

## Fase 3 — Gestione eventi
**Timeline:** 4-6 mesi dopo fase 1  
**Costo mensile aggiuntivo:** Supabase Pro €25  
**Prerequisiti:** Fase 2 completata e stabile, Supabase Pro attivato

### Da fare
- [ ] Upgrade Supabase a piano Pro
- [ ] Tabelle database: eventi, registrazioni_eventi con retention
- [ ] Pagina lista eventi con filtro per data
- [ ] Pagina dettaglio evento con form registrazione
- [ ] Edge Function per gestione registrazione (gratuita e a pagamento)
- [ ] Integrazione Stripe per eventi a pagamento
- [ ] Email conferma registrazione via Brevo
- [ ] Email reminder 24h prima via Brevo (scheduled)
- [ ] Gestione lista d'attesa se posti esauriti
- [ ] Mappa location evento con Google Maps
- [ ] Test completo flusso registrazione → pagamento → email

### Dipendenze tecniche
- Richiede Supabase Pro per Edge Functions in produzione
- Richiede account Google Cloud con Maps API abilitata

---

## Fase 4 — Wallet pass + Area riservata
**Timeline:** 6-12 mesi dopo fase 1  
**Costo mensile aggiuntivo:** PassKit €20  
**Prerequisiti:** Fase 3 completata, verifica DPA PassKit

### Da fare
- [ ] Verifica DPA PassKit (dati personali nel pass)
- [ ] Creazione account PassKit
- [ ] Configurazione template pass (logo, colori, campi)
- [ ] Integrazione Edge Function → PassKit API
- [ ] Email conferma evento con pulsante "Aggiungi al wallet"
- [ ] Test su iPhone (Apple Wallet) e Android (Google Wallet)
- [ ] Gestione aggiornamenti automatici pass
- [ ] (Opzionale) Area riservata volontari con Supabase Auth
- [ ] (Opzionale) Area riservata famiglie con Supabase Auth

### Dipendenze tecniche
- PassKit richiede che gli eventi abbiano un ID stabile (già previsto in schema)

---

## Fase 1b — Social Media (in parallelo alla Fase 1)
**Timeline:** Settimane 2-4, in parallelo al sito base  
**Costo mensile aggiuntivo:** €0 (Buffer free) + ~€0.50 Claude API  
**Prerequisiti:** Account Instagram Business e Facebook Page creati, Buffer collegato

### Da fare
- [ ] Crea Facebook Page dell'associazione
- [ ] Crea account Instagram Business collegato alla Facebook Page
- [ ] Crea account Buffer con email associazione
- [ ] Collega Instagram e Facebook Page a Buffer
- [ ] Crea cartella `social-approved/` su Cloudinary con foto già approvate per social
- [ ] Definisci consenso immagini: raccogli consenso scritto da volontari per foto social
- [ ] Ottieni `BUFFER_ACCESS_TOKEN` e aggiungilo a GitHub Secrets
- [ ] Crea script `scripts/agents/social-agent.js`
- [ ] Aggiungi job social al workflow `maintenance.yml` (cron lunedì 09:00)
- [ ] Aggiungi trigger automatico da Supabase Edge Function su nuovo evento
- [ ] Test: genera bozza manuale, verifica arrivo su Buffer, approva e pubblica
- [ ] Imposta orari ottimali su Buffer: Instagram gio 18:30, Facebook lun/mer 10:00

### Dipendenze tecniche
- Instagram Business richiede una Facebook Page collegata
- Buffer free: max 10 post in coda per canale — sufficiente per frequenza associativa
- Il trigger automatico da eventi richiede Supabase (Fase 2) — nel frattempo usa trigger manuale

---

## Fase 5 — Shop online
**Timeline:** Anno 2  
**Costo mensile aggiuntivo:** Snipcart €20  
**Prerequisiti:** Fase 1-2 completate, catalogo prodotti definito

### Da fare
- [ ] Definizione catalogo prodotti con l'associazione
- [ ] Foto prodotti caricate su Cloudinary con metadata
- [ ] Configurazione Snipcart (account, API key, valuta)
- [ ] Pagine prodotto generate automaticamente da agente AI + Cloudinary
- [ ] Integrazione Snipcart nel layout Astro
- [ ] Test carrello e checkout
- [ ] Email conferma ordine via Brevo
- [ ] Gestione inventory in Cloudinary metadata
- [ ] Verifica obblighi fiscali per e-commerce (partita IVA, fatturazione)

### Dipendenze tecniche
- Verifica con commercialista/fiscalista prima del lancio: obblighi e-commerce per associazioni
- Snipcart usa Stripe già configurato: nessun conto separato

---

## Backlog — Idee future non schedulate

| Idea | Note |
|------|-------|
| Analytics privacy-first con Plausible | Alternativa GDPR-friendly a Google Analytics. €9/mese. |
| Blog/news associazione | Astro content collections già pronto per aggiungerlo |
| Multilingua (italiano + inglese) | Astro i18n supportato nativamente |
| QR code check-in eventi | Integra con il pass wallet già previsto |
| App mobile (PWA) | Il sito Astro può diventare PWA con service worker |
| Aste benefiche custom | Supabase Realtime + Stripe. Valutare dopo esperienza con CharityStars/eBay. |
