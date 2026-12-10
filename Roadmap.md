# Roadmap

> Aggiornata maggio 2026 (12/05). Riflette lo stato reale del progetto.

---

## Fase 1 — Sito base ✅ (quasi completata)

### Completato
- [x] Creazione repository GitHub
- [x] Inizializzazione progetto Astro (v6)
- [x] Migrazione contenuti da WordPress (tutte le pagine: home, chi siamo, il centro, testimonianze, sostienici, contatti, privacy, cookie policy)
- [x] Configurazione GitHub Actions — deploy automatico su staging ad ogni push su `main`
- [x] Configurazione Aruba staging con Basic Auth (staging.latendadelpadrenostro.it)
- [x] Upload foto su Cloudinary con ottimizzazione (`f_auto,q_auto`)
- [x] Navigazione mobile con menu hamburger
- [x] Sezione eventi aggiornata con calendario reale 2026
- [x] Privacy policy e cookie policy pubblicate
- [x] Form contatti funzionante — PHP mailer su Aruba, email a info@latendadelpadrenostro.it
- [x] Sezione newsletter in homepage con iscrizione Brevo (lista Newsletter generale)
- [x] Automazione Brevo: email di benvenuto automatica all'iscrizione

### Da completare
- [x] Google Maps nella sezione contatti in homepage (iframe embed senza API key)
- [ ] Deploy produzione su latendadelpadrenostro.it — workflow pronto, mancano 3 secret GitHub: `PROD_FTP_SERVER`, `PROD_FTP_USER`, `PROD_FTP_PASS`
- [ ] Abilitare PHP su sottodominio staging Aruba (per testare form e newsletter anche su staging)
- [ ] Template email Brevo newsletter da rifinire graficamente (logo, colori brand)
- [ ] Verifica Lighthouse ≥ 90 su tutti gli indicatori
- [ ] Setup UptimeRobot per monitoraggio uptime

### Note di progetto
- Il form contatti usa **PHP mailer su Aruba** invece di Supabase (approccio più semplice e senza costi aggiuntivi). I messaggi arrivano direttamente su info@.
- Astro è stato aggiornato a v6 (la roadmap originale prevedeva v4).

---

## Fase 1b — Progetto Festa Mosaico 2026 🔄 (in corso)

Progetto parallelo: mosaico interattivo per l'evento annuale.

### Completato
- [x] Progetto Firebase creato (`festa-ltdpn-2026`, Realtime Database EU)
- [x] Struttura progetto `festa/` nel repository
- [x] Script split immagine, upload Cloudinary, import ospiti, genera QR
- [x] Pagina display mosaico (`display.html`) con aggiornamento real-time
- [x] Pagina guest (`g/index.html`) per scansione QR da mobile
- [x] Pagina admin (`admin.html`) per gestione tessere
- [x] Test completo con griglia 4×3 e 6 ospiti fittizi — funzionante
- [x] Deploy su Firebase Hosting (`festa-ltdpn-2026.web.app`)

### Da completare
- [ ] Ricevere numero definitivo invitati → aggiornare griglia (attualmente 12 tessere di test)
- [ ] Preparare guests.txt reale con lista invitati
- [ ] Ri-splittare immagine e ri-uploadare tessere con dimensioni finali
- [ ] Importare ospiti reali su Firebase
- [ ] Generare e stampare QR code per ogni invitato
- [ ] Script invio email individuale con QR allegato (servizio email da definire)

---

## Fase 2 — Donazioni online ⏳ (non iniziata)

**Prerequisiti:** Fase 1 completata, Privacy policy aggiornata, DPA Stripe firmato

### Da fare
- [ ] Creazione account Stripe in modalità test
- [ ] Configurazione prodotti Stripe: donazione one-off, mensile, annuale
- [ ] Pagina "Sostienici" con form donazione → redirect Stripe Checkout
- [ ] Stripe Customer Portal per gestione abbonamenti
- [ ] Webhook Stripe per conferma pagamento
- [ ] Email ricevuta donazione
- [ ] Test end-to-end in modalità Stripe Test
- [ ] Switch a Stripe Live e verifica transazione reale
- [ ] Aggiornamento registro trattamenti GDPR

---

## Fase 3 — Gestione eventi avanzata ⏳ (non iniziata)

**Prerequisiti:** Fase 2 completata

### Da fare
- [ ] Pagina lista eventi con filtro per data (attualmente la sezione eventi è statica)
- [ ] Form registrazione evento
- [ ] Email conferma registrazione
- [ ] Gestione lista d'attesa se posti esauriti
- [ ] Valutare database (Supabase EU o soluzione alternativa)

---

## Backlog — Idee future non schedulate

| Idea | Note |
|------|-------|
| Analytics privacy-first | Plausible (€9/mese, no cookie banner) o Umami (self-hosted, gratuito). Da valutare dopo go-live. |
| ~~Newsletter~~ | ✅ Implementata con Brevo — lista Newsletter generale, automazione benvenuto attiva. |
| Blog / news associazione | Astro content collections supporta markdown nativamente. |
| Social media automation | Buffer + script AI per post automatici da eventi. |
| App mobile (PWA) | Il sito Astro può diventare PWA con service worker. |
| Wallet pass eventi | PassKit (€20/mese). Da valutare con fase eventi avanzata. |
| Shop online manufatti | Snipcart (€20/mese) + Stripe già configurato. Anno 2. |
| Multilingua IT/EN | Astro i18n supportato nativamente. |
| Eventi come schede separate + modulo per collaboratore | Ogni evento in un file `src/content/eventi/*.md` (titolo, data, luogo, tipo, descrizione, locandina, in evidenza): la homepage genera le schede, le ordina per data e nasconde quelle scadute. Grafica invariata. Il collaboratore eventi invia i dati con un modulo GitHub "Nuovo evento" (issue form) e approva su staging; build e deploy restano manuali. Da fare quando gli aggiornamenti eventi diventano frequenti. Primo passo verso la Fase 3. |
