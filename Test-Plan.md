# Test Plan

I test automatici girano su ogni PR e su ogni push ai branch `main` e `preview`.  
I file di test sono in `tests/` nel repository `ltdpn-web`.  
Questo documento viene aggiornato dall'agente AI quando vengono aggiunti nuovi test.

---

## Matrice di copertura

| ID Test | File | Requisito coperto | Tipo | Quando gira |
|---------|------|-------------------|------|-------------|
| T-01 | `homepage.spec.ts` | RF-01 | E2E | Ogni PR + push main |
| T-02 | `homepage.spec.ts` | RF-02 | E2E | Ogni PR + push main |
| T-03 | `galleria.spec.ts` | RF-03 | E2E | Ogni PR + push main |
| T-04 | `testimonianze.spec.ts` | RF-04 | E2E + Integrità | Ogni PR + push main |
| T-05 | `form-contatto.spec.ts` | RF-05 | E2E | Ogni PR + push main |
| T-06 | `accessibility.spec.ts` | RF-06 | Lighthouse CI | Ogni PR + push main |
| T-07 | `accessibility.spec.ts` | RF-07 | Lighthouse CI | Ogni PR + push main |
| T-08 | `seo.spec.ts` | RF-08 | html-validate | Ogni PR + push main |
| T-09 | `newsletter.spec.ts` | RF-09 | E2E | Ogni PR + push main |
| T-10 | `html-validate` | RF-T1..T5 | Validazione HTML | Ogni PR + push main |

---

## Gate automatici (bloccanti)

Questi controlli bloccano il deploy se falliscono. Non si può andare in produzione finché non passano tutti.

| Gate | Strumento | Soglia | Blocca |
|------|-----------|--------|--------|
| Vulnerabilità dipendenze | npm audit | Critical | Build |
| Validazione HTML | html-validate | 0 errori | Test job |
| Performance | Lighthouse CI | ≥ 90 | Test job |
| Accessibilità | Lighthouse CI | ≥ 90 | Test job |
| SEO | Lighthouse CI | ≥ 90 | Test job |
| Test E2E | Playwright | 0 fallimenti | Test job |
| Scan sicurezza | OWASP ZAP | 0 HIGH/CRITICAL | Security job |
| Link interni rotti | link-checker | 0 errori | Test job (non blocca su 404 esterni) |

---

## Test E2E — Playwright

I test girano sull'URL staging (`https://staging.latendadelpadrenostro.it`) dopo ogni deploy staging e prima del deploy produzione.

### T-01 · Homepage — contenuto principale
```
Verifica che siano presenti:
- Titolo principale (h1)
- Sezione mission con testo non vuoto
- Almeno un link call-to-action
- Logo associazione
```

### T-02 · Homepage — sezione chi siamo
```
Verifica che siano presenti:
- Sezione "Chi siamo" con testo > 100 caratteri
- Almeno un'immagine con attributo alt non vuoto
```

### T-03 · Galleria foto attività
```
Verifica che siano presenti:
- Almeno 3 immagini nella galleria
- Ogni immagine ha attributo alt non vuoto
- Ogni immagine ha attributo loading="lazy"
```

### T-04 · Integrità testimonianze (test critico)
```
Legge le citazioni originali da src/content/source/testimonianze.txt
Per ogni citazione verifica che il testo appaia ESATTO sul sito
pubblicato — nessuna parola modificata, aggiunta o rimossa.
Fallisce se anche una sola testimonianza è stata alterata dall'agente AI.
```

### T-05 · Form contatti
```
Compila il form con dati di test
Invia
Verifica risposta HTTP 200
Verifica messaggio di conferma visibile
```

### T-06 · Newsletter form
```
Inserisce email di test
Clicca iscrizione
Verifica messaggio "Controlla la tua email per confermare"
Verifica che NON appaia messaggio di errore
```

### T-07 · Navigazione
```
Per ogni link nel menu principale:
- Clicca il link
- Verifica HTTP 200
- Verifica che la pagina abbia un h1
- Verifica che il titolo della tab sia non vuoto
```

---

## Test accessibilità — Lighthouse CI

Configurato in `.lighthouserc.js` nel repository. Soglie minime:

```javascript
module.exports = {
  ci: {
    assert: {
      assertions: {
        'categories:performance':    ['error', { minScore: 0.9 }],
        'categories:accessibility':  ['error', { minScore: 0.9 }],
        'categories:seo':            ['error', { minScore: 0.9 }],
        'categories:best-practices': ['warn',  { minScore: 0.9 }],
      },
    },
  },
};
```

---

## Test sicurezza — OWASP ZAP

Scansione baseline passiva sull'URL staging. Non esegue attacchi attivi.  
Controlla: header di sicurezza mancanti, form senza CSRF protection, informazioni di versione esposte, cookie senza flag Secure/HttpOnly, mixed content HTTP/HTTPS.

Report HTML salvato come artifact GitHub per 30 giorni dopo ogni run.

---

## Come aggiungere un nuovo test

1. Crea il file `tests/nome-funzionalita.spec.ts`
2. Aggiungi una riga nella matrice di copertura qui sopra con il nuovo ID test
3. Collega il test al requisito funzionale corrispondente in `Requisiti-Funzionali`
4. Commit → il test entra automaticamente nel pipeline al prossimo push

---

## Stato ultimo run

*Aggiornato automaticamente dall'agente documentazione dopo ogni deploy.*

| Data | Branch | Esito | Note |
|------|--------|-------|------|
| — | — | — | Nessun deploy ancora eseguito |
