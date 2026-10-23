# chemediaho
 
app web per consultare i voti dal registro ClasseViva (Spaggiari) con un'interfaccia minimale e funzionalità di analisi locale.
 
---
 
## stack dell'app
 
Vanilla JS + CSS custom properties. Funziona come sito statico.
 
Il backend è un [Cloudflare Worker](https://github.com/open-viva/endpoints/blob/main/worker/worker.js) separato (`WORKER_BASE`) che fa da proxy CORS verso le API ClasseViva, gestisce il login e i cookie di sessione.
 
---
 
## configurazione e deploy
 
### variabili d'ambiente
 
| Variabile | Descrizione |
|---|---|
| `WORKER_BASE` | URL base del Cloudflare Worker proxy (es. `https://mio-worker.example.workers.dev/v3`) |
 
### deploy su Vercel
 
1. Crea il progetto su Vercel e collega il repo
2. Vai su **Settings → Environment Variables** e aggiungi `WORKER_BASE`
3. Vercel eseguirà `node build.js` prima del deploy — il placeholder `__WORKER_BASE__` in `app.js` viene sostituito con il valore dell'env var
4. Nessun `npm install` necessario (`installCommand` è vuoto in `vercel.json`)
### Sviluppo locale
 
```bash
WORKER_BASE=https://tuo-worker.example.workers.dev/v3 node build.js
# poi apri index.html nel browser o usa un server statico qualsiasi
npx serve .
```
 
---
 
## struttura file
 
```
├── index.html       # struttura HTML, overlay modale, topbar
├── app.js           # tutta la logica (fetch, rendering, chart, UI)
├── style.css        # design system, layout, componenti
├── build.js         # script build — sostituisce __WORKER_BASE__
├── vercel.json      # config deploy Vercel
└── sw.js            # service worker (opzionale, per PWA offline)
```
 
---
 
## architettura app.js
 
### stato globale
 
```js
const state = {
  cookies:   null,   // { PHPSESSID, webidentity, webrole }
  studentId: null,
  gradesAvr: null,   // struttura calcolata da calcAvr()
}
```
 
La sessione viene persistita in `sessionStorage` (non `localStorage`) — si azzera alla chiusura del tab.
 
### flusso principale
 
```
login()
  - POST /login sul Worker
  - salva cookies + studentId in state e sessionStorage
 
loadAndRender()
  - fetchGrades()         — GET /rest/w1/students/:id/grades:year
  - calcAvr(grades)       — aggrega per periodo e materia
  - renderGrades(avr)     — costruisce il DOM della lista voti
  - showView("view-grades")
```
 
### calcAvr - logica di media
 
I voti con `componentDesc` (es. scritto/orale nello stesso giorno) vengono raggruppati per data e mediati tra loro prima di entrare nella media di materia. Voti con `noAverage: true` vengono esclusi.
 
```
effectiveGrades(grades) → [standalone..., mean(grouped)...]
```
 
La struttura restituita:
 
```js
{
  "1": {                        // periodo
    "Matematica": {
      avr: 7.25,
      grades: [{ decimalValue, displayValue, evtDate, ... }]
    },
    _periodAvr: 7.10
  },
  _allAvr: 7.05
}
```
 
### buildChart(container, grades)
 
Genera SVG inline (viewBox `300×110`) con:
- Griglia orizzontale per ogni voto intero nell'intervallo, con la linea del 6 evidenziata
- Path curvo (cubic bezier) con area in gradiente
- Dot colorati per voto (verde/giallo/rosso/blu)
- Hit area invisibile `r="12"` per ogni dot — gestisce hover su desktop e tap sticky su mobile
Colore della linea determinato dalla media: `≥ 6.5` verde, `≥ 5.5` giallo, altrimenti rosso.
 
### tooltip mobile
 
Su touch il tooltip rimane aperto al primo tap e si chiude al secondo tap sullo stesso dot, oppure toccando fuori dal container. Su desktop usa mouseenter/mouseleave standard.
 
### smart bar (desktop ≥ 640px)
 
Sotto l'header della materia, grafico e pannelli simulatore/previsione si affiancano in una flex row: grafico al 44%, i due pannelli a destra in colonna. Su mobile torna a layout verticale.
 
### simulatore voto (obiettivo)
 
Dato `target` e `numGrades`, calcola il voto medio necessario per raggiungere il target:
 
```
needed = (target × (currentCount + numGrades) − currentAvr × currentCount) / numGrades
```
 
### Previsione media
 
Prende una lista di voti futuri (stringa separata da virgola o spazio), calcola la nuova media e mostra il delta. La box fa un flash del bordo verde (media in salita) o rosso (media in discesa) tramite CSS animation.
 
---
 
## Anno scolastico
 
```js
const GRADES_YEAR = 26;
```
 
Da aggiornare ogni anno. Corrisponde all'anno finale dell'anno scolastico (es. 26 = 2025/26). Viene concatenato direttamente all'endpoint dei voti.
 
---
 
## Tema
 
Supporta dark/light con `[data-theme="light"]` su `<html>`. La preferenza viene salvata in `localStorage`. Al primo carico segue `prefers-color-scheme`.
 
---
 
## Worker API attese
 
Il Worker espone:
 
| Endpoint | Metodo | Descrizione |
|---|---|---|
| `/login` | POST | `uid` + `pwd` in form-urlencoded → `{ cookies, studentId }` |
| `/proxy?path=<encoded>` | GET | Proxy verso ClasseViva, inietta `X-CV-Cookie` dall'header |
 
Il Worker gestisce internamente il cookie forwarding - il client non parla mai direttamente con i server Spaggiari.
 
