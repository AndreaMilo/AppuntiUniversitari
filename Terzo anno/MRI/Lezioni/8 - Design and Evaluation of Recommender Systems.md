Dal punto di vista dei fornitori di servizi (*service provider*), gli obiettivi principali che spingono a implementare un **Recommender System** sono due:
- **Persuasione**
- **Predizione**

La **persuasione** punta a far vendere più prodotti (specialmente quelli legati a un pagamento diretto per il servizio) oppure a incrementare la fidelizzazione dei clienti (*customer retention*), ad esempio spingendo l'utente a sottoscrivere un abbonamento che offre funzionalità migliori rispetto a un servizio già funzionante di base. Questi obiettivi si raggiungono solo se vengono raccomandati oggetti (*item*) realmente significativi per il profilo dell'utente.

La **predizione**, invece, consiste nello studiare le caratteristiche dell'utente per prevederne il comportamento, anche al fine di anticiparne le scelte senza mostrare necessariamente una raccomandazione esplicita. Ciò serve ad esempio ad aumentare la quota di mercato (*share*) di determinati oggetti — come avviene con la spedizione veloce di Amazon Prime per i prodotti la cui domanda è già prevista dal sistema — facendo così crescere l'interesse e l'affezione verso il servizio o l'applicazione, in modo che l'utente sia portato a rinnovare l'abbonamento.

La predizione si articola quindi in tre ambiti operativi:
- **Dimensionamento (*Sizing*):** stabilire quanti articoli tenere in magazzino per soddisfare la domanda prevista.
- **Definizione dei prezzi (*Pricing*):** calibrare prezzi e spazi commerciali in base al pubblico atteso (ad esempio, durante un programma seguito da molte persone, inserire una pubblicità che otterrà sicuramente un elevato *share*).
- **Marketing:** comprendere meglio ciò che l'utente desidera.
## Come misurare un Recommender System
Il successo a livello aziendale di un sistema di raccomandazione si misura in modo:
- **Diretto:** tramite il **tasso di conversione** (*conversion rate*), ovvero quanto si è venduto grazie al sistema di raccomandazione, definito come il rapporto tra il numero di vendite concluse grazie alle raccomandazioni e il numero totale di raccomandazioni mostrate.
- **Indiretto:** tramite il **fattore di incremento** (*lift factor*), osservando l'aumento complessivo delle vendite; se prima si vendeva $x$ e ora si vende $x+k$ (con $k > 0$), allora il *recommender* ha funzionato.

Dal **lato utente**, invece, un sistema di raccomandazione permette di:
- trovare alcuni oggetti (*item*) validi;
- individuare tutti gli oggetti rilevanti consigliabili;
- trovare un pacchetto (*bundle*) o una sequenza ordinata di prodotti;
- comprendere se uno specifico oggetto soddisfi effettivamente il proprio interesse;
- ecc.
## Come funziona un Recommender System
![[Pasted image 20261209164634.png|542]]
Come mostrato nello schema, il sistema riceve in ingresso le **interazioni tra utenti e contenuti** (*signals*), i **dati demografici degli utenti** e i **metadati dei contenuti** per generare le raccomandazioni attraverso diverse famiglie di algoritmi:
![[Pasted image 20261209164744.png]]
Gli algoritmi **non personalizzati** sono basati tipicamente sulla **popolarità**, proponendo quindi a tutti gli utenti gli oggetti più famosi.
Quelli **personalizzati**, invece, li abbiamo già affrontati nella lezione 7 (vedi anche il [[7 - Information Filtering e Recomander System.pdf|PDF della lezione 7]]).
### Lo spazio di progettazione (*Design Space*)
Essendo a tutti gli effetti un prodotto software, un *Recommender System* presenta sia **requisiti funzionali** sia **requisiti non funzionali**:
- I **requisiti funzionali** riguardano gli obiettivi e le finalità che il sistema deve raggiungere.
- I **requisiti non funzionali** riguardano invece aspetti qualitativi e architetturali del sistema, come l'adattabilità, il tempo di risposta, la scalabilità, le prestazioni (*performance*) e la sicurezza.
#### Requisiti non funzionali
- **Adattabilità (*Adaptability*):** è la capacità di reagire tempestivamente ai cambiamenti che riguardano le preferenze degli utenti, la disponibilità degli oggetti (*item*) e i parametri contestuali. Viene misurata in termini di **qualità delle raccomandazioni** per nuovi utenti, oggetti, segnali di interazione e contesti, e dipende dall'efficienza sia della **fase di addestramento** (*training phase*) sia della **fase di raccomandazione online** (*online recommendation phase*). Il sistema deve infatti conoscere l'utente e sapersi adattare alle sue evoluzioni: per questo motivo la **qualità** è un aspetto centrale.
- **Tempo di risposta (*Response Time*):** è fondamentale per non perdere clienti. Al momento della ricerca o dell'apertura della pagina, la risposta deve arrivare entro circa **3 secondi**: diversi studi dimostrano infatti che oltre questa soglia l'utente perde interesse, trasformando un potenziale cliente in un utente insoddisfatto propenso a dare un feedback negativo.
- **Scalabilità (*Scalability*):** come già visto nelle lezioni precedenti, è essenziale per riuscire a sostenere un numero elevato di utenti collegati contemporaneamente, mantenendo il servizio stabile e senza latenze. Può essere misurata come il **numero massimo di raccomandazioni online che il sistema riesce a eseguire al secondo**.

>[!NOTE] Tempo di risposta vs Scalabilità
>Un basso tempo di risposta **non è né necessario né sufficiente** per garantire la scalabilità:
>- Un *Recommender System* con tutta la logica integrata **lato client** (*client-side*) può impiegare $100\text{ ms}$ per fornire raccomandazioni indipendentemente dal numero di utenti (**scalabile**).
>- Un *Recommender System* con tutta la logica **lato server** (*server-side*) potrebbe richiedere appena $10\text{ ms}$ per servire un singolo utente, ma arrivare a impiegare $10\text{ s}$ per raccomandare contenuti a $1000$ utenti contemporaneamente (**non scalabile**).

- **Prestazioni (*Performance*):** a livello infrastrutturale è importante disporre di CPU, memoria e spazio di archiviazione (*storage*) dimensionati in modo ottimale, così da far girare il servizio online in maniera fluida e senza problemi di sistema.
- **Sicurezza e privacy:** la **sicurezza** va gestita in modo molto delicato. Concedere a un *Recommender System* accesso indiscriminato a tutti i comparti e dati aziendali porterebbe ad anomalie, errori operativi e, nei sistemi moderni che si appoggiano a un **LLM**, a un aumento incontrollato del consumo e del costo dei **token**, col rischio di esaurirli e lasciare il servizio bloccato in attesa a livello aziendale. Una solida sicurezza aumenta inoltre la **robustezza agli attacchi** esterni. Sul fronte della **privacy**, solo determinate tipologie di informazioni sull'utente possono essere raccolte e memorizzate, altrimenti si incorre in violazioni normative. Bisogna prestare molta attenzione perché le regole variano da software a software e da paese a paese in base alle leggi sulla privacy: ad esempio, se un utente ritiene che i propri dati siano a rischio, può richiedere (come previsto anche dalla legislazione statunitense, oltre che europea) la comunicazione o la rimozione di tali dati.
#### Dominio
La progettazione di un *Recommender System* varia sensibilmente a seconda del **dominio applicativo**: ad esempio, un sistema di raccomandazione per generi alimentari non dovrebbe continuare a consigliare un prodotto che risulta esaurito.

Un'altra forte dipendenza dal dominio riguarda **il modo in cui gli oggetti vengono generati e cambiano con il passare del tempo**: nel caso delle notizie (*news*), ad esempio, un articolo perde rapidamente attualità col passare del tempo e non ha senso continuare a riproporlo quando è ormai datato.

Anche il **contesto** dipende strettamente dal dominio: per esempio, filtrare o raccomandare un ristorante dipende da molteplici fattori contestuali, come l'orario, la compagnia, il luogo in cui ci troviamo e così via.
### Perché abbiamo bisogno di raccogliere i feedback
La raccolta dei feedback (*rating elicitation*) è fondamentale soprattutto per affrontare il problema dell'**avvio a freddo** (*cold start*), declinandosi secondo due obiettivi principali:
- **Utilità per la community:** si sollecitano valutazioni per gli oggetti che ne possiedono ancora poche (*item cold start*). Raccogliendo questi dati, l'algoritmo impara a individuare correlazioni tra i prodotti (ad esempio comprendendo che a un utente a cui piace $A$ probabilmente piacerà anche $B$), migliorando così il servizio per l'intera piattaforma.
- **Profilazione del nuovo utente:** si sollecitano valutazioni dai nuovi iscritti (*user cold start*) per acquisirne rapidamente le preferenze iniziali. A questo scopo possono essere poste domande su prodotti molto **popolari**, poiché è più probabile che l'utente li abbia già visti o li conosca rispetto ad altri; una volta raccolte queste informazioni, l'algoritmo può eseguire la fase di **raccomandazione** applicando le relative regole (ad esempio: se emerge che a Paolo piacciono i film di fantascienza, *sci-fi*, i suggerimenti si baseranno su quel genere).

A questa ricerca di informazioni e preferenze si possono affiancare due diverse modalità di raccolta:
- **Feedback espliciti:** richieste dirette rivolte all'utente, come il gradimento tramite stelle, le recensioni o i commenti in testo libero (da cui estrarre informazioni testuali per comprendere il giudizio espresso sul prodotto), ecc.
- **Feedback impliciti:** segnali dedotti indirettamente dal comportamento dell'utente, come gli acquisti effettuati.

Si può notare quindi che il processo di raccolta delle preferenze (*elicitation*) dipende sia dagli **obiettivi** (*community* vs *nuovo utente*) sia dalle **strategie** adottate (*feedback espliciti* vs *impliciti*).

Anche la scelta della migliore **scala di valutazione** (*rating scale*) — ad esempio una scala discreta a 5 o a 10 valori, un giudizio testuale oppure una scelta binaria — non è banale: esistono studi specifici per individuare la scala più efficace da adottare sulla singola piattaforma attraverso degli **A/B test**, proponendo a diversi gruppi di utenti, vari modelli di valutazione e osservando come interagiscono con ciascuno di essi.

![[Pasted image 20261209180511.png]]
## Qualità di un Recommender System
La qualità di un sistema di raccomandazione è fondamentale e si articola su quattro livelli:
- **Qualità dei dati (*Data quality*):** bontà e completezza dei metadati degli oggetti e delle informazioni del profilo utente.
- **Qualità degli algoritmi:** corretto funzionamento ed efficacia dei modelli di raccomandazione.
- **Qualità della presentazione:** modo in cui i suggerimenti vengono mostrati e offerti all'interazione con l'utente.
- **Qualità percepita (*Perceived quality*):** valore e soddisfazione effettivamente percepiti dall'utente finale.

I primi due livelli, da soli, non sono però sinonimo di ottimi risultati: la presentazione e l'interazione rappresentano infatti una componente decisiva, che incide per circa il **45%** sul successo complessivo del prodotto. Anche in presenza di un algoritmo molto efficace, se le raccomandazioni vengono presentate male l'utente finirà comunque per abbandonare il sito.
### Indicatori della qualità di un Recommender System
- **Rilevanza (*Relevance*):** indica quanto gli oggetti consigliati piacciano effettivamente all'utente e quanto risultino interessanti rispetto al suo profilo.
- **Copertura (*Coverage*):** misura la porzione del catalogo che il sistema riesce a consigliare. Una copertura del catalogo bassa rappresenta uno svantaggio, perché porta a proporre sempre gli stessi articoli impedendo di valorizzare e vendere il resto dei prodotti disponibili.
- **Diversità (*Diversity*):** misura quanto siano vari tra loro i suggerimenti proposti. È chiaro, ad esempio, che se a un utente piacciono i primi tre capitoli (o volumi) di un libro sarà già interessato ai successivi; consigliare invece oggetti diversi tra loro ma affini a quel genere risulta molto più utile, perché offre una scelta più ampia.
- **Serendipità (*Serendipity*):** la capacità di sorprendere positivamente l'utente, permettendogli di cercare qualcosa e imbattersi in un altro contenuto sconosciuto ma ancora più interessante.
- **Stabilità (*Stability*):** coerenza delle predizioni e dei suggerimenti forniti dal sistema nel tempo.
- ecc.
### Compromessi progettuali (*Design Trade-offs*)
Nella progettazione di un sistema di raccomandazione emerge una tensione fondamentale:
- da un lato, il sistema deve raccogliere informazioni sufficienti per apprendere le preferenze dell'utente e migliorare l'utilità delle raccomandazioni;
- dall'altro, raccogliere informazioni comporta un onere (*burden*) per l'utente e può influire negativamente sulla sua esperienza d'uso (*user experience*).

![[Pasted image 20261209182020.png]]
Occorre quindi trovare un equilibrio (*trade-off*) tra la **qualità delle raccomandazioni** e diversi fattori di costo:
- lo **sforzo richiesto per la raccolta dei feedback** (*elicitation effort*);
- il **costo di arricchimento dei dati** (*cost of data enrichment*);
- la **complessità computazionale** (*computational complexity*);
- ecc.
#### Esempio: lunghezza del profilo vs soddisfazione dell'utente
Questo esperimento mostra concretamente il compromesso tra la **quantità di informazioni richieste all'utente** (*profile length*, ovvero il numero di oggetti da valutare nella fase iniziale di profilazione) e la **soddisfazione percepita**.

![[Pasted image 20261209182105.png|616]]![[Pasted image 20261209182120.png|618]]
Osservando i primi due grafici messi a confronto (ed evidenziati dalle frecce nella seconda immagine), emergono due andamenti opposti al crescere della lunghezza del profilo (*profile length*):
- **Accuratezza (*Accuracy*, grafico a sinistra — freccia verde in salita):** confrontando diversi algoritmi (*PureSVD*, *AsySVD* e *DirectContent*), all'aumentare del numero di valutazioni fornite dall'utente (da $5$ fino a $40$) l'accuratezza delle raccomandazioni **aumenta**, crescendo rapidamente tra $5$ e $15$-$20$ oggetti per poi stabilizzarsi gradualmente (rendimenti decrescenti).
- **Soddisfazione per il processo di raccolta (*Satisfaction of the elicitation process*, grafico a destra — freccia rossa in discesa):** chiedendo all'utente di valutare più oggetti (passando da un profilo di $5$ a uno di $10$ elementi), la soddisfazione verso la fase di inserimento dei feedback **cala sensibilmente** (la mediana su scala $1$-$5$ scende da $3$ a $2$), poiché aumenta la fatica e il fastidio percepito dall'utente (*burden*).

![[Pasted image 20261209182142.png|599]]![[Pasted image 20261209182158.png|571]]
Valutando infine la **soddisfazione globale** (*Global satisfaction*) dell'utente con l'algoritmo *PureSVD* al variare della lunghezza del profilo ($5$, $10$ e $20$ valutazioni), si ottiene un caratteristico **andamento a campana** (evidenziato dalla curva arancione):
- **Profilo corto ($5$ oggetti):** lo sforzo richiesto all'utente è minimo, ma le informazioni raccolte sono ancora poche e le raccomandazioni risultano meno accurate, portando a una soddisfazione complessiva moderata (mediana intorno a $3.6$).
- **Lunghezza ottimale ($10$ oggetti):** si raggiunge il **picco di soddisfazione globale** (mediana pari a $4$), poiché l'accuratezza cresce in modo netto senza ancora affaticare eccessivamente l'utente.
- **Profilo lungo ($20$ oggetti):** nonostante l'accuratezza algoritmica sia leggermente più alta rispetto al caso con $10$ oggetti, lo sforzo eccessivo richiesto nella fase di profilazione penalizza l'esperienza d'uso e fa **scendere nuovamente la soddisfazione globale** (mediana di nuovo intorno a $3.6$).

>[!NOTE] Conclusione
>Massimizzare la sola **accuratezza algoritmica** non equivale a massimizzare la **soddisfazione complessiva dell'utente**: oltre una certa soglia (nell'esempio $10$ valutazioni), il peso imposto all'utente per raccogliere nuovi feedback supera il piccolo guadagno marginale nella qualità delle predizioni.

## Valutazione di un Recommender System
Dal punto di vista della valutazione, è possibile testare un **Recommender System** secondo due approcci principali:
- **Offline:** valutazione basata sul sistema tramite un dataset storico (senza il coinvolgimento attivo degli utenti in tempo reale), facendo uso di dati raccolti in precedenza da utenti reali, seppur resi anonimi.
- **Online:** valutazione effettuata tramite l'utilizzo diretto da parte degli utenti mentre il servizio è attivo e funzionante (un esempio sono le playlist personalizzate di Spotify che, a seconda che vengano ascoltate o meno dall'utente per cui sono state generate, permettono di raccogliere dati sull'efficacia dei suggerimenti). Questo tipo di valutazione è ovviamente più complesso, poiché richiede un sistema già operativo e un numero elevato di utenti attivi.
### Valutazione online
Interagendo con un sistema funzionante — che fornisce raccomandazioni sulla base di algoritmi precedentemente testati — l'utente produce informazioni utili alla valutazione in modo:
- **Esplicito:** tramite sondaggi e interviste.
- **Implicito:** tramite l'analisi dei log di interazione.

Un'altra metodologia di sperimentazione online è rappresentata dalle **comparazioni A/B** (*A/B testing*), in cui — tramite sondaggi, interviste o misure oggettive — si confronta un sistema con un altro sottoponendo agli utenti le raccomandazioni generate dai due diversi modelli.
### Valutazione offline
La valutazione offline è detta *system-centric* poiché il sistema viene valutato a partire da un dataset statico di informazioni che rappresentano le preferenze raccolte dagli utenti, confrontando le stime prodotte dall'algoritmo con le opinioni espresse dagli utenti reali.

>[!NOTE] Assenza di interazione diretta
>Nella valutazione offline **l'utente non interagisce direttamente con il sistema** durante il test. Nel seguito ci concentreremo principalmente su questa tipologia di valutazione.

Il processo parte da una **ground truth**, ovvero un insieme di preferenze reali raccolte dagli utenti, che viene utilizzato in parte per addestrare il sistema e per la parte restante come riferimento per il confronto durante i test.

![[lez8_image 3.png]]

Esattamente come nei sistemi di *Information Retrieval* (IR), il dataset a disposizione viene partizionato in modo da ottenere un *Training set* ($Tr$) e un *Test set* ($Te$) — ovviamente i dati non esprimono più la semplice rilevanza rispetto a una query, bensì gli utenti con le rispettive preferenze. Il dataset viene quindi suddiviso in:
- **Training set:** utilizzato per l'addestramento del modello.
- **Test set:** utilizzato per la verifica delle predizioni e delle raccomandazioni.
- **Tuning set (o *Validation set*):** nel caso di algoritmi dotati di iperparametri, è possibile impiegare una partizione distinta sia dal *Training set* sia dal *Test set* per individuare la configurazione ottimale dei parametri. Si pensi ad esempio all'algoritmo di *Collaborative Filtering*: considerare un certo numero di vicini (*neighbors*) rispetto a un altro modifica notevolmente sia la complessità computazionale sia la qualità del risultato; analogamente, anche la funzione di similarità è un parametro variabile, ed è compito dei dati di *tuning* stabilire quale misura di similarità sia la migliore.

>[!WARNING] Disgiunzione dei dati
>**Training set** e **Test set** devono essere rigorosamente **disgiunti**.

Per partizionare il dataset iniziale è possibile adottare diverse tecniche:
- **Hold-out**
- **K-Fold**
- **Leave-one-out**
#### Hold-out
![[lez8_image 4.png]]

Si sceglie arbitrariamente una percentuale di valutazioni da destinare al *training* ($x\%$), riservando la parte restante ($100-x\%$) al *test*.
Applicata in modo uniforme sull'intera matrice, questa strategia può però risultare poco equa (*unfair*), poiché per alcuni utenti potrebbero finire nel *training set* meno informazioni rispetto ad altri, portando a prestazioni inferiori durante il test.
#### K-Fold
![[lez8_image 5.png]]

Riferendosi alla matrice utenti-oggetti (*URM*, *User-Rating Matrix*), si potrebbe pensare di effettuare il partizionamento suddividendo la matrice in $K$ blocchi lungo le righe orizzontali: $K-1$ partizioni vengono usate per il *training* e la partizione rimanente per il *test*. Questa suddivisione comporta però che, per alcuni utenti, non siano presenti informazioni nel *training set* (o comunque ce ne siano troppo poche).
#### Leave-one-out
Durante la fase di testing, per ciascun utente si testa un singolo *item* alla volta (di cui si conosce la valutazione reale), estraendolo dal *test set* mentre le restanti valutazioni formano il *training set*.

>[!NOTE] Riproducibilità dei risultati e uso delle librerie
>Quando si implementano queste operazioni di partizionamento e valutazione, l'uso di librerie consolidate che le abbiano già implementate è molto importante, soprattutto ai fini della **riproducibilità** dei risultati. Lo stesso prof. Cremonesi ha condotto test di riproducibilità su articoli pubblicati in riviste prestigiose, riscontrando diversi errori e incongruenze nei risultati pubblicati.
### Indicatori di valutazione offline
Gli indicatori misurabili di bontà utilizzabili in un'analisi offline sono:
- **Accuracy (Accuratezza):** indica quanto un sistema commette errori (o meno), confrontando i risultati forniti dall'algoritmo con le informazioni reali note ma tenute nascoste al sistema nel *test set*. In base allo specifico *task* del *Recommender System* (si veda la nota seguente), è possibile misurarla in termini di:
  - **errore:** differenza tra la valutazione espressa dall'utente e quella restituita dal sistema;
  - **classificazione:** capacità di stabilire se un *item* è di interesse o meno per l'utente;
  - **ordinamento (*ranking*):** capacità di ordinare correttamente gli elementi proposti.
- **Confidence**
- **Coverage**
- **Diversity**
- **Novelty**
- **Serendipity**
- **Stability e Consistency**

>[!NOTE] Task principali della raccomandazione
>Nei sistemi di raccomandazione esistono due scopi (*task*) principali:
>- **Rating prediction:** predire un valore numerico puntuale che corrisponde al gradimento dell'utente.
>- **Top-$k$ recommendation:** suggerire una lista ordinata dei $k$ oggetti più rilevanti per l'utente.
#### Metriche di errore, classificazione e ordinamento (*Accuracy*)
Per misurare l'**errore** nella predizione dei voti vengono utilizzati:

![[lez8_image 6.png]]

- **MAE (*Mean Absolute Error*):** scostamento medio assoluto tra i valori predetti dal sistema ($\hat{r}_{ui}$) e quelli espressi dall'utente ($r_{ui}$).
- **RMSE (*Root Mean Square Error*):** radice dell'errore quadratico medio, che penalizza ed evidenzia maggiormente gli errori più grossolani.

In genere queste metriche non sono le più utilizzate, poiché nella maggior parte delle applicazioni l'obiettivo è fornire un buon insieme di raccomandazioni e non stimarne l'esatto valore numerico ipotetico.

Per quanto riguarda la **classificazione**, vengono calcolate invece:

![[lez8_image 7.png]]

Oltre a **Precision** e **Recall** (già viste nell'*Information Retrieval*), il **Fallout** è una metrica che indica la proporzione di *item* irrilevanti raccomandati rispetto al totale degli *item* irrilevanti presenti nel test (è poco usata).

Considerando la *precision* e prendendo come esempio Netflix, è possibile che un utente abbia espresso una preferenza su tutto il dataset (ovvero sull'intero catalogo di Netflix)? Ovviamente no, e questo vale in tutti i casi in cui il catalogo è molto grande. Gestire i **dati mancanti** (non osservati) è quindi fondamentale, così come garantire la massima trasparenza sul modo in cui vengono trattati, poiché tale scelta modifica radicalmente le prestazioni misurate del sistema (lo stesso vale per la soglia con cui un *item* è ritenuto rilevante o meno, per le metriche adottate, ecc.).

Un'ipotesi comune per la gestione dei dati non osservati è l'approccio **AMAN (*All-Missing-As-Negative*)**, che considera tutti i dati mancanti come irrilevanti: si tratta di una **stima pessimistica** della precisione.

Combinando *precision* e *recall*, sempre in analogia con l'IR, una metrica sintetica per valutare i *Recommender System* è la misura **$F_1$** (*F-measure*, media armonica tra precisione e richiamo):

![[lez8_image 8.png]]

L'**ordinamento** (*ranking*), infine, consiste nel presentare all'utente nelle prime posizioni gli *item* stimati come più rilevanti rispetto agli altri. Per valutarne la qualità si utilizzano metriche basate sul confronto con ordinamenti di riferimento, come **NDCG** (*Normalized Discounted Cumulative Gain*), il coefficiente **$\rho$ di Spearman** (*Spearman's Rho*) e il **$\tau$ di Kendall** (*Kendall's Tau*):

![[lez8_image 9.png]]

![[lez8_image 10.png]]

![[lez8_image 11.png]]
#### Coverage (*Copertura*)
La **coverage** (nota in letteratura anche come *aggregate diversity*), o copertura, indica la quantità di *item* per i quali il *Recommender System* è in grado di fornire predizioni o raccomandazioni. L'obiettivo di un sistema è riuscire a coprire e proporre quanti più *item* possibili agli utenti. Si distinguono due forme di copertura:
- **Prediction coverage:** percentuale di contenuti che possono essere potenzialmente raccomandati dal sistema. Dipende dall'algoritmo adottato: ad esempio, il *Collaborative Filtering* non permette di raccomandare *item* privi di valutazioni, così come un approccio *Content-Based* non può raccomandare *item* privi di metadati.
- **Catalogue coverage:** percentuale di *item* del catalogo che sono stati effettivamente raccomandati almeno una volta agli utenti; si ottiene considerando l'insieme complessivo delle raccomandazioni generate per tutti gli utenti testati.

Naturalmente, puntare a una *coverage* molto alta porta tendenzialmente a una diminuzione dell'accuratezza.
#### Diversity (*Diversità*)
Un altro indicatore importante è la **diversity**, ovvero quanto gli *item* consigliati siano diversi tra loro (ad esempio proporre saghe differenti come *Harry Potter* e *Il Signore degli Anelli* anziché contenuti tutti uguali). L'obiettivo è ottenere liste di suggerimenti sufficientemente diversificate.

Una prima formulazione calcola la distanza media **a coppie** tra gli elementi raccomandati:

![[lez8_image 12.png]]

Anche in questo caso, aumentare la diversità può mettere a repentaglio l'accuratezza.

Un'altra misura di diversità, valutata **tra liste** (diversità temporale), confronta la nuova lista di raccomandazioni ($L_{\text{NOW}}$) con una fornita in precedenza ($L_{\text{PREVIOUS}}$):

![[lez8_image 13.png]]

Si pensi ad esempio alle liste di film proposte da Netflix, che da una visita all'altra non risultano mai del tutto diverse.
#### Novelty, Serendipity e Popularity Bias
La **novelty** (*novità*) misura il grado in cui un sistema riesce a far percepire all'utente i contenuti consigliati come nuovi: gli *item* raccomandati devono cioè essere **rilevanti ma precedentemente sconosciuti**. Pur essendo difficile da misurare direttamente, viene tipicamente stimata come l'**inverso della popolarità**:

![[lez8_image 14.png]]

Questa formula logaritmica tiene conto anche della quantità di informazione associata all'*item*, ma, come indicato a lezione dal prof. Lops, concettualmente è sufficiente considerare $\text{novelty} = \frac{1}{\text{Popularity}}$.

Concetto simile è la **serendipity**, che identifica raccomandazioni **inaspettate e sorprendenti**, ovvero oggetti pertinenti che difficilmente l'utente avrebbe scoperto o considerato da solo:

![[lez8_image 15.png]]

>[!NOTE] Misurazione della serendipity
>- Nel 2004 il prof. Lops ha realizzato uno studio sul calcolo della *serendipity* basato sull'analisi delle microespressioni del volto rilevata tramite un apposito sensore.
>- Sebbene a lezione non sia stata indicata una formula standard per misurarla offline, una possibile idea geometrica consiste nel calcolare il **centroide** delle abitudini dell'utente (i contenuti valutati positivamente) e confrontarlo con le singole raccomandazioni o con il centroide dell'intera lista raccomandata.

A influire negativamente su *novelty* e *serendipity* è il **Popularity Bias**. Oggigiorno, anche gli algoritmi più sofisticati apprendono principalmente a partire dagli *item* più votati, il che li porta a raccomandarli ulteriormente. Si tratta ovviamente di un effetto negativo poiché, oltre ad abbassare *novelty* e *serendipity*, risulta inutile sia per gli **utenti** (che si vedono consigliare contenuti che già conoscono) sia per i **provider** (che non riescono a espandere il catalogo di prodotti effettivamente fruiti dagli utenti).
#### Stabilità e consistenza
Le ultime due metriche sono **stabilità** e **consistenza**:
- **Stabilità (*Stability*):** grado di variazione delle valutazioni predette dal sistema quando l'utente estende il proprio profilo aggiungendo nuove valutazioni (come illustrato nel passaggio tra *Phase 1* e *Phase 2*).
- **Consistenza (*Consistency*):** grado di variazione (o coerenza) delle raccomandazioni quando vengono proposti o introdotti nuovi contenuti all'utente.

![[lez8_image 16.png]]

