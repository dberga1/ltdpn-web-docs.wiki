# GDPR & Privacy

> ⚠️ Questo documento non costituisce consulenza legale. Le bozze dei documenti legali devono essere revisionate da un consulente privacy o avvocato specializzato prima della pubblicazione.

---

## Quadro normativo applicabile

- **GDPR** — Regolamento UE 2016/679
- **D.Lgs. 196/2003** (Codice Privacy italiano) modificato dal D.Lgs. 101/2018
- **Linee guida Garante della Privacy italiano**
- **Art. 9 GDPR** — dati sensibili: l'associazione tratta indirettamente dati di persone con disabilità (ospiti e famiglie), categoria che richiede protezioni rafforzate

---

## Registro dei trattamenti (art. 30 GDPR)

Obbligatorio per legge. Va aggiornato quando si aggiunge un nuovo trattamento.

| Trattamento | Base giuridica | Dati trattati | Conservazione | Responsabile |
|-------------|---------------|---------------|---------------|--------------|
| Newsletter | Consenso (art. 6.1.a) | Email, nome | Fino a disiscrizione | Titolare |
| Registrazione eventi | Contratto (art. 6.1.b) | Nome, email, telefono | 12 mesi dopo evento | Titolare |
| Donazioni | Obbligo legale (art. 6.1.c) + Contratto | Nome, email, importo | 10 anni (obblighi fiscali) | Titolare |
| Form contatti | Interesse legittimo (art. 6.1.f) | Nome, email, messaggio | 12 mesi | Titolare |
| Fatturazione shop | Obbligo legale (art. 6.1.c) | Dati fiscali, indirizzo | 10 anni | Titolare |
| Area riservata | Contratto (art. 6.1.b) | Email, ruolo | Durata rapporto | Titolare |
| Audit log | Interesse legittimo (art. 6.1.f) | Operazioni su dati | 24 mesi | Titolare |

---

## Consensi e double opt-in

Ogni trattamento ha un consenso separato. Il consenso deve essere:
- **Specifico**: un checkbox per tipo, non uno solo per tutto
- **Informato**: link alla privacy policy al momento dell'iscrizione
- **Documentato**: timestamp, IP, versione privacy policy salvati in Supabase

Il **double opt-in** è obbligatorio per la newsletter: l'iscrizione non è valida finché l'utente non clicca il link di conferma ricevuto via email (gestito automaticamente da Brevo).

---

## Diritti degli interessati

| Diritto | Art. GDPR | Come si esercita | Come lo gestiamo |
|---------|-----------|-----------------|-----------------|
| Accesso | art. 15 | Email a [privacy@...] | Supabase Edge Function `gdpr-export` genera JSON completo entro 30gg |
| Rettifica | art. 16 | Email a [privacy@...] | Aggiornamento manuale in Supabase dashboard |
| Cancellazione | art. 17 | Email o form sul sito | Edge Function `gdpr-delete` anonimizza entro 30gg |
| Portabilità | art. 20 | Email a [privacy@...] | Export JSON da Edge Function `gdpr-export` |
| Opposizione | art. 21 | Link unsubscribe email | Gestito automaticamente da Brevo |
| Revoca consenso | art. 7.3 | Link unsubscribe o email | Aggiornamento `consensi.stato = 'revocato'` + timestamp |

---

## Retention policy (conservazione dati)

I dati non possono essere conservati indefinitamente. Il workflow `maintenance.yml` esegue la pulizia ogni lunedì.

| Dato | Retention | Azione alla scadenza |
|------|-----------|---------------------|
| Iscritti newsletter non confermati | 30 giorni | Cancellazione |
| Iscritti newsletter disiscritti | 12 mesi | Anonimizzazione email |
| Registrazioni eventi passati | 12 mesi dall'evento | Anonimizzazione dati personali |
| Messaggi form contatti | 12 mesi | Cancellazione |
| Dati fiscali (donazioni, shop) | 10 anni | Conservazione obbligatoria per legge |
| Audit log | 24 mesi | Cancellazione |
| Consensi (record) | Mai | Conservazione permanente (prova legale) |

---

## Data Processing Agreements (DPA)

I fornitori che trattano dati personali per nostro conto devono aver firmato un DPA.

| Fornitore | DPA | Sede dati | Note |
|-----------|-----|-----------|------|
| Supabase | Incluso nei termini | Francoforte, DE | Da firmare nella dashboard |
| Brevo | Incluso nei termini | Francia, UE | Automatico |
| Stripe | Incluso nei termini | UE | Automatico |
| Cloudinary | Disponibile su richiesta | UE con accordo | Richiede firma |
| PassKit | Da verificare | Da verificare | Prima di attivare |
| Google (Maps) | Incluso nei termini | UE con SCCs | Automatico |

---

## Documenti legali da pubblicare sul sito

### Privacy Policy
Deve descrivere: chi siamo (titolare), cosa raccogliamo, perché, per quanto, con chi condividiamo, diritti degli interessati, come esercitarli.

**Pubblicata su:** `/privacy` nel sito Astro  
**Versione corrente:** 1.0  
**Ultima revisione:** [data]

### Cookie Policy
Descrive i cookie tecnici (necessari) e eventuali cookie di terze parti (Google Maps, eventuali analytics). Se usi solo cookie tecnici, non serve il banner consenso.

**Pubblicata su:** `/cookie-policy` nel sito Astro

### Informativa iscrizione newsletter
Testo breve sotto il form di iscrizione con link alla privacy policy completa.

---

## Cookie e banner

Il sito usa solo cookie **strettamente tecnici** (sessione Supabase Auth per area riservata). Non usa cookie di profilazione o analytics che richiedono consenso.

Google Maps carica cookie di terze parti. Per essere compliant, inserire nel banner cookie la possibilità di bloccare la mappa finché l'utente non acconsente.

Se in futuro si aggiunge uno strumento di analytics (es. Plausible, che è privacy-first e non richiede cookie), aggiornare la cookie policy di conseguenza.

---

## Data breach — procedura

In caso di violazione dei dati personali (accesso non autorizzato, perdita, distruzione):

1. **Valuta immediatamente** il rischio per gli interessati
2. **Entro 72 ore** dalla scoperta: notifica al Garante Privacy su garanteprivacy.it → sezione "Notifica di una violazione dei dati personali"
3. **Se rischio elevato per gli interessati**: notifica anche alle persone coinvolte (art. 34 GDPR) senza ingiustificato ritardo
4. **Documenta tutto**: cosa è successo, quando, quanti dati, misure adottate → `docs/SECURITY.md`

**Contatto Garante Privacy:** garanteprivacy.it | +39 06 696771
