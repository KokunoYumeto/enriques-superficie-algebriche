# Federigo Enriques, *Le superficie algebriche* (1949)

[English](README.md)

L'ultimo libro di Enriques, il suo trattato sulle superficie algebriche, pubblicato dopo la sua morte con una
prefazione di Guido Castelnuovo (Bologna: Nicola Zanichelli, 1949). Questa edizione dà l'intero libro (la prefazione di
Castelnuovo, la prefazione dell'autore, l'indice, l'introduzione e gli undici capitoli) in italiano e in inglese,
ciascuno come testo stampato e come testo corretto, con i sorgenti LaTeX modificabili.

**La scansione è di Maxim Leyenson**, che l'ha data a questo progetto quando cercavamo il libro
([issue #264](https://github.com/KokunoYumeto/modern-latex-manuscripts/issues/264)).

| | come stampato | corretto |
|---|---|---|
| **Italiano** | [PDF][it-pdf] · [LaTeX](enriques_superficie_algebriche.tex) | [PDF][itc-pdf] · [LaTeX](enriques_superficie_algebriche_corretto.tex) |
| **Inglese** | [PDF][en-pdf] · [LaTeX](enriques_superficie_algebriche_EN.tex) | [PDF][enc-pdf] · [LaTeX](enriques_superficie_algebriche_EN_corrected.tex) |

- **Come stampato:** il testo della stampa del 1949, con i suoi refusi e le sviste dell'autore. Nell'italiano i
  probabili refusi e le letture dubbie sono segnalati nel margine.
- **Corretto:** 226 errori corretti: refusi della stampa e sviste dell'autore (lettere, indici, segni, numeri e
  rinvii sbagliati, sviste di calcolo), ciascuno con la modifica minima. Ogni correzione è elencata con la sua ragione
  in [`corrections_corretto.csv`](corrections_corretto.csv) (italiano) e in
  [`corrections_corrected_en.csv`](corrections_corrected_en.csv) (inglese). Le correzioni che riscriverebbero gli
  argomenti di Enriques non sono fatte nel suo testo: le discute il commento.
- **Commento:** un commento matematico all'intero libro (310 pagine, in inglese) è un'opera di accompagnamento a sé:
  [enriques-superficie-algebriche-commentary](https://github.com/KokunoYumeto/enriques-superficie-algebriche-commentary).
- **In un solo documento:** il testo italiano corretto, la traduzione inglese corretta e il commento, collegati pagina per pagina, sono su
  Hexagon: [2612.03254](https://hexagonmath.org/2612.03254). Zanichelli, l'editore del libro, ne ha autorizzato la pubblicazione gratuita su Hexagon
  (22 dicembre 2026).
- **Come è stata fatta:** [METHODOLOGY.md](METHODOLOGY.md) (in inglese), con i prompt usati e i costi.

## Come è stata fatta

- **Scansione:** **Maxim Leyenson**, che ha digitalizzato il volume a stampa e ha dato la scansione a questo progetto ([issue #264](https://github.com/KokunoYumeto/modern-latex-manuscripts/issues/264)). Senza di essa questa edizione non esisterebbe.
- **Trascrizione:** prodotta da IA (OpenAI gpt-6-astra con reasoning effort max (Responses API, Flex)) dalla scansione.
- **Edizione:** impaginazione e correzioni prodotte da IA (ChatGPT, modalità Pro); altre correzioni: Claude Opus 5.5 (Anthropic) con effort max.
- **Revisioni:** l'intero libro è stato confrontato pagina per pagina con le scansioni, in sei revisioni, da ChatGPT
  (modalità Pro).
- **Questa versione:** i risultati delle revisioni sono stati riportati nel testo (errori di trascrizione corretti,
  letture dubbie risolte, testo corretto) da Claude Opus 5.5 con effort max (Message Batches API). L'inglese è tradotto da IA (Claude Opus 5.5 con effort max (Message Batches API))
  dall'italiano come stampato. Un secondo modello (OpenAI gpt-6-astra con reasoning effort max (Responses API, Flex)) ha confrontato l'inglese con l'italiano; i problemi trovati sono stati valutati e corretti da Claude Opus 5.5 con effort max (Message Batches API).
- **Versione del 22 dicembre 2026:** il glossario, la guida alla notazione e le formule nelle note al margine sono di Claude Opus 5.6 (Anthropic) con effort max.
- **Versione del 24 dicembre 2026:** 71 letture corrette dopo un controllo dell’inchiostro sulla scansione, di Claude Opus 5.6 con effort high e max.

Nessuna persona ha riletto l'edizione. Restano certamente degli errori: segnalateli con una issue, indicando la pagina.

## Come leggere l'edizione

- I numeri delle pagine originali stanno nel margine interno; l'indice rinvia ad essi.
- Note numerate nel margine esterno dell'edizione italiana:
  - **Dubbio** (44): una lettura che la scansione non decide;
  - **Stampa** (199): un probabile refuso o una svista della stampa del 1949. Il testo come stampato conserva
    ciò che è stampato e la nota dà la lettura probabilmente voluta; nel testo corretto la nota dice **Corretto** dove
    la correzione è stata fatta (178 note) e **Stampa** dove il testo resta come stampato (21).

  Sostituendo `\shownotestrue` con `\shownotesfalse` nel preambolo si nascondono queste note. L'inglese non ha note
  nel margine.
- Un'appendice alla fine spiega i segni del libro, con le pagine dove sono introdotti. I file inglesi hanno anche un glossario
  italiano–inglese di 87 termini, ciascuno con il rinvio a un'opera in inglese che usa il termine.
- Mancano nella scansione le pagine 284–285. La lacuna è segnalata e nulla è stato ricostruito. Una parte di p. 186 è
  oscurata nella scansione e una parte di p. 368 è coperta da un altro foglio; entrambi i punti hanno un avviso. Se
  potete fornire scansioni di queste pagine, aprite una issue.

## Che cosa è stato controllato

- **L'intero libro,** confrontato pagina per pagina con le scansioni. Le revisioni hanno trovato altri 17 errori di
  trascrizione, ora corretti, e hanno risolto 74 letture dubbie.
- **Macchie e graffi** (dicembre 2026): alcuni programmi hanno misurato l’inchiostro accanto a ogni parola accentata, in 113.719 spazi fra due parole e in
  1.095 formule con un apice, una sopralineatura o un punto; ciò che risaltava è stato guardato ingrandito. 71 letture sono cambiate: una macchia era stata
  letta come trattino, virgola, accento o apice. Sono elencate in [`corrections_2026-12-24.csv`](corrections_2026-12-24.csv), 53 come sicure e 18 come
  probabili, e sostituiscono ciò che `corrections.csv` dice di quei punti. Restano aperte 44 letture dubbie, con una nota *Dubbio*.
  Ogni modifica è registrata con la sua ragione in [`corrections.csv`](corrections.csv).
- **L'inglese,** confrontato con l'italiano da uno script: ogni formula, ogni segno di pagina e ogni nota sono gli
  stessi. Un secondo modello (OpenAI gpt-6-astra con reasoning effort max (Responses API, Flex)) l'ha confrontato tutto con l'italiano e ha trovato 17 problemi; sono stati tutti corretti, insieme ad altri 20 punti con lo stesso tipo di problema. Nell'inglese corretto valgono 170 delle 226 correzioni; le altre 56 sono sviste di ortografia o di concordanza italiane senza corrispondente in inglese.

## Diritti

L'opera originale è di pubblico dominio nell'Unione europea: Federigo Enriques è morto nel 1946 e Guido Castelnuovo,
autore della prefazione, nel 1952. Negli Stati Uniti resta protetta fino alla fine del 2044 (è stata pubblicata nel
1949). La trascrizione, la traduzione, le correzioni e la composizione tipografica di questa edizione sono state
prodotte da IA. Non hanno un autore umano e, a nostro avviso, non sono protette dal diritto d'autore; se un nostro
diritto esiste comunque, è dedicato al pubblico dominio con CC0 1.0. Dove l'opera originale è ancora protetta, nulla
di quanto è qui pubblicato ne autorizza o ne concede in licenza la riproduzione, la traduzione o altri usi. Questa
edizione è pubblicata a fini educativi e senza scopo di lucro, e non rivendichiamo diritti che non deteniamo. Se
detenete diritti su quest'opera e vi opponete alla sua pubblicazione qui, aprite una issue su GitHub e la rimuoveremo.

---

[Sostieni questo lavoro](https://github.com/sponsors/KokunoYumeto)

[it-pdf]: https://github.com/KokunoYumeto/enriques-superficie-algebriche/releases/download/edizione-2026-12-24/enriques_superficie_algebriche.pdf
[itc-pdf]: https://github.com/KokunoYumeto/enriques-superficie-algebriche/releases/download/edizione-2026-12-24/enriques_superficie_algebriche_corretto.pdf
[en-pdf]: https://github.com/KokunoYumeto/enriques-superficie-algebriche/releases/download/edizione-2026-12-24/enriques_superficie_algebriche_EN.pdf
[enc-pdf]: https://github.com/KokunoYumeto/enriques-superficie-algebriche/releases/download/edizione-2026-12-24/enriques_superficie_algebriche_EN_corrected.pdf
