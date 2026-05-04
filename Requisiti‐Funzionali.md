# Requisiti Funzionali

Aggiornato manualmente dall'operatore quando l'associazione decide nuove funzionalità.  
I test corrispondenti sono in `tests/TEST-PLAN.md` nel repository.

---

## Legenda priorità

| Priorità | Significato |
|----------|-------------|
| 🔴 Must have | Obbligatorio per il lancio della fase |
| 🟡 Should have | Importante, ma non bloccante |
| 🟢 Nice to have | Desiderabile in futuro |

---

## Fase 1 — Sito base

| ID | Requisito | Priorità | Stato |
|----|-----------|----------|-------|
| RF-01 | Homepage mostra mission, attività principali e call-to-action | 🔴 Must | ✅ Attivo |
| RF-02 | Sezione "Chi siamo" con storia, valori e team volontari | 🔴 Must | ✅ Attivo |
| RF-03 | Galleria foto attività laboratori con didascalie accessibili | 🔴 Must | ✅ Attivo |
| RF-04 | Testimonianze visibili come citazioni dirette non modificate | 🔴 Must | ✅ Attivo |
| RF-05 | Form contatti funzionante con conferma email automatica | 🔴 Must | ✅ Attivo |
| RF-06 | Sito accessibile WCAG 2.1 AA (Lighthouse Accessibility ≥ 90) | 🔴 Must | ✅ Attivo |
| RF-07 | Sito ottimizzato per mobile (responsive design) | 🔴 Must | ✅ Attivo |
| RF-08 | SEO base: meta title, description, Open Graph per condivisione social | 🟡 Should | ✅ Attivo |
| RF-09 | Form iscrizione newsletter con double opt-in GDPR compliant | 🔴 Must | ✅ Attivo |
| RF-10 | Privacy policy e cookie policy pubblicate | 🔴 Must | ✅ Attivo |
| RF-11 | Mappa sede associazione con Google Maps | 🟡 Should | ✅ Attivo |

---

## Fase 2 — Donazioni

| ID | Requisito | Priorità | Stato |
|----|-----------|----------|-------|
| RF-20 | Donazione one-off con Stripe (carta, Apple/Google Pay) | 🔴 Must | 🔲 Pianificato |
| RF-21 | Donazione ricorrente mensile o annuale con Stripe Billing | 🔴 Must | 🔲 Pianificato |
| RF-22 | Email di ricevuta automatica dopo ogni donazione | 🔴 Must | 🔲 Pianificato |
| RF-23 | Pagina "Sostienici" con spiegazione impatto della donazione | 🟡 Should | 🔲 Pianificato |
| RF-24 | Link gestione abbonamento (Stripe Customer Portal) | 🔴 Must | 🔲 Pianificato |

---

## Fase 3 — Gestione eventi

| ID | Requisito | Priorità | Stato |
|----|-----------|----------|-------|
| RF-30 | Calendario/lista eventi pubblici con dettagli | 🔴 Must | 🔲 Pianificato |
| RF-31 | Form registrazione evento (gratuito o a pagamento) | 🔴 Must | 🔲 Pianificato |
| RF-32 | Email di conferma registrazione con dettagli evento | 🔴 Must | 🔲 Pianificato |
| RF-33 | Email reminder 24h prima dell'evento | 🟡 Should | 🔲 Pianificato |
| RF-34 | Gestione posti disponibili con lista d'attesa | 🟡 Should | 🔲 Pianificato |
| RF-35 | Mappa location evento integrata nella pagina | 🟡 Should | 🔲 Pianificato |

---

## Fase 4 — Wallet pass e area riservata

| ID | Requisito | Priorità | Stato |
|----|-----------|----------|-------|
| RF-40 | Aggiunta evento ad Apple Wallet via PassKit | 🟡 Should | 🔲 Pianificato |
| RF-41 | Aggiunta evento a Google Wallet via PassKit | 🟡 Should | 🔲 Pianificato |
| RF-42 | Aggiornamento automatico pass se evento cambia | 🟡 Should | 🔲 Pianificato |
| RF-43 | Area riservata per volontari (turni, documenti) | 🟢 Nice | 🔲 Pianificato |
| RF-44 | Area riservata per famiglie (aggiornamenti ospiti) | 🟢 Nice | 🔲 Pianificato |

---

## Fase 5 — Shop

| ID | Requisito | Priorità | Stato |
|----|-----------|----------|-------|
| RF-50 | Catalogo prodotti artigianali dai laboratori | 🔴 Must | 🔲 Pianificato |
| RF-51 | Carrello e checkout con Snipcart | 🔴 Must | 🔲 Pianificato |
| RF-52 | Email di conferma ordine automatica | 🔴 Must | 🔲 Pianificato |
| RF-53 | Gestione inventory (disponibilità prodotti) | 🟡 Should | 🔲 Pianificato |
| RF-54 | Aggiornamento automatico catalogo da Cloudinary metadata | 🟡 Should | 🔲 Pianificato |

---

## Requisiti trasversali (tutte le fasi)

| ID | Requisito | Priorità |
|----|-----------|----------|
| RF-T1 | Tutti i dati personali memorizzati in UE | 🔴 Must |
| RF-T2 | Consenso esplicito e granulare per ogni trattamento | 🔴 Must |
| RF-T3 | Retention automatica con pulizia dati scaduti | 🔴 Must |
| RF-T4 | Sito raggiungibile con monitoring continuo | 🔴 Must |
| RF-T5 | Deploy automatizzato con gate di qualità e sicurezza | 🔴 Must |
| RF-T6 | Documentazione aggiornata automaticamente | 🟡 Should |
| RF-T7 | Notifiche operative su Telegram per l'operatore | 🟡 Should |
