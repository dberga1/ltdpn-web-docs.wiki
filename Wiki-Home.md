# Wiki — La Tenda del Padre Nostro APS

Documentazione tecnica, funzionale e operativa del sito web associativo.
Aggiornata automaticamente dagli agenti AI ad ogni deploy.

---

## Architettura di sistema

| Documento | Contenuto |
|-----------|-----------|
| [Panoramica](Architettura-Panoramica) | Schema generale, componenti, costi, principi |
| [Sviluppo e CI/CD](Architettura-Sviluppo-CICD) | GitHub, GitHub Actions, Astro, agenti Claude |
| [Hosting](Architettura-Hosting) | Aruba, Cloudflare, configurazione .htaccess |
| [Database e Backend](Architettura-Database-Backend) | Supabase: DB, Auth, Edge Functions |
| [Pagamenti e Shop](Architettura-Pagamenti-Shop) | Stripe, Snipcart, donazioni ricorrenti |
| [Email e Newsletter](Architettura-Email-Newsletter) | Brevo, campagne, liste, agente newsletter |
| [Asset e Media](Architettura-Asset-Media) | Cloudinary DAM, struttura cartelle, Google Maps, PassKit |
| [Social Media](Architettura-Social-Media) | Buffer, agente AI, Instagram, Facebook, workflow approvazione |
| [Sicurezza](Architettura-Sicurezza) | OWASP ZAP, headers, Dependabot, Lighthouse CI |

---

## Prodotto

| Documento | Contenuto |
|-----------|-----------|
| [Requisiti Funzionali](Requisiti-Funzionali) | Cosa deve fare il sito, per chi, priorità |
| [Test Plan](Test-Plan) | Casi di test, copertura, risultati ultimi run |
| [GDPR e Privacy](GDPR-Privacy) | Trattamenti, consensi, retention, obblighi legali |
| [Roadmap](Roadmap) | Fasi di implementazione, timeline, dipendenze |

---

## Operatività

| Documento | Contenuto |
|-----------|-----------|
| [Runbook](../blob/main/docs/RUNBOOK.md) *(nel repo)* | Come aggiornare contenuti, fare rollback, risolvere problemi |
| [Changelog](../blob/main/docs/CHANGELOG.md) *(nel repo)* | Storico modifiche deployate |
| [Decisions](../blob/main/docs/DECISIONS.md) *(nel repo)* | Motivazioni scelte architetturali |

---

## Riferimento rapido

**Sito produzione:** `https://www.latendadelpadrenostro.it`  
**Sito staging:** `https://staging.latendadelpadrenostro.it`  
**Repository:** `github.com/[org]/tenda-padre-nostro-website`  
**Monitoring:** UptimeRobot status page  
**Deploy:** automatico su push a `main`, notifica Telegram  

**Contatti tecnici**  
Operatore unico — vedi dati in GitHub Secrets per accesso ai servizi.

---

*Documentazione generata e mantenuta con agenti Claude AI + revisione manuale dell'operatore.*
