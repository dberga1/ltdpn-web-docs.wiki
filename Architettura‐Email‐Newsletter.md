# Architettura — Email & Newsletter

## Brevo

**Account:** [email account]  
**Dashboard:** app.brevo.com  
**Piano:** Free (300 email/giorno, contatti illimitati)  
**Server:** UE (Francia) — GDPR compliant, DPA disponibile automaticamente  
**Double opt-in:** attivo su tutte le liste

---

## Liste contatti

| ID Lista | Nome | Descrizione | Consenso richiesto |
|----------|------|-------------|-------------------|
| 1 | Newsletter generale | Aggiornamenti associazione, eventi aperti, storie | Newsletter |
| 2 | Famiglie e ospiti | Comunicazioni attività, variazioni programma | Comunicazioni familiari |
| 3 | Donatori | Report impatto donazioni, campagne raccolta fondi | Comunicazioni donatori |
| 4 | Volontari | Turni, formazione, incontri interni | Comunicazioni volontari |

Un utente può iscriversi a più liste, ognuna con consenso separato e disiscrizione indipendente.

---

## Email transazionali

Partono automaticamente in risposta a un'azione dell'utente. Gestite da Supabase Edge Functions che chiamano l'API Brevo.

| Template | Trigger | Contiene |
|----------|---------|---------|
| `conferma-iscrizione-newsletter` | Iscrizione form | Link double opt-in |
| `conferma-registrazione-evento` | Registrazione evento | Dettagli evento, link pass wallet |
| `promemoria-evento` | 24h prima dell'evento | Dettagli, mappa, link wallet pass |
| `ricevuta-donazione` | Pagamento Stripe riuscito | Importo, data, intestazione fiscale |
| `conferma-ordine-shop` | Ordine Snipcart completato | Riepilogo ordine, tempi consegna |
| `reset-accesso-area-riservata` | Richiesta magic link | Link di accesso (valido 1h) |

---

## Campagne newsletter

Le campagne sono inviate manualmente dall'operatore — l'automazione copre solo la generazione del testo.

### Workflow newsletter

```
1. Operatore decide di inviare la newsletter
        ↓
2. Lancia l'agente newsletter:
   node scripts/agents/newsletter-agent.js "temi: orto sociale, evento 15 giugno"
        ↓
3. Agente genera bozza HTML ottimizzata per email
        ↓
4. Operatore apre Brevo → Campaigns → New campaign
        ↓
5. Incolla HTML o usa drag & drop con URL Cloudinary per immagini
        ↓
6. Seleziona lista/e destinatari
        ↓
7. Anteprima su desktop e mobile
        ↓
8. Pianifica invio (data e ora) o invia subito
        ↓
9. Brevo gestisce invio, tracciamento aperture/click, disiscrizioni
```

### L'agente newsletter

Lo script `scripts/agents/newsletter-agent.js` riceve un input breve dall'operatore (temi del mese, eventuali link, tone of voice) e genera:
- HTML completo ottimizzato per client email (no CSS grid, inline styles)
- Oggetto email con A/B testing opzionale (2 varianti)
- Preview text (il testo che appare nelle notifiche email)
- Versione testo puro (per client che non renderizzano HTML)

L'operatore controlla, aggiusta se necessario, e incolla su Brevo. Non si automatizza l'invio: la decisione finale è sempre dell'operatore.

---

## Telegram Bot — notifiche operative

Il bot è separato da Brevo ed è esclusivamente per l'operatore, non per gli utenti del sito.

**Messaggi inviati:**

| Evento | Messaggio |
|--------|-----------|
| Deploy riuscito | `✅ Deploy OK — commit abc123 — link sito` |
| Deploy fallito | `❌ Deploy FAILED — job: test — vedi Actions` |
| Sito down | `🔴 Sito non raggiungibile da 5 min — UptimeRobot` |
| Vulnerabilità npm | `⚠️ npm audit: 2 HIGH, 1 CRITICAL — vedi issue #N` |
| Upgrade disponibili | `📦 Aggiornamenti npm disponibili — issue #N aperta` |
| Errore ZAP | `🛡️ OWASP ZAP: vulnerabilità HIGH trovata — deploy bloccato` |

**Setup bot Telegram:**
1. Cerca `@BotFather` su Telegram → `/newbot` → ottieni il token
2. Manda un messaggio al bot
3. Chiama `https://api.telegram.org/bot<TOKEN>/getUpdates` per ottenere il `chat_id`
4. Aggiungi entrambi come GitHub Secrets
