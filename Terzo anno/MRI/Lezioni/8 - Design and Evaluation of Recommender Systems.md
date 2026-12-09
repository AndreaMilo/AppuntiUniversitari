Gli obiettivi dei service provider per implementare un recomender system sono:
- persuazione
- predizione
La persuazione è per far vendere più prodotti, specialmente quelli dove c'è un pagamento legato a quel servizio, o incrementare la customer retention, ovvero inserire un abbonamento ad un servizio che fornisce migliore ad un servizio già funzionate di base.
Questi obiettivi si raggiungono se raccomandiamo oggetti che sono signficiativi al profilo utente.

La predizione invece è studiare le caratteristiche dell'utente per predirre il suo comportamento al fine di consigliare prodotti senza raccomandazione, ciò serve per aumentare lo share di alcuni oggetti (come la spedizione veloce di prime per i prodotti che già prevede) così da far aumentare l'interesse e l'amore verso il servizio dell'app così l'utente rinnoverà l'abbonamento.
La predizione quindi si divide in:
- Sizing -> How many items should I have in stock in order to satisfy the expected demand?
- Pricing -> durante un programma visto da tante persone inserire una pubblicità che sicuramente avrà molto share
- Marketing -> better understand what the user wants
## Come misurare un recommender
Il successo a livello aziendale di un recommender è:
- Diretto: tramite il **conversion rate**, ovvero quanto ho venduto grazie ad un recommender (the ratio between number of sales made thanks to recommendations and number of recommendations)
- Indiretto con il **lift factor**, se prima vendevo $x$ e ora vendo $x+k$ allora il recommender ha funzionato

Dal lato utente un recommender fornisce:
- trovare alcuni item buoni
- trovare tutti gli oggetti consigliati
- trovare un bundle o sequenza di prodotti
- comprendere se un oggetto soddisfi il mio interessante
- ...
## Come funziona il recommender
![[Pasted image 20261209164634.png|542]]
![[Pasted image 20261209164744.png]]
Gli algortimi non personallizati sono basati sulla **popolarità**, ovvero i più famosi vengono fortniti.
Quelli personallizzati gli abbiamo già affrontanti nelle lezione 7 (link al PDF della lezione 7).
### The design space
Un recommander ha sia requisiti funzionali che non funzionali, essendo un prodtto software.
I requisiti funzionali di un racommender sono gli obietivi e le motiviazioni che deve ragiungere. Non funzionale invece è la perfromacne e la sicurezza.
Adaptability: ability to timely react to changes in – user preferences – item availability – contextual parameters • Measured in term of recommendation quality for new users, items, signals, and contexts • Depends on the performance of both – training phase – on-line recommendation phase.
Il sistema deve conoscere e deve saper adattarsi all'utente, per questo la **qualità** è importante.
Il **tempo di risposta** anche è fodnamentale per non perdere i clienti, poiché al momento della ricerca la risposta deve essere entro i 3 secondi, perché dopo quella soglia si è studiato che l'utente perde interesse trasformando un potenziale cliente in un utente che darà feedback negativo. La scalabilità come già speigat nelle lezioni precedenti è importante perché dobbiamo risucre a reggere tot numero di persone che si collegnao al servizio contemporaneamente e lasciando il servizio solido senza latenze.
La scalabilità può essere misurata in **massimo quante racommandazione on-line si riescano per secondo ad eseguire**.
a low response time is not necessary and not sufficient for scalability • a RS with all the logic embedded in the client-side may take 100 ms to provide recommendations, regardless of the number of users (scalable) • a RS with all the logic is the server, might require 10 ms to recommend one user and 10 secs to recommend 1000 users (not scalable).
A livello di **performance** invece è importante avere una CPU, memoria e storage ottimali per far girare il loro servizio online e senza problemi di sistema.
La **sicurezza** è uno dei problema da gestire in modo delicato perché dare accesso ad un RS a tutti i lati aziendali porterebbe a sbalsi, errori tipici e aumentare il costo dei token dell'LLM utilizzato per gestire il tutto esaurendo i token e rimandendo fermo in attesa a livello aziendlae. Solo alcuni tipi di informazione utente possono essere collezionate e immagazzinate, se no si sfocia in violazione della privacy e un ottima sicurazza aumenta la robustezza agli attacchi.
Se sento che i miei dati sono minacciati posso richiedere (secondo la legge Americana) la sottomissione di quei dati, bisogna stare attenti da software a software e da paese a paese in base alle leggi sulla privacy.

#### Dominio
Il recommender varia a seconda del dominio applicativo, infatti un recommender
di alimentari non dovrebbe continuare a consigliare un prodtto che è esaurito.
Un altra dipendenza dal dominio è How items are generated and change as time passes, infatti se una news passa di tempo non ha senso riproorla.
Il contesto anche dipende, per esempio filtrare la ricerca di un ristorante dipende da tanti contesti, per esempio l'orario, la compagnia, dove ci troviamo, ecc...
