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

