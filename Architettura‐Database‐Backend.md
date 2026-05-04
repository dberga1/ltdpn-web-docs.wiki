# Architettura — Database & Backend

## Supabase

**URL:** `https://[project-ref].supabase.co`  
**Region:** eu-central-1 (Francoforte, Germania — dati fisicamente in UE)  
**Piano attuale:** Free → Pro quando si attivano le Edge Functions in produzione  
**Dashboard:** app.supabase.com

---

## Schema database

### Tabella `consensi`
Registro immutabile di tutti i consensi. Non si cancellano righe, si aggiunge `timestamp_revoca`.

```sql
id                    UUID    PK
email                 TEXT    NOT NULL
tipo                  TEXT    -- 'newsletter' | 'eventi' | 'contatti' | 'donazioni'
stato                 TEXT    -- 'attivo' | 'revocato'
timestamp_consenso    TIMESTAMPTZ  DEFAULT NOW()
timestamp_revoca      TIMESTAMPTZ
ip_address            TEXT    -- per prova legale
fonte                 TEXT    -- 'form_homepage' | 'form_evento' | ecc.
versione_privacy      TEXT    -- '1.0', '1.1', ecc.
```

### Tabella `newsletter_iscritti`
```sql
id                    UUID    PK
email                 TEXT    UNIQUE NOT NULL
nome                  TEXT
consenso_id           UUID    FK → consensi
confermato            BOOLEAN DEFAULT FALSE   -- double opt-in
data_iscrizione       TIMESTAMPTZ DEFAULT NOW()
data_cancellazione    TIMESTAMPTZ
brevo_contact_id      TEXT    -- ID contatto su Brevo
```

### Tabella `eventi`
```sql
id                    UUID    PK
titolo                TEXT    NOT NULL
data_evento           TIMESTAMPTZ NOT NULL
posti_disponibili     INTEGER
descrizione           TEXT
location              TEXT
immagine_cloudinary   TEXT    -- URL Cloudinary
attivo                BOOLEAN DEFAULT TRUE
```

### Tabella `registrazioni_eventi`
```sql
id                          UUID    PK
evento_id                   UUID    FK → eventi
nome                        TEXT    NOT NULL
email                       TEXT    NOT NULL
telefono                    TEXT
note                        TEXT
consenso_id                 UUID    FK → consensi
data_registrazione          TIMESTAMPTZ DEFAULT NOW()
stato                       TEXT    -- 'confermata' | 'annullata' | 'lista_attesa'
stripe_payment_intent_id    TEXT    -- se evento a pagamento
passkit_pass_id             TEXT    -- ID pass wallet generato
data_cancellazione_programmata  TIMESTAMPTZ  -- retention: 12 mesi dopo evento
```

### Tabella `audit_log`
Solo INSERT, mai UPDATE o DELETE. Traccia ogni operazione sensibile.

```sql
id            UUID    PK
tabella       TEXT    NOT NULL
operazione    TEXT    -- 'INSERT' | 'UPDATE' | 'DELETE' | 'LOGIN'
record_id     UUID
timestamp     TIMESTAMPTZ DEFAULT NOW()
eseguito_da   TEXT    -- 'sistema' | 'operatore' | 'utente:[email]'
dettagli      JSONB
```

---

## Row Level Security (RLS)

RLS è attivo su tutte le tabelle. La `anon key` (pubblica, usata dal browser) può solo fare INSERT su form pubblici. La lettura dei dati richiede la `service_role key` (privata, solo in GitHub Secrets e Edge Functions).

```
Visitatore browser (anon key)
├── INSERT consensi ✓
├── INSERT newsletter_iscritti ✓
├── INSERT registrazioni_eventi ✓
├── SELECT qualsiasi tabella ✗
└── UPDATE / DELETE ✗

GitHub Actions / Edge Functions (service role)
└── Accesso completo ✓
```

---

## Supabase Auth

Usato per l'area riservata (fase 3+). Autenticazione tramite **email magic link**: l'utente inserisce l'email, riceve un link, clicca e accede. Nessuna password da gestire.

**Ruoli previsti:**
- `volontario` — accesso a calendario turni, documenti interni
- `famiglia` — accesso a aggiornamenti specifici del proprio ospite
- `operatore` — accesso completo (solo l'operatore del sito)

---

## Supabase Edge Functions

Le Edge Functions sono funzioni serverless che girano nell'infrastruttura Supabase (runtime Deno), non su Aruba. Hanno accesso alla `service_role key` e ai segreti configurati nella dashboard Supabase.

### `stripe-webhook`
Riceve eventi da Stripe dopo un pagamento. Verifica la firma HMAC prima di elaborare qualsiasi dato. Aggiorna `registrazioni_eventi`, chiama PassKit per generare il pass, trigger Brevo per email di conferma.

### `newsletter-confirm`
Viene chiamata da Brevo dopo il double opt-in. Aggiorna `confermato = true` nella tabella `newsletter_iscritti`.

### `gdpr-export`
Su richiesta dell'utente (diritto di accesso GDPR art. 15), genera un JSON con tutti i dati dell'utente e lo invia via email.

### `gdpr-delete`
Su richiesta dell'utente (diritto alla cancellazione GDPR art. 17), anonimizza i dati personali mantenendo i record aggregati per statistiche.

---

## Backup

Supabase Pro include backup automatici giornalieri con retention 7 giorni. Per retention più lunga, il workflow di manutenzione settimanale esporta un dump SQL in un artifact GitHub (retention 90 giorni).
