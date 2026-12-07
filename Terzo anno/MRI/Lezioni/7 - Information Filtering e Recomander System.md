![[Pasted image 20261127164602.png]]
L'obiettivo del filtraggio dell'informazione (**Information Filtering**) è individuare le informazioni interessanti andando a filtrare (ovvero **togliere**) tutto ciò che non è rilevante per l'utente.
Nei classici motori di ricerca (**Information Retrieval**) il bisogno informativo è **dinamico**, ovvero cambia a ogni diversa ricerca, mentre la sorgente informativa è relativamente statica.
Invece, nell'**Information Filtering** il bisogno informativo diventa **stabile**, ed è la sorgente a essere dinamica, ovvero varia continuamente nel tempo e può provenire da molteplici fonti.

Questo concetto è alla base di piattaforme come TikTok: un algoritmo privo di ricerca esplicita dispone già dei contenuti e, in base alle interazioni dell'utente e al filtraggio delle informazioni, mostra ciò che può risultare più appagante.
![[Pasted image 20261127164953.png]]

La sorgente informativa è dinamica perché il set di contenuti varia costantemente (Amazon, TikTok, Spotify, ecc.).
Il bisogno informativo non viene esposto tramite una *query*, ma attraverso il **profilo utente** (*user model*): la piattaforma, in base alle esperienze e a ciò che l'utente guarda o con cui interagisce, sa cosa scartare e cosa mostrargli.
## Information Retrieval vs Information Filtering
![[Pasted image 20261127165302.png]]
### Sono ancora valide queste differenze?
![[Pasted image 20261127165552.png]]
Oggi molte di queste differenze si sono attenuate: anche le pagine web sono dinamiche e in cambiamento costante, e nei moderni motori di ricerca gli utenti sono ormai profilati e utilizzano il sistema in modo ripetitivo nel lungo periodo. Quindi entrambi gli ambiti operano in contesti dinamici.

Possiamo definire l'IR e l'IF **due facce della stessa moneta**, come li hanno descritti **N. Belkin e W. Croft** (1992).
![[Pasted image 20261127165716.png]]
Entrambi mirano allo stesso obiettivo, ovvero ottimizzare e facilitare l'accesso a sorgenti di dati (non strutturate).

Le prime regole per modellare l'utente e capire cosa mostrargli si basavano spesso sugli **stereotipi**: ad esempio, associando un utente a determinate caratteristiche o status, l'algoritmo filtra le informazioni mostrando ciò che è più probabile possa interessargli (e scartando il resto). Questi stereotipi hanno avuto origine già in uno studio del 1979 di **Elaine Rich**, in cui venne presentato il sistema **Grundy**, che costruiva modelli utente tramite stereotipi (ad esempio per suggerire romanzi); su questa base si sono sviluppati i primi sistemi di filtraggio mirati all'utente.
![[Pasted image 20261127170052.png]]

Questo sistema di filtraggio delle informazioni è anche alla base degli **algoritmi anti-spam**, dell'ordine con cui vengono mostrate le notizie su Google News o dei contenuti proposti sui social.
Alla stessa logica appartengono le **recommendations**, ovvero la raccomandazione di oggetti da acquistare, film da vedere o video tra i consigliati.

Tutti questi esempi usano algoritmi basati sull'Information Filtering.
![[Pasted image 20261127170723.png]]
Gran parte dei video, prodotti e film guardati o acquistati deriva infatti dai contenuti consigliati e non da una ricerca diretta.

>[!NOTE] Definizione di Recommender System di Burke (2002)
>I **Recommender Systems** guidano l'utente in modo **personalizzato** verso oggetti interessanti o utili all'interno di uno spazio in cui ci sono **tante possibili opzioni**.
## Il Problema
![[Pasted image 20261127173104.png]]
Nella sua formulazione più comune, il problema della raccomandazione si riduce alla **stima dei rating** (valutazioni) per gli oggetti (*item*) che non sono ancora stati visti o valutati dall'utente. Nella matrice utente-item mostrata sopra, le celle azzurre rappresentano i rating osservati, mentre quelle viola con `?` indicano le valutazioni mancanti da predire (ad esempio $r_{A,3}, r_{A,4}, r_{B,2}, \dots$).

![[Pasted image 20261127173128.png]]![[Pasted image 20261127173134.png]]
Formalmente, dati un insieme di utenti $U = \{u_1, \dots, u_M\}$ e un insieme di oggetti $X = \{x_1, \dots, x_N\}$, l'obiettivo è stimare una **funzione di utilità** $f: U \times X \to R$ che predica automaticamente quanto un utente apprezzerà un oggetto a lui sconosciuto.

Una volta stimati i rating mancanti (come mostrato nella seconda matrice), per ciascun utente $u \in U$ il sistema raccomanda l'oggetto con il rating stimato più alto:
$$\forall u \in U, \quad x'_u = \arg\max_{x \in X} f(u, x)$$
Nell'esempio, gli oggetti consigliati (indicati con la corona) sono l'*Item 3* per l'Utente A ($4.6$), l'*Item 5* per l'Utente B ($4.1$) e l'*Item 4* per l'Utente C ($4.7$).
### Valore per l'utente e per il business
![[Pasted image 20261127175048.png]]
Un Recommender System efficace deve mantenere un **equilibrio ottimale** (*optimal balance*) tra due prospettive diverse:
- **Prospettiva dell'utente (*User Value*):** punta a massimizzare la rilevanza, la piacevolezza (*enjoyment*) e la scoperta (*discovery*), garantendo soddisfazione, novità e diversità nei suggerimenti.
- **Prospettiva del fornitore (*Business Value*):** punta a massimizzare il profitto, il coinvolgimento (*engagement*), la fidelizzazione degli utenti (*retention*) e l'equità tra i contenuti proposti (*fairness*).
### Come funziona questo tipo di piattaforme
Ci sono tre componenti fondamentali per il funzionamento di queste piattaforme:
- L'**utente**, di cui è importante registrare le informazioni: cosa acquista, il profilo, quanto tempo rimane attivo sulla piattaforma, che tipo di contenuto guarda, ecc.
- Le informazioni sugli **oggetti** (*item*), ovvero se un film, prodotto o canzone è di tendenza, quanto viene visualizzato, acquistato o riprodotto in streaming e che impatto ha nell'ultimo periodo.
- Le **interazioni** e l'algoritmo di **Recommender System**, che mettono in relazione utenti e oggetti.

Mettendo insieme le preferenze dell'utente e le informazioni sugli oggetti (in modo diverso per ogni algoritmo), avviene l'operazione di **Recommender System**, che comprende l'analisi delle preferenze utente, l'analisi delle caratteristiche degli item, il **ranking** (ordinamento) degli oggetti e la selezione delle **top-N recommendations**.

Con i *top-N recommended items* possiamo poi stilare una lista personalizzata di prodotti o contenuti da mostrare all'utente.
## Tassonomia dei Recommender Systems
![[Pasted image 20261127175710.png]]
Le strategie **non personalizzate** vengono utilizzate per mostrare qualcosa di sicuro che funziona bene a livello generale, senza adattarsi al singolo utente: ad esempio i contenuti più popolari (*Popular*), quelli aggiunti di recente (*Novel*), quelli in crescita di popolarità (*Trending*) o selezionati casualmente (*Random*).

Le strategie **personalizzate**, invece, adattano i suggerimenti (come contenuti consigliati o annunci pubblicitari) al singolo utente in base ai video cliccati e, più in generale, a ciò che guarda e con cui interagisce sulle piattaforme.
![[Pasted image 20261127180047.png]]
- **Content-Based:** raccomanda oggetti simili a quelli apprezzati in passato dall'utente analizzandone il contenuto e le caratteristiche (tramite *Keywords / TF-IDF* o *Semantic Embeddings*).
- **Collaborative Filtering:** sfrutta le preferenze e le interazioni passate di molti utenti per individuare pattern comuni, utilizzando metodi basati su vicinato (*Neighborhood*: User-/Item-kNN), fattori latenti (*Latent Factors*: MF / BPR) o reti neurali e grafi (*Neural / Graph*: NCF / LightGCN).
- **Hybrid & Knowledge-Aware:** combina più strategie tra loro oppure integra basi di conoscenza esterne, come i **Knowledge Graphs**, per migliorare la qualità delle raccomandazioni.
### Panoramica dei paradigmi
I paradigmi di raccomandazione possono quindi essere:
- **Non-personalized Recommendations**: un raccomandatore prende degli item e genera una lista ordinata tramite degli score non personalizzati.
- **Personalized Recommendations**: si vanno a conoscere le abitudini dell'utente per produrre una lista di raccomandazioni su misura.
- **Collaborative**: si basa sui dati della community, per esempio l'espressione di feedback.
- **Content-Based**: Il famoso "*mostrami altro simile*", è una combinazione tra le informazioni del profilo utente e le caratteristiche del prodotto.
- **Hybrid**: unisce più fonti informative (profilo/contesto, dati della community, feature degli item, modelli di conoscenza) e/o combina meccanismi diversi.
#### Paradigmi, modelli e focus dei Recommender System
I recommender system si classificano lungo due assi complementari:
1. **Paradigma**: il paradigma valuta come generare le raccomandazioni, che possono essere generate tramite il **Memory-based** (senza apprendere un modello ma basandosi su similarità e confronti) e **Model-based** (apprendere un modello di dati).
2. **Modello di raccomandazione**: il modello di raccomandazione è la forma informativa che può essere scelta tra i precedenti descritti, quindi Collaborative, Content-based o Hybrid.

Il corso si concentrerà maggiormente sui **Content-based** (Articoli consigliati simili a quelli che un utente ha apprezzato in passato, basati sulle caratteristiche degli articoli stessi) e **Collaborative Filtering** (Sfruttamento dei pattern nelle interazioni utente-articolo per individuare utenti o articoli simili, tipicamente attraverso l'apprendimento di **rappresentazioni latenti** a partire dai dati di interazione.) 
#### Esempi
Nel box _"Chi ha acquistato questo articolo ha acquistato anche"_ di Amazon, il **Collaborative Filtering** sfrutta la _"wisdom of the crowd"_ partendo dall'assunto che persone con gusti simili in passato avranno gusti simili in futuro (Resnick e Varian, 1997). 
Identifica utenti con profilo simile a quello target per generare raccomandazioni *Top-N*.

**Esempio visivo di User-Based CF:** su una matrice utenti-item (con esempi di brani/artisti come Vinicio Capossela, The Strokes, Mannarino), si individua un utente target (es. _User 4_), si cercano i _vicini_ (_neighbor_, es. _User 2_) che condividono preferenze comuni (es. _Item 3_ e _Item 4_) e si propongono item apprezzati dal vicino ma non ancora visti dall'utente target (es. _Item 2_).
![[Pasted image 20261128030320.png]]

[DA QUI]
Abbiamo quindi un algoritmo dove l'input è una matrice, mentre l'ouptu è un numero che più è alto più l'utente gradirà un determinato oggetto.
### User-based nearest-neighbor collaborative filtering
Un esempio tipico di scenario che può anche capitare all'esame è un oggetto di cui non si sa la votazione, in una matrice dove ci sono le preferenze di altri utenti (ovvio che in un caso reale è molto peggio la situazione).
![[Pasted image 20261207130548.png]]
Per capire se l'oggetto 5 può piacere ad alice, bisogna rispondere a 3 domande guidate:
- Come misurare la **similarità** (ovvero come capire quanto due persone sono simili)
- Come faccio a considerare gli altri utenti vicini o meno di alice?
- Dopo aver capito i vicini, come uso le loro preferenze per capire cosa inserire nel dato mancante?

La formula più comune che si usa per calcolare quanto due utenti sono vicini tra loro è il **coefficente di correlazione di Pearson**:
$$sim(a,b)=\frac{\sum_{p\in P}{(r_{a,p}-\bar{r}_{a})(r_{b,p}-\bar{r}_{b})}}{\sqrt{\sum_{p\in P(r_{a,p}-\bar{r}_{a})^2}}\times \sqrt{\sum_{p\in P}(r_{b,p}-\bar{r}_{b})^2}}$$
Leggenda:
- $a,b$ sono i due utenti (quanto $a$ è simile a $b$)
- Il valore di similarità che può uscire è compreso tra $-1$ e $1$
- $P$ è il set of items, rated both by $a$ and $b$
- $r_{a,p}$ is reting of user $a$ for item $p$
- $\bar{r}_{x}$ is avrage rating of user $x$
Questa formula cicla tutit gli oggetti che hanno votatato entrambi gli utenti e una volta trovati valutiamo il voto dato dall'utente a per quell'oggetto ($r_{a,p}$) e stessa cosa nella parentesi successiva in $r_{bp}$.

Calcolo la media dei voti del primo utente $\bar {r}_{a}$, questo mi serve per dargli un punteggio e per capire quindi se in media gli è piaciuto o no, se gli è piaciuto la prima espressione $(r_{a,p}-\bar{r}_{a})$ sarà $>0$ altrimenti $<0$.
La stessa operazione viene eseguita per l'utente $b$.
Per vedere se l'utente $a$ piace più della media il prodotto $p$, stessa cosa per $b$ e si moltiplica il loro risultato.
Se sono concordi il valore tra i due è positivo ($>0$), se discordi è negativo ($<0$).

La parte sottostante è un fattore di normalizzazione, che serve imparare a memoria ma non ha gran signficato, serve solo per poterla portare nel range $[-1,1]$.
#### Altre similiarità
Un altro metodo oltre al metodo di Pearson è la **similarità del coseno**, anche se meno utilizzata nell'ambito del Collaborative filtering, perché ogni caso ha la sua peculiarità.
Si usa nello stesso modo dell'Information Retrival.
![[Pasted image 20261207133607.png]]
Se vogliamo comprendere la similarità tra Alice e l'utente2, guardiamo il vettore di Alice $[5,3,4,4]$ e le componenti del vettore dell'utente2 $[4,3,4,3]$.
Eseguiamo il prodotto scalare: il primo elemento del primo vettore per il primo del secondo vettore il secondo con il secondo e così via. i risultati sommati tra loro. Poi normalizzato per il valore di normalizzazione.
![[Pasted image 20261207134524.png]]

>[!NOTE] Similarità del coseno formula generale:
>$$sim_{c}(u,v)=\frac{{r_{u}}\times {r_{v}}}{||r_{u}||\times||r_{v}||}$$

Ovviamente la discrepanza tra la formula della similarità del coseno e quella di Pearson porta ad avere non sempre risultati simili tra loro.
![[Pasted image 20261207173952.png]]
Da qui si nota che un metodo fa avvicinare un utente più di un altro.
C'è una versione miglirata che cerca di appiatire queste discrepanza, ma quelle che useremo sono queste 2.
#### Come uso le preferenze per riempire la casella mancante?
Lo si fa usando la seguente formula:
$$pred(a,p)=\bar{r}_{a}+\frac{\sum_{b\in N}sim(a,b)\times(r_{b,p}-\bar{r}_{b})}{\sum_{b\in N}sim(a,b)}$$
Qiesta formula calcola la **predizione** dell'utente $a$ per l'oggetto $p$.
Per capire quanto l'utente $a$ gradisce l'oggetto $p$ bisogna sommare la media dei voti dell'utente $a$ con quanto piace ai vicini l'oggetto $p$ (se mediamente è piaciuto sarà >0 alterimenti <0) abbassando o alzando così il valore della media.

$b\in N$ sono i vicini con la sommatoria sono tutti i vicini, scorro tutti gli utenti vicini, ed eseguo il prodotto tra quanto l'utente vicino ha gratito quell'oggetto ($r_{b,p}$ voto osservato) - la media del vicino osservato. Se lui è simile a me perché gli piace quell'oggetto è possibile che quindi piaccia anche all'utente $a$ e quindi lo portiamo nel ciclo, se invece l'ha gradito meno della media porterò nel ciclo dei valori negativi. Tutto questo valore viene **pesata** dalla similarità ($sim(a,b)$) così da vedere se è effettivamente simile a me, e se invece c'è discrepanza comunque la simalirtà farà abbassare il rating.
>[!NOTE] Predizione
>Prediction = target user's mean+weighted neighbor deviations for item $p$

