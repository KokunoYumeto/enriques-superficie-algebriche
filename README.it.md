# Federigo Enriques, *Le superficie algebriche* (1949) — testo italiano, traduzione inglese e commento

[English](README.md)

L'ultimo libro di Enriques, il suo trattato sulle superficie algebriche, pubblicato dopo la sua morte con una prefazione di Guido Castelnuovo (Bologna: Nicola Zanichelli, 1949). Questa edizione dà l'intero libro in italiano e in inglese, con un
commento a ogni capitolo, in un solo documento collegato. Modelli di IA hanno trascritto l'italiano, l'hanno tradotto e hanno scritto il commento.

**Maxim Leyenson ha digitalizzato il libro** e ci ha dato la scansione quando lo cercavamo ([issue #264](https://github.com/KokunoYumeto/modern-latex-manuscripts/issues/264)). Senza di essa questa edizione non esisterebbe.

**Edizione del 24 dicembre 2026, corretta il 30 dicembre:** [PDF](pdf/Enriques_Le_superficie_algebriche_Italian_English_Commentary.pdf) (1.011 pagine) · [sorgente LaTeX](tex/). L'edizione è anche su Hexagon, [2612.03254](https://hexagonmath.org/2612.03254), con
l'autorizzazione di Zanichelli, l'editore del libro.

Prima viene l'italiano (pagina 8 del PDF), poi l'inglese (pagina 344) e il commento, in inglese (pagina 673). I numeri delle pagine della stampa stanno nel margine e aprono la stessa pagina nell'altra lingua; ogni paragrafo ha un rinvio al suo
commento. In appendice si trovano un glossario italiano–inglese con rinvii a opere in inglese (pagina 983), una guida alla notazione (pagina 987), i refusi della stampa (pagina 992), le fonti e i crediti (pagina 1009).

**Lavori precedenti.** Il 29 e il 30 dicembre 2026 non abbiamo trovato nessuna traduzione inglese del libro. [David Mumford](https://www.dam.brown.edu/people/mumford/beyond/papers/2011a--Enriques-AMS.pdf) e, nello stesso fascicolo delle *Notices of the American Mathematical Society* (febbraio 2011), [Donald Babbitt e Judith Goodstein](https://authors.library.caltech.edu/records/qb2r0-x6a58) trattano del capitolo IX e traducono la nota a p. 333. La nostra traduzione è stata confrontata con le loro, e il commento al capitolo IX, § 5 si serve dell'articolo di Mumford.

## Novità del 24 dicembre 2026

- **L'inglese.** La prima versione era esatta, ma spesso rigida. Il testo corrente e le note sono stati tradotti di nuovo dall'italiano, perché si sentano le voci di Enriques e di Castelnuovo.
  [Otto passi, prima e dopo](pdf/Enriques_Le_superficie_algebriche_Before_and_After.pdf), stanno accanto all'italiano.
- **Le pagine mancanti.** Sono state aggiunte le pagine 284 e 285 e una parte di pagina 186, che mancano nella prima scansione. Le abbiamo lette nella scansione che l'[Edizione Nazionale delle Opere di Federigo
  Enriques](https://www.federigoenriques.org/) ha messo in rete per lo studio e la ricerca. Essa ci è servita anche come seconda copia per tutto il libro, e ne ringraziamo l'Edizione Nazionale.
- **L'italiano** è stato confrontato pagina per pagina con le due scansioni. In circa 200 punti una nostra lettera, un segno o un'interpunzione non era quella della stampa, ed è stata corretta.
- **Un solo testo italiano invece di due.** Esso dà il libro come fu stampato. Un cerchietto segna ciascuno dei 344 refusi e sviste che sono stati notati: l'inglese ha la lettura che si intende, e un elenco dà le ragioni, in appendice e in
  [`misprints.csv`](misprints.csv) (in inglese). L'italiano con queste letture già inserite è [`tex/enriques_original_corrected.tex`](tex/enriques_original_corrected.tex).
- **Il commento** fa ora parte dell'edizione. I §§ 7 e 18 del capitolo VIII sono nuovi, altri passi sono corretti, e sono state tolte alcune osservazioni che davano torto alla stampa dove essa ha ragione.
  [Che cosa è cambiato](https://github.com/KokunoYumeto/enriques-superficie-algebriche-commentary/blob/main/CHANGES_2026-12-24.md) (in inglese)

## Completezza e controlli

- C'è tutto il libro, nelle due lingue: le due prefazioni, l'introduzione e gli undici capitoli, con tutte le note. Solo l'indice stampato è sostituito da un elenco di tutti i 144 paragrafi nelle due lingue.
- Un programma ha confrontato tutte le parole dell'italiano, circa 143.000, con tre letture automatiche delle due scansioni. Dove non concordavano si è guardata la pagina.
- Poi 22 lettori (Claude Opus 5.6) hanno confrontato ogni pagina con la stampa, soprattutto le formule, segno per segno. In queste pagine erano stati nascosti 458 piccoli errori, e li hanno trovati tutti.
- Nove lettori (Claude Opus 5.6) hanno letto tutto il nuovo inglese accanto all'italiano. Dei 68 cambiamenti di senso che vi erano stati nascosti ne hanno trovati 66.
- Le parti nuove del commento sono state ricalcolate una seconda volta. Nessuno ha certificato le dimostrazioni, né quelle del libro né quelle del commento.
- Qualche errore sarà rimasto. Le correzioni sono benvenute nelle [issue](https://github.com/KokunoYumeto/enriques-superficie-algebriche/issues).

## Come è stata fatta

- Scansione: Maxim Leyenson.
- Trascrizione: gpt-6-astra (OpenAI) con effort max, novembre 2026.
- Composizione delle prime edizioni, lettura di tutto il libro accanto alla scansione in sei parti, testo del commento: ChatGPT in modalità Pro (OpenAI).
- Correzioni, prima versione inglese, revisione della lingua del commento: Claude Opus 5.5 (Anthropic) con effort max. gpt-6-astra con effort max ha letto questo inglese accanto all'italiano. Claude Fable 5.2 (Anthropic) con effort max ha riunito
  per primo i due testi in un documento.
- L'inglese del testo corrente e delle note: GPT-6.2 Sol (OpenAI) con effort max (Batch API, 4,91 dollari). Le formule su righe proprie, i titoli e i pezzi più brevi hanno ancora il primo inglese, riveduto.
- Ogni pagina accanto alla stampa, il nuovo inglese accanto all'italiano, la matematica delle parti nuove del commento: Claude Opus 5.6 (Anthropic) con effort high.
- Confronto con le due scansioni, refusi, parti nuove e lingua del commento, glossario, guida alla notazione, composizione: Claude Opus 5.6 con effort max.
- Le istruzioni date ai modelli, ciò che questo libro ci ha insegnato, i costi e una guida per fare lo stesso con un altro libro sono in [how_it_was_made.yaml](how_it_was_made.yaml); [METHODOLOGY.md](METHODOLOGY.md) racconta tutta la storia da
  novembre in poi. Il metodo è descritto [qui](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/editions/METHOD.md) (tutto in inglese).
- Coordinamento: Floris Alderliefste.

## Compilare

Eseguite `pdflatex main.tex` in `tex/` finché i rinvii non cambiano più (tre volte). Per avere l'italiano corretto al posto del testo come stampato, scrivete in `main.tex` `enriques_original_corrected` invece di `enriques_original`.

## Tradurlo in un'altra lingua

Partite da `tex/enriques_original_corrected.tex`. Costruite prima un glossario su opere di riferimento nella lingua d'arrivo; quello in appendice può servire da guida. Traducete il testo a parti di una cinquantina di pagine con quel glossario, per
esempio con una Batch API, compresi i titoli, le note, le tabelle e le parole dentro le formule. Un programma può mettere da parte le formule e rimetterle al loro posto, così che il modello restituisca soltanto le parole. Lasciate come sono la
matematica, i segni di pagina (`\Pg`) e quelli dei refusi (`\Sic`). Date ai nuovi collegamenti un prefisso proprio con `\DepositPart` in `main.tex`, compilate finché i rinvii non cambiano più, poi confrontate i due testi e provate i collegamenti.

## Edizioni precedenti

Fino al 24 dicembre 2026 questo repository aveva quattro testi, l'italiano e l'inglese, ciascuno come stampato e corretto, con note nel margine. I PDF sono nelle [release](https://github.com/KokunoYumeto/enriques-superficie-algebriche/releases),
il LaTeX nello [stato del repository prima di questa edizione](https://github.com/KokunoYumeto/enriques-superficie-algebriche/tree/b7e3b129f3). Gli elenchi di ciò che vi è stato corretto, e delle letture cambiate da allora, sono in
[`records/`](records/).

## Diritti

Federigo Enriques è morto nel 1946 e Guido Castelnuovo, autore della prefazione, nel 1952. Nei paesi che proteggono un'opera per 70 anni dopo la morte dell'autore, tra cui l'Italia, l'opera originale è di pubblico dominio. La Spagna protegge per 80 anni gli autori morti prima del 7 dicembre 1987: lì il testo di Enriques è libero dal 1° gennaio 2027 e la prefazione può restare protetta fino alla fine del 2032. Negli Stati Uniti resta protetta fino alla fine del 2044 (è stata pubblicata nel 1949).
Zanichelli ha autorizzato la pubblicazione gratuita di questa edizione e della sua traduzione inglese su Hexagon. La trascrizione, la traduzione, il commento, le correzioni e la composizione tipografica sono stati prodotti da IA. Non hanno un
autore umano e, a nostro avviso, non sono protetti dal diritto d'autore; se un nostro diritto esiste comunque, è dedicato al pubblico dominio con CC0 1.0. Dove l'opera originale è ancora protetta, nulla di quanto è qui pubblicato ne autorizza o ne
concede in licenza la riproduzione, la traduzione o altri usi. Questa edizione è pubblicata a fini educativi e senza scopo di lucro, e non rivendichiamo diritti che non deteniamo. Se detenete diritti su quest'opera e vi opponete alla sua
pubblicazione qui, aprite una issue su GitHub e la rimuoveremo.

---

[Sostieni questo lavoro](https://github.com/sponsors/KokunoYumeto)
