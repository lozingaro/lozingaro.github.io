# lozingaro.github.io

Il sito personale di Stefano Pio Zingaro: https://lozingaro.github.io

HTML scritto a mano, un solo foglio di stile, nessuna dipendenza e nessuna fase di compilazione.

## Cosa c'è

| Indirizzo | Cosa |
|---|---|
| `/` | home: chi sono e tre voci, lavoro, cv, quaderno |
| `/lavoro/` | Didaflow e progetti |
| `/quaderno/` | appunti di campo e di viaggio: funghi, giappone, sud-est asiatico, messico, calendario maya, marocco, vela, bagaglio, posti, letture |
| `/poetics/` | poesie e canti (l'indirizzo è rimasto quello vecchio, così i link non si rompono) |
| `/didaflow/` | Didaflow: la pagina e i cinque documenti di visione, strategia e implementazione |
| `/progetti/` | progetti di oggi e di prima, con i repo; `/progetti/ball-games/` è il gioco Ball Games (game design: Orphei) |
| `/cv/` | curriculum; `/cv/en/` è la versione inglese, da tenere allineata. I PDF (`/assets/pdf/cv-it.pdf`, `cv-en.pdf`) li genera il workflow a ogni pubblicazione: non vanno committati |
| `/archivio-didaflow/…` | solo pagine di rimando verso `/didaflow/…` (GitHub Pages non fa reindirizzamenti) |
| `/404.html` | pagina di errore, con un solo link alla home |

## Struttura

```
public/                  quello che viene pubblicato
├── index.html           home
├── 404.html
├── robots.txt
├── quaderno/<viaggio>/  una cartella per appunto, con index.html (e img/ se ha foto)
├── poetics/
├── didaflow/
├── progetti/
├── cv/
├── archivio-didaflow/   pagine di rimando
└── assets/
    ├── main.css         l'unico foglio di stile
    ├── img/             icone e immagini condivise
    └── pdf/
.github/workflows/static.yml   pubblicazione su GitHub Pages
```

## Decisioni

Le scelte prese sul sito, con il perché, sono in [DECISIONI.md](DECISIONI.md): leggilo prima di cambiare privacy, bagaglio, CV o workflow.

## Convenzioni

- Titolo della scheda: `pagina — lozingaro`.
- In cima a ogni pagina, tranne la home, una riga di percorso (`<p class="crumb">`); nelle pagine lunghe, sotto il titolo, un indice di una riga (`<p class="toc">`) e un `id` su ogni titolo.
- Favicon: la genera il workflow a ogni pubblicazione dall'immagine del profilo GitHub (github.com/lozingaro.png); le icone in `assets/img/` sono solo il ripiego.
- Foto: lato lungo al massimo 1600 px, `loading="lazy"` e `width`/`height` dichiarati.
- Ogni voce dell'indice del quaderno porta la data dell'ultimo aggiornamento della pagina (`<time class="data">`): quando cambi il contenuto di una pagina, aggiorna la data a mano.
- I colori cambiano con il mese (`data-month`, impostato da una riga di JavaScript in ogni pagina): sono tutti in `main.css`.

## In locale

```bash
python3 -m http.server 8000 --directory public
```

Poi apri http://localhost:8000.

## Pubblicazione

A ogni push su `main` il workflow `static.yml` pubblica la cartella `public/` con GitHub Pages. Unire una PR vuol dire pubblicare.

## Licenza

Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0): vedi [LICENSE](LICENSE).
