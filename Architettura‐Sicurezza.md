# Architettura — Sicurezza

## Principi fondamentali

1. **Zero trust sul browser**: il browser dell'utente non ha mai accesso in lettura ai dati. Solo INSERT su form pubblici, protetti da RLS Supabase.
2. **Nessun dato sensibile nel codice**: API key, token e password solo in GitHub Secrets o Supabase environment variables. Mai in `.env` committati, mai in file JS.
3. **Superficie di attacco minima**: sito statico = nessun runtime PHP/Node/Python su Aruba = nessuna vulnerabilità server-side classica (SQL injection, RCE, path traversal).
4. **Defense in depth**: più livelli di protezione indipendenti. Se uno fallisce, gli altri reggono.
5. **Nessun dato di pagamento nostro**: Stripe è il processor, PCI DSS è problema loro.

---

## Gate di sicurezza nel pipeline

Ogni gate è bloccante: se fallisce, il deploy non arriva in produzione.

### Gate 1 — npm audit (nel job build)
```yaml
- run: npm audit --audit-level=critical
```
Blocca se ci sono vulnerabilità critiche nelle dipendenze. Report salvato come artifact.

### Gate 2 — Secret scanning (GitHub)
Attivo automaticamente su tutti i push. Blocca se rileva pattern che assomigliano ad API key, token JWT, password, chiavi private nel codice committato.

### Gate 3 — Lighthouse CI (nel job test)
```
Performance    ≥ 90
Accessibility  ≥ 90
SEO            ≥ 90
```
Blocca merge PR se sotto soglia. Report dettagliato in commento.

### Gate 4 — html-validate (nel job test)
Valida struttura HTML5, attributi `aria-*`, gerarchia heading. Zero errori obbligatorio.

### Gate 5 — OWASP ZAP baseline (nel job security)
Scansione passiva sull'URL staging. Blocca deploy produzione se rileva vulnerabilità HIGH o CRITICAL. Report HTML salvato come artifact per 30 giorni.

---

## HTTP Security Headers

Configurati in `.htaccess` su Aruba. Verificati automaticamente dopo ogni deploy dal workflow di manutenzione.

```apache
Header set X-Frame-Options "SAMEORIGIN"
Header set X-Content-Type-Options "nosniff"
Header set Referrer-Policy "strict-origin-when-cross-origin"
Header set Permissions-Policy "geolocation=(), microphone=(), camera=()"
Header set Strict-Transport-Security "max-age=31536000; includeSubDomains"
Header set Content-Security-Policy "default-src 'self'; ..."
```

Il CSP (Content Security Policy) deve essere aggiornato ogni volta che si aggiunge un nuovo servizio esterno (Snipcart, Google Maps, ecc.). La versione aggiornata è nel file `.htaccess` del repository.

---

## Verifica webhook Stripe

Il webhook Stripe deve essere verificato crittograficamente. Senza verifica, chiunque potrebbe POST a quell'URL e simulare pagamenti avvenuti.

```typescript
// Supabase Edge Function — stripe-webhook
const signature = req.headers.get('stripe-signature')

try {
  const event = await stripe.webhooks.constructEventAsync(
    await req.text(),
    signature,
    Deno.env.get('STRIPE_WEBHOOK_SECRET') // secret da Stripe Dashboard
  )
  // Solo qui, dopo la verifica, elabora l'evento
} catch (err) {
  return new Response('Firma non valida', { status: 400 })
}
```

---

## Dipendenze — Dependabot + manutenzione settimanale

### Dependabot (automatico)
- PR automatica su ogni vulnerability advisory per le dipendenze npm
- Auto-merge se: solo patch version bump + tutti i test verdi
- Non fa auto-merge su minor o major: richiede revisione manuale

### Scan settimanale (cron lunedì 08:00)
- Controlla pacchetti outdated con `npm outdated`
- Apre issue GitHub con lista aggiornamenti disponibili
- Esegue `npm audit` e invia alert Telegram se HIGH/CRITICAL

---

## Monitoring sicurezza

| Strumento | Frequenza | Alert |
|-----------|-----------|-------|
| UptimeRobot | ogni 5 min | Email + Telegram se sito down |
| OWASP ZAP | ogni deploy | Blocca deploy + artifact report |
| npm audit | ogni deploy + settimanale | Blocca build (critical) o issue (high) |
| Security headers check | ogni deploy | Report in log Actions |
| Secret scanning GitHub | ogni push | Blocca push |

---

## Cosa fare in caso di incidente

### Sito down
1. Controlla UptimeRobot per capire da quando
2. Verifica status Aruba su status.aruba.it
3. Se problema di deploy: esegui rollback dal workflow GitHub Actions (`workflow_dispatch` → job `rollback`)
4. Se problema Aruba: contatta supporto Aruba con ticket

### API key compromessa
1. Revoca immediatamente la chiave sul servizio (Anthropic, Brevo, ecc.)
2. Genera nuova chiave
3. Aggiorna GitHub Secret
4. Esegui `workflow_dispatch` per rideplovare con nuova chiave
5. Verifica audit log Supabase per accessi anomali

### Vulnerabilità critica rilevata da ZAP
1. Il deploy è già bloccato
2. Leggi il report artifact in GitHub Actions
3. Identifica la causa (header mancante, endpoint esposto, ecc.)
4. Fix nel codice o `.htaccess`
5. Push → nuovo pipeline → nuovo scan

### Data breach (GDPR art. 33)
1. Identifica i dati coinvolti dall'audit log Supabase
2. Valuta la gravità e i rischi per gli interessati
3. **Entro 72 ore**: notifica al Garante Privacy su garanteprivacy.it
4. Se rischio elevato: notifica anche agli utenti interessati (art. 34)
5. Documenta tutto in `docs/SECURITY.md`
