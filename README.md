# ReUso · Dai dati sparsi alle prime decisioni di marketing in 90 giorni

**In breve:** ReUso non ha bisogno di nuovi strumenti per capire perché i clienti online non tornano. Prima deve raccogliere quattro dati che oggi perde (email in cassa, costo e stato degli articoli, link tracciati, cambi di prezzo) e leggerli ogni mese in una dashboard costruita sulle sue tre domande di business. Al giorno 90 avrà baseline verificate e i primi segnali di tre test.

*Group project for the start2impact Master in Data Science, Analytics and AI Agents: a 90-day data strategy for a second-hand retailer, with KPIs, a four-tab dashboard wireframe and an audit of four AI tools. Graded 460/500.*

`Data strategy` `KPI tree` `Dashboard wireframe` `Roadmap a 90 giorni` `Audit di strumenti AI`

![Scheda 01 della dashboard: una vista per ogni possibile causa del basso riacquisto](immagini/dashboard-1-riacquisto.png)

## Il problema

ReUso vende usato certificato a Bologna: 3 negozi ed e-commerce Shopify dal 2021, 22 persone, €2,1M di fatturato (€1,37M in negozio, €730K online).

- **Pochi clienti online tornano:** il riacquisto entro 180 giorni è al **16%**, contro il 25-35% indicato per aziende simili.
- **I due canali vendono cose diverse:** l'elettronica è il 51% delle vendite online e il 19% di quelle in negozio, cioè **32 punti** di differenza. Se le quote sono sul fatturato, l'elettronica online vale circa €372K, più di quella venduta nei tre negozi insieme (€260K).
- **I prezzi sono decisi a occhio:** nel primo controllo, smartphone (+9,5% sul mercato) e tablet (+10,1%) restano online 38 e 44 giorni, mentre cuffie (−6,7%) e console (+4,0%) si vendono in 12 e 21. Sono solo 4 prodotti: un segnale, non una prova.
- **I dati ci sono ma non si parlano:** Shopify e Lightspeed non vengono esportati né uniti, gli scontrini non hanno dati del cliente e il costo d'acquisto non è registrato.

## Albero dei KPI

**Obiettivo:** passare da decisioni prese a occhio a decisioni misurate, entro 90 giorni.

| Domanda di business | KPI guida | Baseline | Metriche di supporto | Come si legge |
| --- | --- | --- | --- | --- |
| **01** Quali fattori possono spiegare il basso tasso di riacquisto online? | Riacquisto online entro 180 giorni | 16% | Riacquisto a 30 e 90 giorni; per categoria del primo ordine, mese del primo acquisto e fonte; motivi dal sondaggio | Deve salire; l'obiettivo a 12 mesi si fissa al giorno 90 |
| **02** Perché i clienti acquistano categorie diverse online e nei negozi? | Differenza di quota per categoria tra i canali, in punti | Elettronica +32, casa −12, libri −10, giochi −10 | Quote e fatturato per canale; conversione online per categoria (sito: 1,8%); clienti in entrambi i canali | KPI di lettura: dice dove guardare, non se va bene o male |
| **03** Quali prodotti restano invenduti troppo a lungo e quando conviene intervenire? | Quota di prodotti venduti entro 30 giorni dalla pubblicazione | Da calcolare nei primi 30 giorni | Quota venduta nei giorni 31-60 e 61-90; capitale fermo oltre 90 giorni; scostamento dal prezzo di mercato | Semaforo prezzi: rosso oltre +5% sul mercato, giallo oltre −5%, verde entro ±5% |

- **Salute dei dati:** quattro KPI operativi dicono se la raccolta procede: scontrini con email del cliente, articoli con costo e stato, link con UTM, cambi di prezzo registrati. Oggi sono a 0%, tranne i link con UTM, da verificare.
- **Tipo di analytics:** oggi serve analisi descrittiva in tutte e tre le aree. Il passo successivo è predittivo per il riacquisto e prescrittivo, con test, per canali e prezzi.

## La dashboard: una scheda per ogni domanda

È un wireframe concettuale per Looker Studio. Sotto ogni grafico c'è la decisione che supporta; i riquadri tratteggiati si riempiono con i dati dei primi 30 giorni e non sono risultati.

| Scheda | A cosa serve |
| --- | --- |
| **Sintesi** | I 3 KPI guida, la salute dei dati e il registro delle decisioni del mese |
| **01 Riacquisto** | Una vista per ogni possibile causa del 16%: categoria, mese del primo acquisto, fonte, motivi dal sondaggio (immagine in alto) |
| **02 Canali** | Quale canale si muove quando la differenza di quota cambia, e quanto vale in euro |
| **03 Prezzi** | Dove la merce si ferma e quando ribassare |

![Sintesi della dashboard](immagini/dashboard-0-sintesi.png)

![Scheda 02 della dashboard: canali](immagini/dashboard-2-canali.png)

![Scheda 03 della dashboard: prezzi](immagini/dashboard-3-prezzi.png)

## Roadmap a 90 giorni

| Giorni 1-30 · Mettere ordine | Giorni 31-60 · Rendere visibile | Giorni 61-90 · Decidere e testare |
| --- | --- | --- |
| Export di Shopify e Lightspeed, pulizia con una procedura scritta, dizionario dei KPI, verifica del 16% e calcolo delle baseline. Avvio di 4 raccolte: email in cassa, UTM, costo e stato, registro prezzi. | Dashboard mensile in Looker Studio, segmenti della newsletter, Test 01 (email 30 giorni dopo il primo ordine a metà dei nuovi clienti), sondaggio ai clienti dormienti, prezzi dei concorrenti. | Prima lettura del Test 01, Test 02 (più articoli online in una categoria forte in negozio), Test 03 (ribasso sui tablet: −5% dopo 30 giorni, −10% dopo 45), primo incrocio tra email di cassa e clienti Shopify, obiettivi a 12 mesi. |

Al giorno 90 si leggono **primi segnali**, non verdetti: il riacquisto a 180 giorni si vedrà più avanti. Il piano è affidato alla responsabile marketing, con una persona del team per circa 4 ore a settimana.

## Audit AI: quale strumento usare

Quattro strumenti (ChatGPT, Claude, Gemini e Gemini Notebook) sono stati messi alla prova su due compiti della strategia, con dataset **sintetici** che replicano gli export di Shopify e una soluzione nota in anticipo.

- **Esito:** tutti calcolano correttamente i KPI, con differenze nei dettagli: un arrotondamento sbagliato, alcuni conteggi e totali errati, un ordinamento impreciso. ChatGPT è risultato il più preciso, ma le differenze sono contenute.
- **Raccomandazione:** Gemini in Google Workspace (Business Standard, circa $28 al mese per 2 utenti) per chi cura i dati, perché lavora dentro il foglio master; Gemini Notebook, gratuito, per sondaggi e recensioni.
- **Alternativa:** senza Workspace, ChatGPT (Business) o Claude (Team), equivalenti per correttezza ma più costosi e senza integrazione nel foglio.
- **Regola comune:** nessun dato personale dei clienti negli strumenti AI; nome ed email vanno sostituiti con un codice.

## Quindi?

- **Il primo mese non produce insight, produce dati affidabili.** Senza pulizia i KPI escono sbagliati senza alcun errore visibile: una cliente che usa due email diverse diventa due clienti, e il riacquisto risulta più basso del vero.
- **Prima di usare l'AI si guarda se Shopify ha già il report.** Riacquisto per gruppi di clienti e velocità di vendita sono già nei report nativi; l'AI serve per 6 compiti precisi, sempre con un controllo umano.
- **Ogni test ha un termine di confronto,** un gruppo di controllo o il periodo prima del test, così al giorno 90 si capisce se ha funzionato l'azione o se è cambiato il mercato.
- **Cosa farei dopo:** riempire la dashboard con i dati dei primi 30 giorni e fissare gli obiettivi a 12 mesi partendo dalle baseline vere.

## Dopo il feedback del docente

Il docente ha chiesto due miglioramenti, che ho applicato nella versione portfolio:

1. **Dashboard più legata alle domande di business:** ora c'è una scheda per domanda, e sotto ogni grafico la decisione che supporta.
2. **Un metodo d'uso dell'AI, non solo gli errori trovati:** una nuova slide con quattro regole (dove usarla, cosa delegare, come scrivere i prompt, controlli sempre umani), ognuna nata da un errore reale del progetto.

![Quattro regole per usare l'AI in ReUso](immagini/metodo-uso-ai.png)

Il dettaglio, con il prima e il dopo, è in [dopo-il-feedback.md](dopo-il-feedback.md).

## Il gruppo e il mio contributo

| Parte | Autore |
| --- | --- |
| Brief analitico: domande di business, mappa delle fonti, qualità dei dati, KPI guida | Francesco Dragone |
| **Strategia dati: data journey, tipo di analytics, dashboard, KPI operativi, roadmap, compiti per l'AI** | **Dario Longo** |
| Audit AI e dataset sintetici delle prove | Piergiorgio Politi |
| Riflessione sull'AI e presentazione | Tutto il gruppo |
| Versione portfolio: dashboard in 4 schede e slide sul metodo | Dario Longo |

Il materiale del gruppo è pubblicato con il consenso di Francesco Dragone e Piergiorgio Politi.

## Uso dell'AI

- **Cosa ha fatto l'AI:** Claude mi ha aiutato a strutturare e scrivere la strategia, a controllare la coerenza tra brief, strategia e audit e a disegnare i wireframe della dashboard. Nell'audit, l'AI ha generato i dataset sintetici delle prove.
- **Cosa ho deciso e verificato io:** le scelte della strategia (cosa misurare e come, le soglie, l'ordine della roadmap, cosa togliere) e ogni numero, ricalcolato sui dati della traccia. Un test costruito con l'AI su dati inventati è stato tolto, perché poteva sembrare una misura di ReUso.

## Strumenti

- **Usati nel progetto:** Claude, ChatGPT, Gemini e Gemini Notebook (audit su dati sintetici).
- **Proposti a ReUso:** Shopify e Lightspeed come fonti, Google Sheets come foglio master, Looker Studio per la dashboard, UTM per tracciare i link.

## Cosa c'è nel repo

| File | Contenuto |
| --- | --- |
| [Versione portfolio](presentazione/reuso-strategia-dati-versione-portfolio.pdf) | 27 slide; la strategia dati è alle slide 12-21 |
| [Versione consegnata](presentazione/reuso-strategia-dati-versione-consegnata.pdf) | 25 slide, quella valutata 460/500 |
| [dopo-il-feedback.md](dopo-il-feedback.md) | Feedback del docente e modifiche, con il prima e il dopo |
| [immagini](immagini) | Le 4 schede della dashboard e la slide sul metodo |

**Lettura in 5 minuti:** nella versione portfolio, slide 12-13 (data journey e pulizia dei dati), 15-18 (dashboard) e 20 (roadmap).

## Contesto

Progetto di gruppo "Costruisci una strategia dati" del Master start2impact in Data Science, Analytics e Agenti AI, consegnato a novembre 2026 e valutato 460/500. ReUso e i suoi numeri vengono dalla traccia del caso di studio; i dataset dell'audit sono interamente sintetici e non rappresentano clienti reali.

## Autore

**Dario Longo**, Data Analyst in formazione · Master start2impact<br>
[LinkedIn](https://www.linkedin.com/in/dariolongo1) · [GitHub](https://github.com/dariolongo-data) · [Email](mailto:dariolongo1@gmail.com)
