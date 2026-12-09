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
### Perché abbiamo bisogno di collezionare i feedback
[DA QUI]
Perché ci aiuta per il famoso **cold-start** nel caso dell'utilità della comunity, ci fa capire all'utente che all'utente che piace $A$ gli piacerà $B$ e sulla base di ciò l'algoritmo impara questa fase, eliciting ratings for items that don’t have many.
Per il nuovo utente invece per acquisire preferenze possono essere poste domande su prodotti popolari, che potrebbe esserci la possibilità che siano più visti di altri, l'algoritmo esegue la fase di **raccomandazione** applicando le regole di raccomandazione (a Paolo piacciono i sci-fi movie, mi baserò su quelli).
eliciting ratings from new users.

Posso affiancere a questa ricera di feeback e informazioni delle richieste esplicite (recensioni, testo libero estraendo testo e comprendere il giudizio su quel prodotto, gradimento di stelle, ecc...) o implicite (acquisti fatti).
Si può notare quindi che il processo di elicitation dipende dagli obiettivi e dalle strategie, quindi comunity vs new user o esplciti vs impliciti.

Il metodo migliore è meglio una scala discreta a 5 valori, a 10, testuale, binario. C'è uno studio appositio per comprendere qual'è il rating scale migliori da sperimenta, eseguendo in base alla piattaforma degli AB-Test, chiedendo a questi utenti vari modelli di rating e vedendo come loro si gestiscono.

![[Pasted image 20261209180511.png]]
## Qualità di un Recommendem Systems
La qualità è fondamentale e si divide in sottolivelli:
- data quality, ovvero metadati e profilo utente
- algoritmi funzionanti
- qualità di presentazione
- qualità di perceived

I primi due però non sono sinonimo di ottimi risultati, infatti la presentazione e l'interazione è uno dei punti di qualità che punta sul 45% del prodotto, se queste raccomandazioni sono viste male ma con un algoritmo efficace sempre l'utente scapperà dal mio sito.
### Indicatori della qualità di un RS
- RIlevanza: quanto piacciono a me e quanti sono interessanti per quanto riguarda il mio profilo
- Coverage: copertura del catalogo basso, avrò sempre gli stessi prodotti e il catalogo non venderà mai tutti i prodotti, andando a consigliare gli stessi è uno svantaggio
- Diversity: è chiaro che se mi piacciono i primi 3 capitoli di un libro mi interesseranno i capitoli successivi, quindi consigliare oggetti diversi tra loro su quel genere lì sarebbe perfetto, da più scelta
- Serendipity: Cercare qualcosa e trovare altro di sconosciuto ma ancora più interessante
- Stabilità
- ...

### Design tradeoffs
The system must collect enough information in order to learn user’s preferences and improve utility of recommendations.
Gathering information adds a burden on the user, and may negatively affect the user experience.
![[Pasted image 20261209182020.png]]
Quality of recommendations vs. – elicitation effort – cost of data enrichment – computational complexity – ecc...
#### Esempio [Spiegare questo esempio]
![[Pasted image 20261209182105.png|616]]![[Pasted image 20261209182120.png|618]]![[Pasted image 20261209182142.png|599]]
![[Pasted image 20261209182158.png|571]]