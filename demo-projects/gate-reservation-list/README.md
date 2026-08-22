# GATE — template prenotazione lista serata

One-page vanilla HTML/CSS/JS per raccogliere le prenotazioni della lista di una
serata GATE. `index.html` è il template pronto all'uso; `design-demos/` e
`direction-approved.md` documentano il processo di scelta della direzione visiva
(metodo huashu-design).

## Lanciare una nuova serata

Apri `index.html`, modifica **solo** l'oggetto `EVENT` in cima al blocco
`<script>` (nome evento, edizione, data, orario, location, genere, lineup) e
salva. Tutto il resto della pagina si aggiorna da solo, incluso il messaggio di
conferma dopo l'iscrizione. Non serve toccare CSS o markup per un evento nuovo.

Il numero di artisti in `lineup` è libero: aggiungi o rimuovi righe, il primo
con `tier: 'headliner'` prende la resa grafica più grande.

## Collegare il form a un backend reale

Il form valida lato client (nome, formato email, genere) e mostra la conferma
senza reload. Al momento **non invia dati da nessuna parte**: nel file, cerca il
commento `INVIO DATI REALE` dentro il gestore `submit` e sostituiscilo con una
vera chiamata (`fetch` verso un tuo endpoint, un Google Apps Script collegato a
un Google Sheet, un servizio email transazionale, ecc.).

## Note tecniche
- Vanilla, nessuna dipendenza a parte i Google Fonts (Anton + Manrope).
- Mobile-first: contenuto pensato per essere aperto da un link Instagram su
  schermo verticale; resta leggibile fino a 320px e non si rompe su desktop.
- Focus visibile su tutti gli elementi interattivi (`:focus-visible`).
- Nessun countdown, prezzo, contatto/social o badge "posti limitati" — il
  template segue volutamente il brief originale su questo.
