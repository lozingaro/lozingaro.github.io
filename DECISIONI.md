# Decisioni

Le scelte prese sul sito, con il perché, per chi ci mette mano dopo (persone o agenti). Il README dice com'è fatto il sito; qui c'è il perché delle cose che non vanno cambiate senza chiedere. Ultimo aggiornamento: 16 dicembre 2026.

## Privacy e contatti

- Sul sito pubblico niente contatti personali: niente email, telefono, indirizzo o città in cui vivo. Nella home ci sono solo il link ai contatti di Didaflow (`https://didaflow.ai/#contact`) e il profilo GitHub.
- La home non ha titolo visibile. Il nome completo (Stefano Pio Zingaro) sta solo nei metadati: `<meta name="author">` e la descrizione. La scheda del browser resta `lozingaro`.
- Nei PDF del CV l'intestazione ha nome, indirizzo della pagina e profilo GitHub, senza email.
- L'email è ancora nella cronologia git. Riscrivere la cronologia è stato valutato e rimandato: si fa solo se serve davvero.
- Niente marche nel bagaglio e nelle pagine pubbliche personali: si scrive l'oggetto o il principio attivo (per esempio "dimenidrinato", non il nome commerciale). Restano i nomi quando sono parte della storia o del lavoro (aziende nel CV, konbini in Giappone).
- Il kit soccorso del bagaglio è "kit soccorso e farmaci personali", senza elenco.
- La sezione privata cifrata (StatiCrypt da un repository privato) è stata preparata e poi scartata perché troppo complessa: il ramo `agente/sezione-privata` non è stato unito. Misure, taglie e palette personali non stanno sul sito.

## Scrittura

- Italiano semplice e fluido: frasi brevi, niente frecce, `+`, `&` o simboli al posto delle parole, pochi termini inglesi.
- Ogni voce delle liste di testo finisce con il punto. Fanno eccezione le liste di soli nomi brevi (tappe del Marocco, lingue del CV) e le liste di navigazione (`ul.projects`).
- Nelle pagine pubbliche niente consigli generici o istruzioni di montaggio: si scrivono le cose e, accanto, il loro uso.
- Le citazioni di Biesta nella filosofia di Didaflow restano in inglese.

## Pagine

### Home

- Si apre con il paragrafo "Mi chiamo Stefano…", poi le tre voci lavoro, cv, quaderno.

### Bagaglio (`/quaderno/bagaglio/`)

- Un'unica pagina raccoglie il bagaglio di tutti i viaggi; le pagine dei viaggi (Giappone, Messico, vela, funghi) hanno solo un rimando.
- Tre bagagli: addosso alla partenza, zaino 30 L sempre con me, duffel 20–25 L che può restare in un locker o da una persona fidata.
- Regola dello zaino: quello che serve durante la giornata e quello che non posso perdere. Nel duffel tutto il resto, compresa la riserva (telefonino GSM, contanti, copie cartacee, codici di recupero, numeri per bloccare le carte).
- Addosso: marsupio con passaporto, telefono, soldi e accendino (in aereo l'accendino si porta addosso, mai in stiva); cuffie.
- Lo stesso bagaglio per ogni clima: cambia solo il numero di strati. Tre cambi: uno addosso, uno nello zaino, uno nel duffel.
- Fibre naturali (cotone, viscosa, lino, merino); sintetico solo lo strato di sicurezza (pile e giacca impermeabile).
- Niente sezioni per attività né per clima: l'attività che richiede un oggetto si scrive accanto all'oggetto, in grigio (`span.uso`).
- Un solo asciugamano in microfibra. Power bank da 10.000 mAh (sotto i 100 Wh, ammesso in cabina). Pannello solare da 30 W.
- Scarpe: neutre, flessibili, ammortizzate, a pianta larga; mai suola rigida né stability (varismo).
- Tolte, per scelta: integratori, consigli di montaggio del tarp, la sezione "Da provare", le varianti per clima.

### Calendario maya (`/quaderno/calendario-maya/`)

- Conteggio tradizionale k'iche' con la correlazione GMT 584283; i significati dei giorni sono una sintesi della tradizione dei custodi dei giorni.
- Tutto si calcola nel browser dalla data del dispositivo e si aggiorna da solo a mezzanotte. Nessun dato personale e nessun impegno del calendario sul sito.

### CV (`/cv/`, `/cv/en/`)

- Due lingue, tenute allineate a mano: quando cambia una, cambia l'altra.
- La sezione "Altro" è breve e senza date.
- I PDF si generano a ogni pubblicazione (vedi sotto) e non si committano.

### Progetti

- Ball Games (`/progetti/ball-games/`) è il gioco pubblicato così com'è dall'artefatto; nei crediti "Game design: Orphei".

### Didaflow

- La sintesi strategica è scritta in modo prudente: niente numeri senza fonte, niente nomi di concorrenti, niente "l'unico". I numeri dell'esempio sono dichiarati come illustrativi.

### Funghi

- Correzioni di sicurezza da mantenere: Amanita phalloides mortale se mangiata (non al contatto), Amanita rubescens commestibile solo ben cotta, Clitocybe nebularis da non mangiare.

## Aspetto

- Liste uniformi in `main.css`: stesso rientro e spaziatura per elenchi puntati e numerati; le liste `ul.projects` senza rientro.
- Stile di stampa in `main.css` per i PDF del CV (carattere serif, niente menu, colori neutri). `.solo-stampa` si vede solo nel PDF.

## Pubblicazione (workflow `static.yml`)

- Unire una PR su `main` vuol dire pubblicare. Gli agenti lavorano su rami `agente/...` e uniscono solo quando lo chiedo.
- Prima di caricare il sito il workflow:
  - genera la favicon dall'immagine del profilo GitHub; se il download fallisce restano le icone in `assets/img/`;
  - genera `cv-it.pdf` e `cv-en.pdf` stampando `/cv/` e `/cv/en/` con Chrome.
- Il caricamento usa `actions/upload-pages-artifact@v4`. Ogni tanto il passo "Deploy to GitHub Pages" fallisce con "Fetching artifact metadata failed", un problema di GitHub: il workflow aspetta un minuto e riprova una volta da solo. Se fallisce anche il secondo tentativo, si rilanciano i job falliti più tardi.
