# Architettura — Pagamenti & Shop

## Principio di sicurezza fondamentale

**Nessun dato di pagamento tocca mai i nostri server o il nostro database.**

Il browser dell'utente viene reindirizzato a Stripe Checkout (dominio `checkout.stripe.com`). Stripe gestisce l'inserimento dei dati della carta, l'elaborazione e la memorizzazione. Noi riceviamo solo una notifica (webhook) che il pagamento è avvenuto, firmata crittograficamente da Stripe.

---

## Stripe

**Dashboard:** dashboard.stripe.com  
**Modalità:** Live per produzione, Test per staging  
**DPA GDPR:** firmato automaticamente con i termini di servizio Stripe  
**Certificazione:** PCI DSS Level 1

### Metodi di pagamento supportati

| Metodo | Disponibile | Note |
|--------|-------------|-------|
| Carta di credito/debito | ✓ | Visa, Mastercard, Amex |
| Apple Pay | ✓ | Safari su iPhone/Mac |
| Google Pay | ✓ | Chrome su Android |
| PayPal | ✓ | Da attivare nella dashboard |
| SEPA Direct Debit | ✓ | Per donazioni ricorrenti |
| Klarna | Opzionale | Attivabile in futuro |

### Commissioni

- Standard EU: **1.5% + €0.25** per transazione
- Nonprofit rate (su richiesta a Stripe): **~0.8% + €0.25**
- Donazioni con Stripe Climate: Stripe dona una percentuale alla rimozione di CO₂

### Prodotti configurati in Stripe

| Prodotto | Tipo | Note |
|----------|------|-------|
| Donazione one-off | Payment | Importo variabile scelto dall'utente |
| Donazione mensile | Subscription (Billing) | Addebito automatico mensile |
| Donazione annuale | Subscription (Billing) | Addebito automatico annuale |
| Evento a pagamento | Payment | Importo fisso per evento |
| Prodotti shop | Payment | Gestito da Snipcart |

### Flusso webhook

```
Stripe elabora pagamento
        ↓
POST https://[project].supabase.co/functions/v1/stripe-webhook
(con header Stripe-Signature)
        ↓
Edge Function verifica firma HMAC
        ↓
Se pagamento.succeeded:
  → aggiorna registrazione evento in Supabase
  → chiama PassKit per generare pass wallet
  → trigger Brevo per email di conferma con pass allegato
```

Il `STRIPE_WEBHOOK_SECRET` è configurato nella dashboard Supabase come environment variable della Edge Function, mai in GitHub.

---

## Snipcart (Fase 5 — Shop)

**Attivazione:** Anno 2, quando il catalogo prodotti artigianali è definito  
**Costo:** €20/mese (fino a 500 ordini/mese)  
**Integrazione:** 2 righe di JavaScript nel layout Astro

### Come funziona

Snipcart legge gli attributi `data-item-*` sugli elementi HTML del sito per capire quali prodotti sono disponibili. Non richiede un backend dedicato.

```html
<!-- Esempio card prodotto in Astro -->
<button
  class="snipcart-add-item"
  data-item-id="borsa-dipinta-001"
  data-item-price="25.00"
  data-item-url="/prodotti/borsa-dipinta-001"
  data-item-name="Borsa dipinta a mano"
  data-item-image="https://res.cloudinary.com/tenda/image/upload/borsa-001.jpg"
>
  Aggiungi al carrello
</button>
```

### Catalogo prodotti

I prodotti sono gestiti tramite Cloudinary + metadata:
- Foto del prodotto caricata su Cloudinary in `catalogo-shop/prodotti-attivi/`
- Metadata su Cloudinary: `nome`, `prezzo`, `disponibile`, `categoria`
- L'agente AI legge i metadata Cloudinary e genera le pagine prodotto Astro

### Aggiornare un prodotto

1. Carica la foto su Cloudinary con i metadata aggiornati
2. Push su GitHub → agente AI rigenera le schede prodotto → deploy automatico
3. Non serve modificare codice

---

## Donazioni ricorrenti

Le donazioni ricorrenti usano **Stripe Billing** (Subscriptions). L'utente sceglie un importo e una frequenza, viene reindirizzato a Stripe Checkout, inserisce la carta una volta sola. Stripe addebita automaticamente ogni mese/anno.

Per cancellare o modificare una donazione ricorrente, l'utente può:
1. Cliccare il link "gestisci donazione" nell'email di conferma (Stripe Customer Portal)
2. Contattare l'associazione che gestisce la cancellazione dalla dashboard Stripe

Il Stripe Customer Portal è configurabile dalla dashboard Stripe senza modifiche al codice.
