# Architettura — Hosting

## Aruba Shared Hosting

**Pannello:** admin.aruba.it  
**Piano:** Base (sufficiente per tutta l'architettura — nessun upgrade necessario)  
**SSL:** Certificato incluso nel piano, rinnovo automatico  
**FTP/SFTP:** Credenziali in GitHub Secrets  
**PHP/Node.js:** Non richiesti — il sito è completamente statico

---

## Struttura cartelle su Aruba

```
public_html/
├── index.html              ← homepage
├── .htaccess               ← configurazione Apache (vedi sotto)
├── _astro/                 ← asset Astro (CSS, JS con hash nel nome)
├── chi-siamo/
│   └── index.html
├── attivita/
│   └── index.html
├── eventi/
│   └── index.html
├── sostienici/
│   └── index.html
├── contatti/
│   └── index.html
├── privacy/
│   └── index.html
├── cookie-policy/
│   └── index.html
├── 404.html
└── staging/                ← ambiente di staging (sottodominio separato)
    └── [stessa struttura]
```

---

## Sottodominio staging

Creato dal pannello Aruba → Gestione domini → Sottodomini → Aggiungi `staging`.  
Aruba associa automaticamente il sottodominio alla cartella `public_html/staging/`.

**URL produzione:** `https://www.latendadelpadrenostro.it`  
**URL staging:** `https://staging.latendadelpadrenostro.it`

I test automatici (Playwright, Lighthouse, OWASP ZAP) girano sempre sull'URL staging prima che il deploy arrivi in produzione.

---

## Configurazione .htaccess

Il file `.htaccess` è la configurazione Apache che gestisce URL, sicurezza e cache. Va nella root di `public_html/` e non va mai cancellato.

```apache
# ── URL e routing ──────────────────────────────────────────────

RewriteEngine On

# Forza HTTPS
RewriteCond %{HTTPS} off
RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# Rimuovi trailing slash (tranne root)
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_URI} (.+)/$
RewriteRule ^ %1 [R=301,L]

# Gestisci URL senza estensione .html
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME}.html -f
RewriteRule ^(.+)$ $1.html [L]

# Pagina 404 personalizzata
ErrorDocument 404 /404.html

# ── Sicurezza ──────────────────────────────────────────────────

# Nasconde file sensibili
<FilesMatch "^\.">
  Order allow,deny
  Deny from all
</FilesMatch>

# Security headers
<IfModule mod_headers.c>
  Header set X-Frame-Options "SAMEORIGIN"
  Header set X-Content-Type-Options "nosniff"
  Header set Referrer-Policy "strict-origin-when-cross-origin"
  Header set Permissions-Policy "geolocation=(), microphone=(), camera=()"
  Header set Strict-Transport-Security "max-age=31536000; includeSubDomains"
</IfModule>

# ── Cache ──────────────────────────────────────────────────────

# Cache aggressiva per asset statici
# (Astro genera nomi con hash: _astro/file.abc123.css)
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/webp          "access plus 1 year"
  ExpiresByType image/jpeg          "access plus 1 year"
  ExpiresByType image/png           "access plus 1 year"
  ExpiresByType text/css            "access plus 1 year"
  ExpiresByType application/javascript "access plus 1 year"
  ExpiresByType image/svg+xml       "access plus 1 year"
  ExpiresByType font/woff2          "access plus 1 year"
  # HTML: nessuna cache (deve sempre essere aggiornato)
  ExpiresByType text/html           "access plus 0 seconds"
</IfModule>
```

**Nota Content Security Policy:** il CSP non è in questo file perché dipende dai servizi attivi (Snipcart, Google Maps, Supabase, ecc.). Va aggiunto e aggiornato nella sezione security headers man mano che si aggiungono servizi. La versione aggiornata è sempre nel file `.htaccess` del repository `ltdpn-web`.

---

## Cloudflare (opzionale)

Cloudflare si può aggiungere davanti ad Aruba senza cambiare nulla sul server. Si cambia solo il DNS: invece di puntare direttamente ad Aruba, i nameserver puntano a Cloudflare che fa da proxy.

**Vantaggi:**
- CDN globale: il sito si carica più veloce per visitatori lontani dall'Italia
- Protezione DDoS automatica
- WAF (Web Application Firewall) base incluso nel piano free
- Analytics visite senza cookie (GDPR friendly)

**Come attivare:**
1. Crea account su cloudflare.com
2. Aggiungi il dominio → Cloudflare scansiona i DNS esistenti
3. Aggiorna i nameserver nel pannello Aruba con quelli Cloudflare
4. Attendi 24-48h per la propagazione DNS

**Costo:** Piano free sufficiente per questo caso d'uso.

---

## Deploy via FTP

Il deploy avviene tramite GitHub Actions con `FTP-Deploy-Action`. Il workflow carica solo i file modificati (diff deployment), non ricopia tutto ad ogni deploy.

**Credenziali FTP in GitHub Secrets:**

| Secret | Dove trovarlo |
|--------|---------------|
| `ARUBA_FTP_HOST` | Pannello Aruba → Hosting → FTP |
| `ARUBA_FTP_USER` | Pannello Aruba → Hosting → FTP |
| `ARUBA_FTP_PASSWORD` | Pannello Aruba → Hosting → FTP |

**Rollback manuale:**
In caso di deploy errato, da GitHub Actions → workflow `deploy.yml` → clicca sul run precedente riuscito → **Re-run jobs**. Questo ricarica via FTP la versione precedente.
