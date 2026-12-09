# Music Store Business Intelligence

Soluzione di Business Intelligence per un negozio digitale di musica, basata sul dataset Chinook. Il progetto analizza le vendite, i generi musicali più richiesti, i clienti e le performance dei prodotti con Power BI.

## Fase 1: Utilizzo di dbt (data build tool)

### Ruolo di dbt e flusso dei dati in una pipeline

Una pipeline dati segue lo schema ELT: i dati vengono estratti dalla sorgente (Extract), caricati così come sono nel data warehouse (Load) e solo dopo trasformati (Transform). dbt si occupa esclusivamente della fase di trasformazione: non sposta dati, ma esegue query SQL direttamente dentro il data warehouse. Si colloca quindi tra i dati grezzi e gli strumenti di analisi o di reportistica: riceve le tabelle originali, le pulisce, le testa e le riorganizza in tabelle pronte per l'analisi, secondo uno star schema. In questo modo la logica di trasformazione vive in un unico posto, scritta in SQL e versionata con Git (ad esempio su GitHub).

### Modelli di staging

Per prima cosa bisogna dichiarare le tabelle grezze come "source" nel file `sources.yml`. Successivamente, per ogni tabella sorgente si crea un modello di staging con prefisso `stg_`, cioè un file SQL che deve svolgere solo operazioni semplici, come ad esempio rinominare le colonne. Nello staging non vanno inseriti né join né aggregazioni: il suo compito è offrire una versione pulita e uniforme dei dati grezzi.

### Controlli di qualità

dbt permette di definire test, che vengono eseguiti con il comando `dbt test`. Con il comando `dbt build` un test fallito blocca i modelli successivi, così i dati errati non arrivano ai report. I test generici si dichiarano nel file `schema.yml`; i più usati sono:

- `unique`: verifica che una colonna, di solito la chiave primaria, non contenga valori duplicati;
- `not_null`: verifica che una colonna non contenga valori mancanti;
- `relationships`: verifica che ogni valore di una chiave esterna esista nella tabella collegata;
- `accepted_values`: verifica che una colonna contenga solo valori ammessi.

I test personalizzati si scrivono invece come query SQL nella cartella `tests`: la query cerca le righe che violano una regola e il test fallisce se ne trova almeno una.

### Organizzazione e riuso delle trasformazioni

dbt organizza il progetto in cartelle che rappresentano livelli successivi: staging per la pulizia e marts per le tabelle finali destinate all'analisi (tabelle dei fatti e dimensioni). Per collegare i modelli bisogna usare la funzione `ref()`: invece di scrivere il nome fisico di una tabella, si richiama il modello per nome. dbt usa questi riferimenti per costruire automaticamente il grafo delle dipendenze (DAG) ed eseguire i modelli nell'ordine corretto. Il riuso è garantito da diversi meccanismi: un modello di staging va scritto una sola volta e può essere richiamato da tutti i marts che ne hanno bisogno; le macro Jinja permettono di riutilizzare parti di SQL; la materializzazione di un modello (vista o tabella) si cambia con una sola riga di configurazione. Infine, con il comando `dbt docs generate` si ottiene automaticamente la documentazione del progetto, completa di grafo delle dipendenze.

## Fase 2: Importazione e trasformazione con Power Query

### Importazione

Sono state importate in Power Query 9 tabelle in formato CSV del dataset Chinook, direttamente dal sito del dataset ([pagina di download](https://chinook.demodb.dev/downloads/)) tramite il connettore Web (`Csv.Document` + `Web.Contents`). Ogni query legge un file con indirizzo del tipo `https://chinook.demodb.dev/data/csv/chinook.NomeTabella.csv`:

- InvoiceLine;
- Invoice;
- Customer;
- Employee;
- Track;
- Album;
- Artist;
- Genre;
- MediaType.

Le tabelle Playlist e PlaylistTrack sono state escluse perché non servono ai fini dell'analisi di Business Intelligence.

Ogni tabella importata diventa una query di staging con prefisso `stg_`, secondo lo stesso principio dei modelli di staging di dbt. Le query di staging hanno il caricamento disattivato: servono solo come base per le tabelle finali e non compaiono nel modello dati.

### Struttura e tipi di dato

Dopo l'importazione bisogna verificare che ogni colonna abbia il tipo corretto. Tipi assegnati:

- Numero intero -> chiavi (es. InvoiceLineId, InvoiceId, TrackId, CustomerId), Quantity, Milliseconds;
- Valuta (decimale fisso) -> UnitPrice;
- Data -> InvoiceDate;
- Testo -> nomi, titoli, città e paesi.

### Valori mancanti e duplicati

Il controllo dei valori mancanti e dei duplicati è stato fatto con gli strumenti di profilazione di Power Query. Le celle vuote dei CSV sono state trasformate in null. Le colonne con valori mancanti che non servono all'analisi sono state rimosse; è stata mantenuta soltanto Company, usata per creare la colonna TipoCliente: se Company è null il cliente è "Privato", altrimenti è "Azienda".

Su ogni chiave primaria sono stati rimossi gli eventuali duplicati (`Table.Distinct`). Il controllo non ha trovato duplicati: le righe restano 2240 in InvoiceLine, 412 in Invoice, 59 in Customer e 3503 in Track. Non esistono nemmeno righe di fattura ripetute con la stessa coppia fattura/brano. La quantità vale sempre 1 e i prezzi sono solo 0,99 e 1,99, quindi non ci sono valori anomali.

### Colonne rimosse

- Invoice: BillingAddress, BillingCity, BillingState, BillingPostalCode, BillingCountry (il paese del cliente è già in Customer) e Total (ricalcolabile dalle righe di fattura);
- Customer: Address, State, PostalCode, Phone, Fax, Email;
- Employee: tutte le colonne tranne EmployeeId, FirstName, LastName e Title;
- Track: Composer (978 valori mancanti su 3503) e Bytes.

### Principali trasformazioni

Le trasformazioni sono organizzate su due livelli, come in un progetto dbt: le query di staging lavorano su una tabella alla volta e non contengono unioni, mentre i join vengono fatti solo nelle tabelle del modello (fct_Vendite, dim_Brano e dim_Cliente), che combinano le query di staging per costruire lo star schema.

- **Query di staging (`stg_`):** importazione, selezione delle colonne, sostituzione delle celle vuote con null, assegnazione dei tipi, rimozione dei duplicati sulla chiave, conversione di InvoiceDate in data.
- **fct_Vendite:** unione (`Table.NestedJoin` con Inner Join, `JoinKind.Inner`) di stg_InvoiceLine con stg_Invoice su InvoiceId, per portare nella tabella dei fatti la data della fattura e il cliente; colonne rinominate in italiano (IdRigaFattura, IdFattura, DataFattura, IdCliente, IdBrano, PrezzoUnitario, Quantita).
- **dim_Brano:** unioni a catena (`Table.NestedJoin` con Left Outer Join, `JoinKind.LeftOuter`) di stg_Track con stg_Album, stg_Artist, stg_Genre e stg_MediaType, così ogni brano ha in una sola riga album, artista, genere e formato. Le chiavi intermedie (AlbumId, ArtistId, GenreId, MediaTypeId) vengono rimosse dopo l'unione; la colonna Milliseconds viene rinominata in DurataMillisecondi e serve come base per la colonna calcolata DAX DurataMinuti.
- **dim_Cliente:** unione (`Table.NestedJoin` con Left Outer Join, `JoinKind.LeftOuter`) di stg_Customer con stg_Employee su SupportRepId = EmployeeId, per ottenere il nome del referente commerciale; colonne aggiunte Cliente (nome + cognome), Referente e TipoCliente; colonne rinominate in italiano.

Nella tabella dim_Brano sono state aggiunte due colonne calcolate DAX, create nel modello e non in Power Query:

- TipoSupporto, che classifica il brano come Audio o Video in base al formato:
  `TipoSupporto = IF ( CONTAINSSTRING ( dim_Brano[Formato], "video" ), "Video", "Audio" )`
- DurataMinuti, che converte la durata da millisecondi a minuti, arrotondata a due decimali:
  `DurataMinuti = ROUND ( dim_Brano[DurataMillisecondi] / 60000, 2 )`

## Fase 3: Costruzione del modello dati

### Tabelle dei fatti e tabelle dimensionali

La tabella dei fatti contiene gli eventi misurabili, cioè le vendite. Nel dataset Chinook l'evento in questione è la riga di fattura (InvoiceLine): una riga per ogni brano venduto, con prezzo e quantità. Da qui nasce fct_Vendite, arricchita con la data e il cliente presi dalla fattura (Invoice).

Le tabelle dimensionali descrivono il contesto delle vendite:

- dim_Brano: brano, album, artista, genere, formato, tipo di supporto, durata e prezzo di listino; riunisce Track, Album, Artist, Genre e MediaType;
- dim_Cliente: nome, tipo cliente, città, paese e referente commerciale; riunisce Customer ed Employee;
- Calendario: una riga per ogni giorno, con anno, trimestre e mese.

### Chiavi primarie e chiavi esterne

Chiavi primarie:

- fct_Vendite: IdRigaFattura;
- dim_Brano: IdBrano;
- dim_Cliente: IdCliente;
- Calendario: Data.

Chiavi esterne nella tabella dei fatti:

- fct_Vendite[IdBrano] -> dim_Brano[IdBrano];
- fct_Vendite[IdCliente] -> dim_Cliente[IdCliente];
- fct_Vendite[DataFattura] -> Calendario[Data].

IdFattura resta nella tabella dei fatti: non punta a nessuna dimensione, ma serve per contare gli ordini.

### Star Schema

Il modello ha la tabella dei fatti al centro e le tre dimensioni intorno, ognuna collegata direttamente ai fatti:

```
                 dim_Brano
                     |
    dim_Cliente -- fct_Vendite -- Calendario
```

Lo star schema è stato ottenuto unendo in Power Query le tabelle collegate tra loro: per esempio, genere e artista non sono tabelle separate ma colonne di dim_Brano. In questo modo i filtri arrivano ai fatti con un solo passaggio, le formule DAX restano semplici e il modello è più veloce e facile da leggere. Le colonne chiave e tecniche (Id, DurataMillisecondi, NumeroMese, AnnoMeseNum, NumeroGiornoSettimana) sono nascoste nella vista report, così nei grafici si usano solo campi descrittivi e misure.

### Tabella calendario

La tabella Calendario è una tabella calcolata DAX, creata con Modellazione -> Nuova tabella:

```DAX
Calendario =
SELECTCOLUMNS (
    CALENDAR (
        DATE ( YEAR ( MIN ( fct_Vendite[DataFattura] ) ), 1, 1 ),
        DATE ( YEAR ( MAX ( fct_Vendite[DataFattura] ) ), 12, 31 )
    ),
    "Data", [Date],
    "Anno", YEAR ( [Date] ),
    "Trimestre", "T" & QUARTER ( [Date] ),
    "NumeroMese", MONTH ( [Date] ),
    "Mese", FORMAT ( [Date], "mmm" ),
    "AnnoMeseNum", YEAR ( [Date] ) * 100 + MONTH ( [Date] ),
    "MeseAnno", FORMAT ( [Date], "mmm yyyy" ),
    "GiornoSettimana", FORMAT ( [Date], "dddd" ),
    "NumeroGiornoSettimana", WEEKDAY ( [Date], 2 )
)
```

CALENDAR genera una riga per ogni giorno compreso tra due date. Le date estreme si ricavano dalla tabella dei fatti: MIN e MAX su DataFattura trovano la prima e l'ultima vendita, mentre DATE e YEAR le allargano al 1° gennaio del primo anno e al 31 dicembre dell'ultimo (2021-2025). La tabella è quindi continua, senza giorni mancanti, e copre anni interi. SELECTCOLUMNS rinomina la colonna Date generata da CALENDAR in Data e aggiunge le altre colonne.

### Cardinalità e direzione dei filtri

Tutte e tre le relazioni hanno:

- cardinalità molti-a-uno (*:1): molte righe di vendita per uno stesso brano, cliente o giorno, mentre nella dimensione ogni chiave compare una sola volta;
- direzione del filtro incrociato singola: il filtro va dalla dimensione ai fatti (scegliendo un genere si filtrano le vendite di quel genere), non al contrario;
- relazione attiva.

La direzione singola è la scelta consigliata per uno star schema, perché evita ambiguità tra percorsi di filtro e risultati inattesi nelle misure. La verifica si fa nella vista Modello: la linea di relazione mostra 1 sul lato della dimensione, * sul lato dei fatti e una sola freccia rivolta verso fct_Vendite.

## Fase 4: Creazione delle misure DAX

Tutte le misure sono salvate nella tabella fct_Vendite e organizzate in quattro cartelle di visualizzazione (Area vendite, Area prodotti, Area clienti, Area temporale). La misura di base è Ricavi Totali e quasi tutte le altre la riutilizzano, così il calcolo del ricavo è scritto in un solo punto.

### Area vendite

```DAX
Ricavi Totali = SUMX(fct_Vendite, fct_Vendite[PrezzoUnitario] * fct_Vendite[Quantita])

Numero Ordini = DISTINCTCOUNT(fct_Vendite[IdFattura])

Brani Venduti = SUM(fct_Vendite[Quantita])

Valore Medio Ordine = DIVIDE([Ricavi Totali], [Numero Ordini])
```

- Ricavi Totali: ricavo complessivo, ottenuto moltiplicando prezzo e quantità per ogni riga di vendita e sommando i risultati (iteratore SUMX).
- Numero Ordini: numero di fatture (ordini) distinte.
- Brani Venduti: numero totale di brani venduti.
- Valore Medio Ordine: ricavo medio per ordine.

### Area prodotti

```DAX
Brani Distinti Venduti = DISTINCTCOUNT(fct_Vendite[IdBrano])

% Catalogo Venduto = DIVIDE([Brani Distinti Venduti], COUNTROWS(dim_Brano))

Quota Ricavi % =
VAR RicaviSelezione =
    CALCULATE([Ricavi Totali], ALLSELECTED(dim_Brano))
RETURN
    DIVIDE([Ricavi Totali], RicaviSelezione)

Ricavi Video = CALCULATE([Ricavi Totali], dim_Brano[TipoSupporto] = "Video")
```

- Brani Distinti Venduti: numero di brani diversi venduti almeno una volta.
- % Catalogo Venduto: quota del catalogo che ha generato almeno una vendita.
- Quota Ricavi %: peso percentuale di un genere, artista o formato sui ricavi della selezione corrente (variabile + CALCULATE).
- Ricavi Video: ricavi generati dai contenuti video (CALCULATE con filtro).

### Area clienti

```DAX
Clienti Attivi = DISTINCTCOUNT(fct_Vendite[IdCliente])

Spesa Media per Cliente = AVERAGEX(VALUES(fct_Vendite[IdCliente]), [Ricavi Totali])

Ordini per Cliente = DIVIDE([Numero Ordini], [Clienti Attivi])

Ricavi Clienti Azienda = CALCULATE([Ricavi Totali], dim_Cliente[TipoCliente] = "Azienda")
```

- Clienti Attivi: numero di clienti che hanno effettuato almeno un acquisto.
- Spesa Media per Cliente: spesa media per cliente, ottenuta calcolando i ricavi di ogni cliente e facendone la media (iteratore AVERAGEX).
- Ordini per Cliente: numero medio di ordini per cliente.
- Ricavi Clienti Azienda: ricavi generati dai clienti business (CALCULATE con filtro).

### Area temporale

```DAX
Ricavi Anno Precedente = CALCULATE([Ricavi Totali], SAMEPERIODLASTYEAR(Calendario[Data]))

Variazione YoY = IF(NOT ISBLANK([Ricavi Anno Precedente]), [Ricavi Totali] - [Ricavi Anno Precedente])

Crescita YoY % =
VAR RicaviPrecedenti = [Ricavi Anno Precedente]
RETURN
    IF(NOT ISBLANK(RicaviPrecedenti), DIVIDE([Ricavi Totali] - RicaviPrecedenti, RicaviPrecedenti))

Giorni con Vendite = DISTINCTCOUNT(fct_Vendite[DataFattura])
```

- Ricavi Anno Precedente: ricavi dello stesso periodo dell'anno precedente.
- Variazione YoY: differenza assoluta tra ricavi correnti e ricavi dell'anno precedente.
- Crescita YoY %: crescita percentuale rispetto all'anno precedente (variabile).
- Giorni con Vendite: numero di giorni in cui c'è stata almeno una vendita.
