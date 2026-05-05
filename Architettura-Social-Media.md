# Architettura — Social Media

## Principio operativo

L'automazione social segue il modello **human-in-the-loop**: l'agente AI prepara tutto, l'operatore approva con un click dall'app Buffer sul telefono. L'intervento umano è 2-3 minuti a post invece di 20-30.

Non si automatizza mai la pubblicazione diretta senza revisione. Per un'associazione che lavora con persone fragili, il controllo umano sul tono e sul contesto è non negoziabile.

---

## Stack

| Componente | Ruolo | Costo |
|------------|-------|-------|
| Buffer Free | Scheduling Instagram + Facebook Page | €0 |
| Agente Social (Claude API) | Genera bozze post ottimizzate per piattaforma | ~€0.50/mese |
| Cloudinary | Fornisce immagini per i post | già presente |
| GitHub Actions | Orchestra il workflow di generazione | già presente |
| Telegram Bot | Notifica operatore quando bozza è pronta | già presente |

---

## Account social da creare

- **Facebook Page**: pagina pubblica dell'associazione (non profilo personale)
- **Instagram Business**: account business collegato alla Facebook Page
- I due account si collegano tramite **Meta Business Suite** (gratuito)
- Buffer si collega ad entrambi tramite OAuth

---

## Workflow automatizzato

```
Trigger (vedi tipi sotto)
        ↓
GitHub Actions avvia social-agent.js
        ↓
Agente Claude legge input (evento / foto / tema)
Genera caption Instagram + caption Facebook
+ suggerisce immagine da Cloudinary
+ suggerisce orario di pubblicazione
        ↓
GitHub Actions carica su Buffer come BOZZA
(non pubblica — solo bozza in coda approvazione)
        ↓
Notifica Telegram:
"📱 Bozza social pronta — approva su Buffer"
        ↓
Operatore apre app Buffer → legge → modifica se necessario → Approva
        ↓
Buffer pubblica all'orario suggerito
su Instagram e Facebook simultaneamente
```

---

## Tipi di trigger

### 1 — Automatico su nuovo evento
Quando viene pubblicato un nuovo evento sul sito (aggiunta in tabella `eventi` Supabase), una Supabase Edge Function chiama il workflow GitHub Actions. L'agente genera il post di annuncio evento con data, luogo e link alla pagina di registrazione.

### 2 — Cron settimanale (lunedì 09:00)
Il workflow `maintenance.yml` include un job social che:
- Legge le attività della settimana precedente dal sito
- Sceglie la foto più recente dalla cartella `foto-attivita/` su Cloudinary
- Genera un post di recap settimanale in tono caldo e narrativo

### 3 — Manuale via workflow_dispatch
L'operatore lancia il workflow da GitHub con parametri:
```
tema: "laboratorio sartoria"
foto: "sartoria-dic-2026-001"
tipo: "attività" | "evento" | "donazione" | "ringraziamento"
```

---

## Script agente social

File: `scripts/agents/social-agent.js`

L'agente riceve il contesto e genera JSON con i post ottimizzati per ogni piattaforma:

```javascript
// Output atteso dall'agente
{
  "instagram": {
    "caption": "Testo max 2200 caratteri, emojis, hashtag in fondo.\n\n#hashtag1 #hashtag2",
    "hashtags": ["latendadelpadrenostro", "inclusionesociale", "collieuganei"],
    "immagine_cloudinary_id": "foto-attivita/laboratorio/nome-file",
    "orario_suggerito": "18:30",
    "giorno_suggerito": "giovedì"
  },
  "facebook": {
    "caption": "Testo più lungo e narrativo, con contesto, senza hashtag eccessivi.",
    "immagine_cloudinary_id": "foto-attivita/laboratorio/nome-file",
    "orario_suggerito": "10:00",
    "giorno_suggerito": "giovedì",
    "link_cta": "https://www.latendadelpadrenostro.it/eventi"
  }
}
```

### Regole dell'agente (nel system prompt)

- Tono: caldo, autentico, inclusivo — mai patinato o promozionale
- Non nominare mai persone specifiche tra gli ospiti senza consenso esplicito
- Non pubblicare mai foto che mostrino volti riconoscibili degli ospiti
- Le testimonianze vanno citate solo se già pubblicate sul sito
- Instagram: max 5-7 hashtag pertinenti, non spam
- Facebook: testo narrativo, invito all'azione finale con link al sito
- Evitare linguaggio pietistico o che victimize le persone con disabilità

---

## Formati post per tipo di contenuto

| Tipo | Instagram | Facebook |
|------|-----------|----------|
| Annuncio evento | Foto locandina + data + "Link in bio" | Testo completo + link diretto |
| Recap attività | Foto laboratorio + emozione del momento | Storia narrativa dell'attività |
| Raccolta fondi | Immagine impatto + cifra obiettivo | Spiegazione progetto + link donazione |
| Ringraziamento volontari | Foto attività (no volti) + parole calde | Post più lungo con storia del volontario |
| Prodotto shop | Foto prodotto Cloudinary + prezzo | Descrizione + link shop |
| Asta benefica | Foto manufatto + prezzo base + scadenza | Link piattaforma asta + storia oggetto |

---

## Cosa NON automatizzare

- **Risposte ai commenti**: richiedono presenza umana, empatia, contesto. 10 minuti al giorno di risposta manuale.
- **Stories Instagram**: contenuto effimero e spontaneo, non si automatizza bene.
- **Post in situazioni di crisi o comunicazioni sensibili**: sempre manuale.
- **Tag di persone o organizzazioni**: sempre manuale per evitare errori.

---

## Privacy e consenso immagini

Prima di usare qualsiasi foto nei post social:

- Le foto dei **laboratori senza volti riconoscibili** sono utilizzabili liberamente
- Le foto con **volti riconoscibili** di ospiti o familiari richiedono consenso scritto specifico per i social (diverso dal consenso per il sito web)
- Le foto dei **volontari** richiedono consenso — generalmente disponibile ma da verificare
- Cloudinary: creare una cartella separata `social-approved/` con solo le foto già approvate per l'uso sui social

---

## Buffer — configurazione

1. Crea account su buffer.com con email associazione
2. Connetti Instagram Business: Buffer → Add Channel → Instagram
3. Connetti Facebook Page: Buffer → Add Channel → Facebook Page
4. Imposta orari ottimali di pubblicazione nel calendario Buffer:
   - Instagram: martedì e giovedì ore 18:30
   - Facebook: lunedì e mercoledì ore 10:00
5. Aggiungi `BUFFER_ACCESS_TOKEN` nei GitHub Secrets
   (ottenibile da Buffer → Settings → API)

---

## Aggiornamento costi mensili

```
Buffer Free                    €0
Agente Claude (social)         +€0.50/mese stimato
────────────────────────────────────────────
Totale aggiunto all'architettura: €0.50/mese
```

Il piano Buffer Essentials (€6/mese per canale = €12/mese per Instagram + Facebook) si valuta quando serve: analytics avanzate, più di 10 post in coda simultaneamente, o accesso alle statistiche di engagement per ottimizzare gli orari.
