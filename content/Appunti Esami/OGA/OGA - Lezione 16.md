___

# OGA — Lezione 16: il piano economico-finanziario e il tool Excel

> **Lezione n. 16 — 01/12/2026**
> Appunti sintetici e lineari. Sono omesse le slide amministrative (5 appelli d'esame, questionario OPIS).
> Materiale di riferimento: `Template_CE-CashFlow_R1.xlsx`, il tool Excel fornito dal professore.

---

## Indice

1. [Dove siamo: dal Business Plan ai numeri](#1-dove-siamo-dal-business-plan-ai-numeri)
2. [Il piano economico-finanziario: orizzonte e ipotesi](#2-il-piano-economico-finanziario-orizzonte-e-ipotesi)
3. [Dal Conto Economico ai flussi di cassa](#3-dal-conto-economico-ai-flussi-di-cassa)
4. [La richiesta e l'utilizzo dei fondi](#4-la-richiesta-e-lutilizzo-dei-fondi)
5. [Il tool Excel: struttura del file](#5-il-tool-excel-struttura-del-file)
6. [Passo 1 — costruire il Conto Economico](#6-passo-1-costruire-il-conto-economico)
7. [Passo 2 — costruire i flussi di cassa](#7-passo-2-costruire-i-flussi-di-cassa)
8. [L'iterazione: chiudere il cerchio](#8-literazione-chiudere-il-cerchio)
9. [Esempio numerico: il modello del file](#9-esempio-numerico-il-modello-del-file)
10. [Glossario della lezione 16](#10-glossario-della-lezione-16)

---

## 1. Dove siamo: dal Business Plan ai numeri

La lezione riparte dalle **12 sezioni del Business Plan** (già viste nella lezione 14) e si concentra sulle **ultime due**, quelle che trasformano le idee in cifre:

| # | Sezione | Stato |
|---|---|---|
| 1-10 | Executive Summary → Team | Trattate nella lezione 14 |
| **11** | **Il piano economico-finanziario** | **Oggetto di questa lezione** |
| **12** | **La richiesta e l'utilizzo dei fondi** | **Oggetto di questa lezione** |

```mermaid
graph LR
    A["IDEA E MODELLO<br/>lezioni 7-8-10"] --> B["BUSINESS PLAN<br/>sezioni 1-10<br/>lezione 14"]
    B --> C["PIANO ECONOMICO<br/>FINANZIARIO<br/>sezione 11"]
    C --> D["RICHIESTA<br/>E UTILIZZO DEI FONDI<br/>sezione 12"]
```

Le prime dieci sezioni sono **qualitative**: raccontano il progetto. Le due finali sono **quantitative**: dimostrano se il progetto sta in piedi e **quanto denaro serve** per farlo stare in piedi.

---

## 2. Il piano economico-finanziario: orizzonte e ipotesi

Il piano si costruisce su un **orizzonte temporale di 5 anni** (Y1 → Y5) e si individuano tre grandi famiglie di grandezze:

- **ricavi** dalle vendite di beni e/o servizi;
- **costi di esercizio**, distinti in **fissi** e **variabili**;
- **investimenti** necessari.

```mermaid
graph TD
    P["PIANO ECONOMICO<br/>FINANZIARIO<br/>orizzonte 5 anni"] --> R["RICAVI<br/>vendite di beni e servizi"]
    P --> C["COSTI DI ESERCIZIO<br/>fissi e variabili"]
    P --> I["INVESTIMENTI<br/>necessari al progetto"]
```

| Grandezza           | Come si stima                                                             |
| ------------------- | ------------------------------------------------------------------------- |
| **Ricavi**          | quantità vendute × prezzo unitario (ARPU per utente, prezzo per prodotto) |
| **Costi variabili** | quantità prodotta/venduta × costo unitario                                |
| **Costi fissi**     | piano del personale, canoni, spese generali, consulenze, marketing        |
| **Investimenti**    | hardware, software, licenze, sviluppo sperimentale, pre-serie             |

> [!warning] Le ipotesi vengono prima dei numeri
> Devono essere **ben chiare le ipotesi alla base delle proiezioni**: quante unità si vendono, a che prezzo, con quali costi. Un numero senza l'ipotesi che lo genera non è verificabile, e l'investitore lo smonta in trenta secondi.

---

## 3. Dal Conto Economico ai flussi di cassa

Con questi elementi si costruiscono **due documenti collegati**:

- il **Conto Economico** e i relativi **grafici**;
- i **flussi di cassa**.

```mermaid
graph LR
    I["IPOTESI<br/>quantità · prezzi<br/>costi · investimenti"] --> CE["CONTO ECONOMICO<br/>ricavi - costi<br/>EBITDA → EBIT → utile"]
    CE --> CF["FLUSSI DI CASSA<br/>entrate e uscite<br/>anno per anno"]
    CF --> F["FABBISOGNO<br/>investimenti necessari<br/>da terzi"]
    F --> R["RICHIESTA DI FONDI<br/>sezione 12"]
```

Il passaggio chiave è l'ultimo: **con i flussi di cassa si riesce a quantificare gli investimenti necessari da terzi** (gli investitori). Da lì nasce, quasi per conseguenza, la **richiesta di fondi** della sezione 12.

> [!info] Conto Economico e cassa non sono la stessa cosa
> Il Conto Economico ragiona per **competenza** (ricavi e costi dell'anno, anche se incassati o pagati dopo); il flusso di cassa ragiona per **movimenti reali** di denaro. Un'azienda può essere in utile e restare senza cassa: è il caso classico della start-up che cresce.

---

## 4. La richiesta e l'utilizzo dei fondi

Individuato l'importo, è necessario indicare:

- **in che modo vengono utilizzati i fondi** — ad esempio in **valore percentuale**: Marketing, Sales, R&D, ecc.;
- **quali risultati concreti** si raggiungono grazie ai fondi — ad esempio la realizzazione del **prototipo**, l'ingresso in un determinato **mercato**, la **certificazione del prodotto**.

Bisogna inoltre essere pronti alla domanda: **che percentuale dell'azienda viene data all'investitore in cambio dell'investimento?**

> [!warning] La domanda sull'equity arriva sempre
> Non basta dire "ci servono 645.000 €": l'investitore vuole sapere **quanto capitale** (quota societaria) riceve in cambio. Meglio preparare la risposta prima della riunione, coerente con la valutazione pre-money, anche se in lezione 14 era stato detto di **non scrivere la valutazione** nel documento.

---

## 5. Il tool Excel: struttura del file

Il file del professore è un **semplice Excel** che permette di costruire le **proiezioni economico-finanziarie semplificate**. Non è un modello contabile completo: è un modello **didattico**, con poche voci e formule trasparenti.

```mermaid
graph TD
    F["Template_CE-CashFlow_R1.xlsx"] --> N["1. note<br/>ipotesi di base<br/>del modello"]
    F --> CE["2. Conto Economico<br/>ricavi · costi<br/>EBITDA · EBIT · tasse · utile"]
    F --> CF["3. cash flow<br/>investimenti · finanziamenti<br/>gestione operativa · IVA"]
```

| Foglio | Contenuto |
|---|---|
| **`note`** | Le **ipotesi di base** semplificatrici del modello |
| **`Conto Economico`** | Ricavi per servizi e prodotti → costi variabili e fissi → **EBITDA** → ammortamenti → **EBIT** → tasse → **utile/perdita**; sotto, il blocco **investimenti e D&A** |
| **`cash flow`** | **A) investimenti**, **B) gestione finanziaria**, **C) gestione operativa**, tasse, **flusso di cassa totale** e **cumulato**; sotto, il blocco di **calcolo dell'IVA** |

Il file contiene anche **9 grafici preimpostati** che si aggiornano con i dati: ricavi, EBITDA, totale utenti, quantità di prodotto, investimenti, costi fissi, ricavi + EBITDA in milioni di euro, flusso di cassa operativo e gestione operativa.

**Le ipotesi del foglio `note`:**

> [!info] Ipotesi di base del modello
> - **Nessuna distribuzione degli utili** in nessuno degli anni considerati.
> - L'**IVA** si considera liquidata **entro la fine dell'anno** di competenza.
> - Le **imposte** si considerano liquidate **entro la fine dell'anno** di competenza.
> - I **costi di personale** sono comprensivi di **TFR**.
> - Gli **investimenti** sono di tipo **immateriale**, con **ammortamento in 5 anni**.

---

## 6. Passo 1 — costruire il Conto Economico

Si parte dal **Conto Economico**. Si individuano:

- le **quantità ipotizzate** dei prodotti e/o servizi venduti;
- i **costi unitari** per la produzione dei prodotti e/o servizi venduti;
- i **costi fissi operativi**;
- gli **investimenti**.

```mermaid
graph TD
    R["RICAVI<br/>quantità × ARPU"] --> EB["EBITDA<br/>= ricavi - costi<br/>variabili - costi fissi"]
    CV["- COSTI VARIABILI<br/>quantità × costo unitario"] --> EB
    CF["- COSTI FISSI OPERATIVI<br/>personale · canoni · marketing"] --> EB
    EB --> EBT["EBIT<br/>= EBITDA - ammortamenti"]
    EBT --> U["UTILE PERDITA<br/>= EBIT - tasse"]
```

**La cascata del Conto Economico:**

| Voce | Formula |
|---|---|
| **Totale ricavi** | ricavi da servizi + ricavi da prodotti |
| **- Costi variabili** | quantità × costo unitario (cloud, supporto clienti…) |
| **- Costi fissi operativi** | personale, canoni, spese generali, consulenze, marketing, spese commerciali, altri costi |
| **= EBITDA** | ricavi - costi variabili - costi fissi |
| **- Ammortamenti (D&A)** | investimenti dell'anno / 5 |
| **= EBIT** | EBITDA - ammortamenti |
| **- Tasse** | 32% dell'EBIT, **solo se l'EBIT è positivo** |
| **= Utile/perdita d'esercizio** | EBIT - tasse |

> [!info] Due dettagli non banali del modello
> **Tasse:** la formula è `-SE(EBIT<0; 0; EBIT × 32%)`. Se l'EBIT è negativo **non si pagano imposte** (e la perdita resta a perdita). **Ammortamenti:** ogni investimento viene spalmato in **5 quote costanti**, a partire dall'anno in cui è stato sostenuto.

Nel modello i ricavi nascono da tre motori distinti:

- **servizio 1 e servizio 2** → ricavo = numero di **utenti** × **ARPU** (ricavo medio per utente);
- **prodotto 1** → ricavo = **quantità** venduta × **prezzo unitario** (che può crescere negli anni).

---

## 7. Passo 2 — costruire i flussi di cassa

Una volta costruita la prima versione del Conto Economico, si passa ai **flussi di cassa**. Il foglio è organizzato in tre blocchi più le tasse.

**A — Investimenti**

- **uscita per investimenti** (rimando al totale investimenti del Conto Economico);
- **uscita per IVA sugli investimenti** (22%);
- **totale investimenti** (A).

**B — Gestione finanziaria**

- **mezzi propri** versati dai soci (nel modello: 10.000 € in Y1);
- **investimenti da terzi**, cioè i soldi degli investitori;
- **entrata da finanziamento a breve**, **interessi** e **uscita per restituzione** (voci presenti ma vuote nel modello);
- **totale gestione finanziaria** (B).

**C — Gestione operativa**

- **entrate da ricavi** (dal Conto Economico) e **IVA sui ricavi** a debito;
- **costi operativi** in uscita (costi variabili + costi fissi) e **IVA sui costi** a credito;
- **saldo IVA** da versare (solo se il saldo è a debito);
- **totale gestione operativa** (C).

**Dalla gestione al risultato:**

| Voce | Composizione |
|---|---|
| **Flusso di cassa operativo** | A + C |
| **- Tasse** | dal Conto Economico |
| **Flusso di cassa netto** | flusso operativo - tasse |
| **FLUSSO DI CASSA TOTALE** | A + B + C - tasse |
| **FLUSSO DI CASSA CUMULATO** | flusso totale dell'anno + cumulato dell'anno precedente |

```mermaid
graph TD
    A["A — INVESTIMENTI<br/>uscite + IVA 22%"] --> T["FLUSSO DI CASSA<br/>TOTALE"]
    B["B — GESTIONE FINANZIARIA<br/>mezzi propri · investitori<br/>finanziamenti"] --> T
    C["C — GESTIONE OPERATIVA<br/>ricavi - costi<br/>± saldo IVA"] --> T
    TS["- TASSE<br/>IRES e IRAP"] --> T
    T --> CU["FLUSSO CUMULATO<br/>somma progressiva"]
```

**Il blocco IVA.** In fondo al foglio c'è un'area di **controllo dell'IVA**: si sommano l'IVA a credito (su costi e investimenti) e l'IVA a debito (sui ricavi), si calcola il **bilancio annuale** e poi il **bilancio totale**, che **riporta a nuovo** il credito degli anni precedenti. Se il bilancio totale è a credito, l'azienda **non versa nulla** quell'anno; se è a debito, versa la differenza.

> [!warning] La cassa non è l'utile
> Nel modello il **flusso di cassa totale** non coincide mai con l'utile d'esercizio: dentro ci sono **investimenti**, **IVA**, **finanziamenti** e **tempi di incasso**. È esattamente per questo che serve un foglio separato.

---

## 8. L'iterazione: chiudere il cerchio

Il processo **non è lineare**: si fa per **iterazioni successive**.

- Si controlla il risultato finale **"flusso di cassa totale"**.
- Se il risultato è **negativo**, si inseriscono gli importi nelle celle **"investimenti da terzi"** nel **primo e secondo anno**, in modo da ottenere il **flusso di cassa totale positivo**.
- Poi si torna indietro e si **rivedono le ipotesi di ricavi e vendite** nel Conto Economico.

```mermaid
graph TD
    A["1. Ipotesi<br/>su ricavi e vendite"] --> B["2. Conto Economico"]
    B --> C["3. Flussi di cassa"]
    C --> D{"Flusso di cassa<br/>totale positivo?"}
    D -->|Sì| E["Modello coerente:<br/>la richiesta di fondi<br/>è definita"]
    D -->|No| G["Inserisci investimenti<br/>da terzi in Y1 e Y2"]
    G --> C
    D -->|No| H["Rivedi le ipotesi<br/>di ricavi e vendite"]
    H --> A
```

> [!info] Perché è un ciclo e non un calcolo
> Gli **investimenti da terzi** chiudono il cerchio della cassa, ma non rendono il piano credibile: se per stare in piedi servono troppi soldi, il problema non è la cassa, sono **le ipotesi di ricavo**. Per questo l'ultimo passo è sempre tornare al Conto Economico e correggere quantità, prezzi e costi.

---

## 9. Esempio numerico: il modello del file

Il file è già compilato con un caso di esempio: una start-up con **due servizi** (a utenza) e **un prodotto**, che cresce su cinque anni. Valori in **euro**.

| Voce | Y1 | Y2 | Y3 | Y4 | Y5 |
|---|---|---|---|---|---|
| Totale utenti | 12.500 | 42.000 | 85.000 | 137.000 | 188.000 |
| Quantità prodotto 1 | 3.000 | 8.000 | 15.000 | 24.000 | 42.000 |
| **Totale ricavi** | 186.250 | 605.500 | 1.207.500 | 1.939.500 | 2.903.000 |
| Costi variabili | 38.750 | 109.400 | 209.500 | 335.900 | 551.600 |
| Costi fissi operativi | 192.000 | 342.000 | 602.000 | 854.000 | 1.042.000 |
| **EBITDA** | **-44.500** | **154.100** | **396.000** | **749.600** | **1.309.400** |
| Ammortamenti | 31.700 | 135.700 | 135.700 | 135.700 | 135.700 |
| **EBIT** | **-76.200** | **18.400** | **260.300** | **613.900** | **1.173.700** |
| Tasse (32%) | 0 | 5.888 | 83.296 | 196.448 | 375.584 |
| **Utile/perdita** | **-76.200** | **12.512** | **177.004** | **417.452** | **798.116** |
| Investimenti | 158.500 | 520.000 | 0 | 0 | 0 |
| Mezzi propri | 10.000 | — | — | — | — |
| **Investimenti da terzi** | **225.000** | **420.000** | — | — | — |
| **Flusso di cassa totale** | **7.140** | **7.314** | **378.462** | **553.152** | **933.816** |
| **Flusso di cassa cumulato** | **7.140** | **14.454** | **392.916** | **946.068** | **1.879.884** |

**Come si legge il modello:**

- **Y1 è l'anno dell'investimento**: ricavi bassi (186.250 €), costi fissi già alti (192.000 €: personale, canoni, consulenze) → **EBITDA negativo** (-44.500 €). È normale per una start-up.
- **Il break-even operativo arriva in Y2**: l'EBITDA diventa positivo (154.100 €) e l'**EBIT** appena positivo (18.400 €) → prime imposte (5.888 €).
- **Dal Y3 in poi il modello scala**: EBITDA 396.000 → 1.309.400 €, margine EBITDA dal 33% al **45%**, utile da 177.004 a **798.116 €**. Sono i **costi fissi che si diluiscono** sui ricavi che crescono.
- **La cassa resta positiva ogni anno, ma solo grazie ai finanziamenti**: 235.000 € in Y1 (10.000 propri + 225.000 terzi) e 420.000 € in Y2. **Totale fabbisogno da terzi: 645.000 €**. Questo è il numero che finisce nella sezione 12.
- **Il flusso cumulato** non torna mai negativo (7.140 € a fine Y1), quindi il piano **non ha bisogno di altra cassa** oltre ai 645.000 €: è la condizione che il modello cerca.

> [!example] Cosa mostrare all'investitore
> Con questi numeri il messaggio è: *"servono 645.000 € per attraversare i primi due anni; dal Y2 siamo in utile, dal Y3 generiamo cassa e a fine Y5 avremo 1,88 M€ di cassa cumulata"*. La richiesta di fondi non è un numero buttato lì: **esce dal modello**.

---

## 10. Glossario della lezione 16

| Termine | Significato essenziale |
|---|---|
| **Ipotesi di base** | Assunzioni semplificatrici su cui si regge il modello (utili non distribuiti, IVA e imposte liquidate nell'anno, ecc.). |
| **ARPU** | Average Revenue Per User: ricavo medio per utente in un anno. |
| **Conto Economico** | Documento dei ricavi e costi **per competenza**, da cui si ottiene l'utile. |
| **Costi variabili** | Costi proporzionali ai volumi (quantità × costo unitario). |
| **Costi fissi operativi** | Costi che non dipendono dai volumi: personale, canoni, marketing, consulenze. |
| **EBITDA** | Margine operativo lordo: ricavi - costi variabili - costi fissi, prima di ammortamenti, interessi e imposte. |
| **EBIT** | Risultato operativo: EBITDA - ammortamenti. |
| **Ammortamento (D&A)** | Ripartizione del costo di un investimento su più anni (nel modello: 5 quote costanti). |
| **EBIT margin** | EBIT / ricavi: quanto resta in percentuale sui ricavi. |
| **Investimenti (CapEx)** | Uscite per beni durevoli: hardware, software, licenze, sviluppo, pre-serie. |
| **Flusso di cassa operativo** | Cassa generata da investimenti + gestione operativa. |
| **Flusso di cassa totale** | Investimenti + gestione finanziaria + gestione operativa - tasse. |
| **Flusso di cassa cumulato** | Somma progressiva dei flussi totali: dice se la cassa tiene anno per anno. |
| **Fabbisogno finanziario** | Denaro che manca e che va coperto da terzi o da finanziamenti. |
| **Mezzi propri** | Capitale versato dai soci. |
| **Investimenti da terzi** | Capitale apportato dagli investitori (equity). |
| **Finanziamento a breve** | Debito bancario a scadenza ravvicinata, con interessi e restituzione. |
| **Saldo IVA** | Differenza tra IVA a debito (sui ricavi) e IVA a credito (su costi e investimenti). |
| **IRES e IRAP** | Imposte sul reddito e regionali; nel modello un'aliquota unica del **32%**. |
| **TFR** | Trattamento di fine rapporto: nel modello è incluso nei costi di personale. |
| **Break-even** | Il punto in cui i ricavi coprono i costi (nel modello: Y2 sull'EBIT). |
| **Iterazione** | Ciclo CE → cash flow → correzione delle ipotesi, ripetuto finché i numeri sono coerenti. |
| **Quota dell'azienda** | Percentuale di equity data all'investitore in cambio del finanziamento. |

---

> **Collegamento con le lezioni precedenti:** la lezione 14 spiega **che cosa** mettere nella sezione 11 e 12 del Business Plan; questa lezione spiega **come calcolarlo**. La sequenza completa: **idea → modello di business → Canvas → business plan → piano economico-finanziario → richiesta di fondi → pitch deck**.