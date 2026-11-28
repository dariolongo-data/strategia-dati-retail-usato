# Dopo il feedback del docente

Il progetto è stato valutato **460/500**. Qui riassumo i due suggerimenti del docente e come li ho applicati nella versione portfolio. Le altre slide sono identiche a quelle consegnate.

[← Torna al README](README.md)

## 1. Dashboard e domande di business

**Il feedback, in sintesi:** la dashboard era ben strutturata, ma non sempre collegata in modo esplicito alle domande di business. Per esempio, il riacquisto per categoria del primo ordine non diceva quale decisione permetteva di prendere. Suggerimento: una scheda per ogni domanda, con i soli KPI necessari per rispondere.

**Cosa ho cambiato:**

| Prima (versione consegnata) | Dopo (versione portfolio) |
| --- | --- |
| Una pagina con 3 KPI, due approfondimenti, la tabella dei prezzi e la salute dei dati | Una sintesi più una scheda per ogni domanda di business, che si apre con la domanda |
| Grafici senza la decisione che supportano | Sotto ogni grafico una riga "Serve a decidere: …" |
| Area 01: una sola vista, per categoria del primo ordine | Area 01: una vista per ognuna delle 4 cause ipotizzate nel brief (categoria, mese del primo acquisto, fonte, motivi dal sondaggio) |
| I test erano solo nella roadmap | Ogni scheda mostra il suo test e come si legge l'esito |
| Tabella dei prezzi con 8 colonne | Tabella con le sole colonne necessarie; tempi di vendita e merce ferma hanno un grafico proprio |
| Nessun legame con la riunione mensile | Registro "Decisioni del mese": decisione, responsabile e verifica il mese dopo |

**Prima:** una pagina per tutto.

<img src="immagini/prima-dashboard-una-pagina.png" alt="Dashboard della versione consegnata, su una sola pagina" width="600">

**Dopo:** quattro schede. Qui la scheda 01; le altre sono nel [README](README.md).

![Scheda 01 della dashboard: riacquisto](immagini/dashboard-1-riacquisto.png)

**Cosa ho imparato:** una dashboard parte dalle domande, non dai dati disponibili. Se sotto un grafico non riesco a scrivere quale decisione supporta, il grafico va tolto.

## 2. Riflessione sull'uso dell'AI

**Il feedback, in sintesi:** buoni gli esempi concreti di errori dell'AI, ma mancava un passaggio su come usarla al meglio: in quali fasi, cosa delegare, come scrivere i prompt e quali controlli tenere sempre sotto supervisione umana.

**Cosa ho cambiato:** una nuova slide, la 27, con quattro regole. Ognuna indica l'errore del progetto da cui è nata.

| Regola | Nata da |
| --- | --- |
| **Dove usarla:** nei compiti ripetitivi della roadmap, dopo aver verificato se Shopify ha già il report | Shopify calcolava già da solo coorti e velocità di vendita |
| **Cosa delegare:** il lavoro con regole scritte, non le scelte su KPI, soglie, prezzi e test | Una baseline proposta in giorni per un KPI in percentuale |
| **Come scrivere i prompt:** formula del KPI, divieto di inventare numeri, ipotesi dichiarate, una modifica per volta | Un'ipotesi non dichiarata sui giorni di esposizione degli articoli |
| **Controlli sempre umani:** verifica su un caso noto, nessun fatto sul cliente da dati inventati, revisione incrociata | Le foto indicate come motivo di abbandono, prese dalle recensioni inventate |

![Quattro regole per usare l'AI in ReUso](immagini/metodo-uso-ai.png)
