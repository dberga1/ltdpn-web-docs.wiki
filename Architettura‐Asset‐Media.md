# Architettura — Asset & Media

## Cloudinary — Digital Asset Manager

**Account:** [email account]  
**Dashboard:** cloudinary.com/console  
**Piano:** Free (25GB storage, 25GB bandwidth/mese)  
**Ottimizzazione automatica:** WebP per browser compatibili, JPEG fallback, lazy loading

---

## Struttura cartelle

```
tenda-padre-nostro/
│
├── foto-attivita/
│   ├── laboratorio-creativo/
│   ├── laboratorio-sartoria/
│   ├── orto-sociale/
│   ├── arteterapia/
│   └── laboratorio-musicale/
│
├── locandine/
│   ├── 2025/
│   └── 2026/
│
├── catalogo-shop/
│   ├── prodotti-attivi/        ← foto con metadata prodotto
│   └── archivio/               ← prodotti non più disponibili
│
├── eventi/                     ← immagini copertina eventi
│
├── documenti-pubblici/         ← brochure scaricabili, moduli
│
└── brand/
    ├── logo/
    ├── colori/
    └── font/
```

---

## Come caricare asset

### Upload manuale (per singoli file)
1. Apri dashboard Cloudinary → Media Library
2. Naviga nella cartella giusta
3. Drag & drop del file
4. Aggiungi tag e metadata se necessario

### Upload via script (per batch di foto)
```bash
node scripts/upload-images.js ./nuove-foto/ foto-attivita/laboratorio-creativo
```
Lo script ridimensiona automaticamente le foto DJI a max 2400px prima dell'upload, riducendo lo storage da ~8MB a ~600KB per foto.

### Metadata per prodotti shop

Per i prodotti del catalogo, aggiungi questi metadata su Cloudinary dopo l'upload:

| Metadata | Esempio | Obbligatorio |
|----------|---------|-------------|
| `nome_prodotto` | "Borsa dipinta a mano" | ✓ |
| `prezzo` | "25.00" | ✓ |
| `disponibile` | "true" / "false" | ✓ |
| `categoria` | "borse" / "pittura" / "sartoria" | ✓ |
| `descrizione_breve` | "Borsa in tela con decorazione natalizia" | |

L'agente AI legge questi metadata tramite Cloudinary API e genera automaticamente le pagine prodotto per Snipcart.

---

## URL degli asset

Cloudinary genera URL stabili con trasformazioni inline:

```
Base:      https://res.cloudinary.com/tenda/image/upload/
Originale: https://res.cloudinary.com/tenda/image/upload/foto-attivita/orto-001.jpg
Resize:    https://res.cloudinary.com/tenda/image/upload/w_800,f_auto/foto-attivita/orto-001.jpg
Thumbnail: https://res.cloudinary.com/tenda/image/upload/w_400,h_300,c_fill/foto-attivita/orto-001.jpg
```

Astro usa il componente `<Image>` per generare automaticamente i tag `srcset` ottimizzati.

---

## Google Maps JavaScript API

**Uso:** mappa sede associazione in pagina contatti, mappa location eventi  
**Tipo:** client-side puro, nessun backend  
**Costo:** gratuito fino a 28.000 caricamenti mappa/mese

**Configurazione sicurezza:**
La chiave API è pubblica (visibile nel codice HTML) ma è limitata nella Google Cloud Console a:
- Solo dominio `www.latendadelpadrenostro.it` e `staging.latendadelpadrenostro.it`
- Solo API `Maps JavaScript API`

In questo modo la chiave non può essere usata da altri siti.

---

## PassKit — Wallet Pass

**Attivazione:** Fase 4 (6-12 mesi)  
**Costo:** €20/mese (fino a 1.000 pass attivi)  
**Dashboard:** app.passkit.io

### Cosa fa

Genera pass digitali compatibili con Apple Wallet (`.pkpass`) e Google Wallet. L'utente registrato a un evento riceve via email un link per aggiungere il pass al proprio telefono. Se l'evento viene aggiornato (orario o luogo cambiati), il pass si aggiorna automaticamente sul telefono senza che l'utente faccia nulla.

### Informazioni nel pass

```
Tipo:     Biglietto evento
Nome:     [nome utente]
Evento:   [titolo evento]
Data:     [data e ora]
Luogo:    [location con link a Google Maps]
Codice:   [QR code univoco per check-in]
Logo:     logo La Tenda del Padre Nostro
```

### Flusso

```
Utente completa registrazione evento
        ↓
Supabase Edge Function chiama PassKit API
        ↓
PassKit genera pass e restituisce URL download
        ↓
Edge Function salva passkit_pass_id in registrazioni_eventi
        ↓
Brevo invia email conferma con pulsante "Aggiungi al wallet"
        ↓
Utente clicca → aggiunge al telefono
        ↓
Se evento cambia → PassKit aggiorna automaticamente il pass
```
