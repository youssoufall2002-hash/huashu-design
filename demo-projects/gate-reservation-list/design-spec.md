# Design Spec — GATE reservation list one-pager

## Cos'è
Un template one-page (HTML/CSS/JS vanilla, no framework) per raccogliere prenotazioni
per una serata club. È un TEMPLATE riutilizzabile per eventi futuri del brand GATE, non
una pagina legata a una singola data: tutti i contenuti evento (nome, data, lineup,
location) vivono in un blocco di costanti in cima al file, così basta editare quelle
righe per lanciare la prossima serata. Nessun countdown verso una data fissa — il
template non deve "scadere" visivamente quando la data passa.

## Pubblico e contesto d'uso
La stragrande maggioranza del traffico arriva da un link condiviso in una Instagram
Story o in bio, aperto su mobile in pochi secondi mentre si scrolla il feed. La pagina
deve leggere la sua promessa (che evento, quando, dove) in meno di 2 secondi da
schermo verticale, poi convertire in un'iscrizione alla lista con il minimo attrito
possibile. Non c'è desktop-first: mobile-first è un requisito tecnico, non un nice-to-have.

## Contenuto reale (evento di esempio da popolare nel template)
- Brand: GATE — logo scritta graffiti-style bianca su cerchio nero, stile
  street/urban, tratti spessi e sovrapposti, come una firma/tag.
- Evento: Piano People — Xtraordinary Edition
- Data: Sabato 22 Agosto · apertura porte 23:00
- Location: Mirage Lounge Club, Via Giuseppe Meazza 33, Parma
- Lineup con gerarchia esplicita: Xtraordinary (headliner, duo dall'Olanda) →
  The Hood Big Boy (voice) → DJ Gass, Deejvado (resident)
- Genere: Amapiano / Afrobeats
- Tagline: "PARMA. ARE YOU READY?"
- Esplicitamente ESCLUSI dal contenuto: prezzo/ingresso, contatti/social, badge
  "posti limitati" — la pagina vende solo l'energia della serata e raccoglie il nome.

## Tono ed emozione
Energia notturna urban/afrobeats: calda, fisica, un po' sporca (graffiti, cerchi di
luce da faretto, non pulizia da SaaS). La palette è scura con accenti caldi
arancio/oro/rosso ispirati a luci da club e faretti da palco — non neon freddo, non
pastello. Il logo GATE è la firma visiva ricorrente, va trattato come un tag/segnale,
non come un'icona SaaS.

## Cosa NON deve essere (anti-pattern espliciti, dal brief)
- ❌ Cream + serif marrone (troppo "warm editorial / Anthropic-style")
- ❌ Solo nero + verde acido (troppo "terminal/hacker slop")
- ❌ Layout da giornale/editoriale con colonne e rule line
- ❌ Countdown timer, badge urgenza, prezzo, contatti/social

## Struttura (4 sezioni, in quest'ordine)
1. **Hero**: logo GATE, nome evento in grande, data + location, tagline
2. **Lineup**: nomi con ruolo, gerarchia visiva netta (headliner ≫ voice ≫ resident)
3. **Form lista**: Nome e Cognome*, Email* (validata), Genere (Donna/Uomo,
   select o toggle), CTA "ENTRA IN LISTA", conferma inline senza reload
4. **Footer**: minimale, solo nome brand

## Requisiti tecnici
- Vanilla HTML/CSS/JS, un solo file per direzione, nessuna dipendenza esterna a
  parte web font.
- Mobile-first, responsive fino a desktop.
- Form: validazione client-side (nome non vuoto, email formato valido, genere
  selezionato), submit via JS che previene il reload e mostra un messaggio di
  conferma; commento chiaro nel punto dove agganciare in futuro un vero invio
  (fetch verso backend/Google Sheet/email).
- Focus visibile su ogni elemento interattivo (outline chiaro, non rimosso).
- Un elemento "firma": il logo animato con micro-movimento o un effetto luce/faretto
  che richiama le locandine da club — senza esagerare (niente parallax pesante,
  niente autoplay video).
- Font: una display face street/bold per i titoli, una sans pulita per il corpo.

## Visual motif (risposta alla quinta domanda del form-推导五问)
Il motivo visivo che nasce da questo contenuto specifico — non da un template
generico — è il **faretto/spot da club**: un cono o cerchio di luce calda che
"trova" gli elementi chiave (logo, nome evento, CTA) su un fondo quasi nero, come
se la pagina fosse il buio della sala prima che il DJ salga sul palco. Il logo GATE
stesso (cerchio nero + tag bianco) è un piccolo faro. Le tre direzioni sotto
variano *come* questo motivo si traduce in struttura, non se usarlo.

## Formato output
Una pagina web (non PPT, non animazione). Ogni direzione: 1 file HTML completo,
screenshot in viewport mobile (390×844, il contesto d'uso reale) per il confronto.
