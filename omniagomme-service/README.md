# Omniagomme Service — Sito web

Sito statico (HTML/CSS/JS puro, nessuna dipendenza da build tool) per Omniagomme Service, gommista nel quartiere Nomentano a Roma.

## Struttura

```
omniagomme-service/
├── index.html         Home
├── chi-siamo.html      Storia e valori
├── servizi.html         Tutti i servizi
├── galleria.html        Galleria foto
├── recensioni.html       Recensioni Google
├── dove-siamo.html       Mappa, orari, indicazioni
├── contatti.html          Form di contatto + FAQ
└── assets/
    ├── css/style.css
    └── js/main.js
```

## Anteprima locale

```
cd omniagomme-service
python3 -m http.server 8000
```
Poi apri `http://localhost:8000`.

## Da fare prima della pubblicazione

- **Foto reali**: tutte le sezioni con etichetta "📷" (Home, Chi siamo, Galleria) sono segnaposto grafici. Vanno sostituite con fotografie reali dell'officina (facciata, interni, lavorazioni, team).
- **Facebook**: nel footer il link Facebook punta a `#` — va aggiornato con l'URL della pagina reale.
- **Form contatti** (`contatti.html`): al momento mostra un messaggio di conferma lato client ma non invia realmente il messaggio. Va collegato a un servizio email (es. un endpoint serverless, oppure un servizio come Formspree) o a un backend.
- **Recensioni**: le citazioni mostrate sono esempi rappresentativi del sentiment reale (4,7/5, 107 recensioni Google). Prima della pubblicazione, verificare di avere il permesso di citare recensioni reali con nome del recensore, oppure mantenerle come indicato ("Cliente Google").

## Dati di contatto usati nel sito

- Telefono: 06 44237126
- Indirizzo: Viale delle Province 158-158/a, 00162 Roma
- Orari: Lun–Ven 8:30–13:00 / 15:00–18:45, Sab 8:30–12:00, Dom chiuso
- Instagram: @omniagomme_service
