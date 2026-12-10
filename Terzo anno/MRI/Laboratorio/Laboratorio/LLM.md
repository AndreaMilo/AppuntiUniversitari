>[!NOTE] Definizione di Language Model
>Un Language Model prevede le parole in arrivo. Dato l'inizio di una frase, assegna una **probabilità** a ogni possibile parole successiva.

Un Language Model ha quindi il compito di prevedere una **parola successiva**.
I primi language model contavano quante volte una parola segue un'altra nei testi. Gli LLM fanno la stessa stima con una rete neurale.
La probabilità viene data ad ogni parola del vocabolario.

Banalmente come si può intuire un LLM è quindi un Lenguage Model ma più grande:
- **Language**: lavora sul testo, dividendolo in **token**
- **Large**: è addestrato su migliaia di miliardi di token
- **Model**: è una rete neurale di tipo **Trasformer** che calcola le probabilità
## Machine Learing e reti neurali
Chi scrive queste regole che i token devono seguire sono fatte da una mano umana
![[Pasted image 20261210171001.png]]

Dopo aver fornito vari esempi alla macchina, l'addestramento ne ricava un **modello** che deciderà sulle future mail basandosi sugli addestramenti effettuati
![[Pasted image 20261210171049.png]]
### Limiti delle regole scritte a mano
Lo spammer scrive «V!agra» al posto di «Viagra». Che cosa succede ai due filtri? Risposta ▪ Regole a mano: la regola non scatta più. Qualcuno deve scriverne una nuova, e lo spammer cambierà ancora. ▪ Machine learning: anche questo filtro può sbagliare sulle email nuove. Per aggiornarlo bastano nuovi esempi: si aggiungono le email nuove e si addestra di nuovo. ▪ Le regole di una lingua sono troppe e piene di eccezioni per scriverle a mano. Per questo i language model si apprendono dai testi.
### Apprendimento supervisionato
Il filtro che impara dagli esempi è un caso di apprendimento supervisionato: per ogni esempio la risposta giusta è già nota. ▪ Il training set è l'insieme degli esempi etichettati: ogni email con la sua etichetta. ▪ Ogni email è descritta da numeri, le feature: per esempio il conteggio di certe parole. ▪ Il modello è una funzione che dalle feature calcola la probabilità che l'email sia spam. Nel caso più semplice, la regressione logistica, ha un peso per ogni feature. ▪ L'addestramento regola i pesi in modo da ridurre l'errore sugli esempi del training set. ▪ Per un'email nuova il modello calcola la probabilità e, sopra 0,5, la classifica come spam. Ciò che il modello ha imparato sta nei valori dei pesi. Lo stesso vale per le reti neurali.
### Rete neurale
Una rete riceve numeri e restituisce numeri. Ciò che ha imparato è contenuto nei pesi.
![[Pasted image 20261210171802.png]]
Gli elementi qui presenti sono:
- cerchi: ogniuno dei cerchi è un **unità**, fa una somma pesata dei numeri che riceve, aggiunge un termine costante e applica una funzione non lineare.
- collegamenti: i collegamenti hanno un **peso personale**. Quando si dice che un modello ha un miliardo di paramenti si intende che quindi ha un numero elevato di pesi.
- strati: si crea una chain di lavori, ogni strato lavora sul risultato di quello prima.
### Addestramento e uso di una rete neurale
![[Pasted image 20261210172112.png]]
Nella fase di addestramento si ripetono tantissimi esempi ed i pesi cambiano ad ogni giro, così da ridurre l'errore.
Chi decide quanto far scendere il valore del peso di una nuova prova è la **blackpropagation**.

![[Pasted image 20261210172402.png]]
Nell'uso invece i pesi restano invariati, la rete li calcola solamente. Questo fenomeno avviene alla scrittura con un chatbot, non cambia il peso in base a quante volte li rifacciamo la domanda, perché il suo peso l'ha deciso nell'addestramento. Se sembra più intelligente e capire è perché ha lo scopo di soddisfare la richiesta in qualche modo, anche se non cambia il suo apprendimento alla base.
### AI, machine Learning, deep Learning e LLM
![[Pasted image 20261210172747.png]]
Come si evince da questa cosa, questi 4 nomi non sono sinonimi ma sono membri della stessa struttura a cipolla, uno costituisce il successivo.
>[!ERROR] Errata corrige
>Nel disegno manca un layer tra machine Learning e Deep Learning, ovvero il Repressentation learning

- AI: sono macchina che svolgono compiti scritti a mano che richiedono molta logica
- Machine learning: un modello viene addestrato sui dati
- deep learning: rete neurale a strati
- LLM: rete che capta il token successivo

Una rete neurale trasforma numeri in numeri. Addestrarla vuol dire aggiustare i suoi pesi. 3. Per un language model gli esempi si ricavano dal testo.
Ma se la rete calcola solo sui numeri come si lavora sulle frase?
## Token, vocabolario ed embedding
![[Pasted image 20261210173533.png]]
Come si evince da questo schema la trasformazione da testo a token parte dal basso verso l'alto.
Si parte dal testo e la si tokenizza parola per parola, dopo di che si assegnano degli ID numeri alle righe del vocabolario, segnando anche un ID alle parole del vocabolario non presenti nella frase, così da comprendere quelle che avremo dopo nella predizione della parola successiva.
Questi ID sono poi rappresentati sotto forma di vettore dei token + vettore della posizione nel vocabolario e il **Trrasformer** crea N blocchi partizzando i vettori in vettori di uscita ed in fine viene assengato il valore numerico alla probabilità del token successivo. Ovviamente chi ha un numero più elevato sarà la parola successiva più probabile che possa apparire (come Parigi in questo caso).

Come comprendiamo in che punto tagliare una frase per darla ad una rete?
Se la dividiamo carattere per carattere, come *t_o_k_e_n_i_z_z_a_z_i_o_n_e* non lascia nessuna parola fuori dal vocabolario ma un carattere è un unità troppo piccola e le sequenze (anche con frasi lunghe) diventano troppo lunghe e complesse.
Se spezzettiamo per parole come *tokenizzazione* (1 token) *è* (2 token) *un* (3 token) ecc...
L'insieme delle parole non è chiuso: più testo si legge, più parole nuove compaiono. Il modello incontrerebbe di continuo parole mai viste.
Se invece gestiamo la parola con delle **subword** come *token* e *izzazione* (questo modello lo usa banalmente GPT-4o), Pezzi di parola. Le parole frequenti restano un solo token; una parola rara o mai vista si compone con pezzi noti, nel caso peggiore carattere per carattere. È la scelta degli LLM.
![[Pasted image 20261210174519.png]]
### Byte Pair Encoding BPE
Il vocabolario è formato dai simboli di partenza + un pezzo nuovo per ogni unione.
Il flusso di step per aggiungere pezzi alle parole è il seguente:
- Si parte dai singoli caratteri. Partendo da 256 byte, così nessun testo rimane senza pezzo.
- Si contano le coppie di pezzi vicini in tanti testi, senza attraversare i confini tra parole
- La coppia più frequente emersa diviene un nuovo pezzo nuovo
- Ripetere l'operazione per tutte le n parole presenti in un grande sistema
![[Pasted image 20261210175816.png]]
### Problemi di lingua
![[Pasted image 20261210175947.png]]
Da questo esempio si evince che che la parola in inglese ha 6 token e la sua trasposizione italiana 7. Questo succede perché Restano interi i pezzi frequenti nei testi usati per costruire il vocabolario. Se sono quasi tutti in inglese, l'italiano viene spezzato. Una frase quindi divisa in più token come la seconda richiede più calcolo.
### Il vocabolario
Ma quindi come usa il modello il vocabolario? Il vocabolario viene usato **due volte** dal modello.
[da qui slide 24]

## Tre vettori per ogni token [Slide 42]
Da ogni token il modello ricava tre vettori, con trasformazioni apprese dai dati:
- **Query** (Q): ciò che il token cerca negli altri token
- **Key** (K): ciò che il token espone al confronto come le query
- **Value** (V): ciò che il token restituisce a chi lo seleziona

Questi tre vettori funzionano come una **ricerca**: la query è la domanda, la key è la ricerca e il value e il risultato ovvero i documenti.
### Calcolo dell'attention
L'attention si calcola tramite tre step:
- Confronto: prodotto scalare tra query e key di goni token, ogni token ottiene un punteggio
- Pesi: i punteggi vengono trasformati in pesi che sommano ad 1
- Somma: il nuovo vettore di porta è la somma dei value, ognuno moltiplicato per il suo peso

La somma dei velue, pesata coi pesi del **prodotto scalare** (confronto) restituisce l'attention.
Un motore di ricerca restituirà i risultati migliori di questo calcolo.

$$Attention(Q,K,V)=softmax( \frac{Q \times K^T} {{\sqrt{d_{k}}}})$$
## Multi-head attention
Il **Trasformer** non esegue queste operazioni una singola volta, ma più volte in parallelo. QUesto si chiama **Multi-Head Attention**.
Ogni calcolo in parallelo viene chiamata **testa**. Le teste stanno nello stesso strato e i loro risultati si uniscono in un selo vettore per token.
Di solito sono 8 nel paper.

### Rete feed forward
La rete feed forward lavora sul vettore di un token per volta dopo aver calcolato l'attention.
L'attention sposta informazioni tra i token. La rete feed-forward aggiunge ai vettori di un token [Continuare]

# N blocchi in sequenza
Ogni blocco aggiunge un **qualcosa**. Ogni blocco prende dei pattern che il blocco precedente ha perso durante la tokenizzazione. Per interpretare cosa fanno i blocchi bisogna guardare i blocchi più in alto, perché sono più precisi, mentre quelli più in basso (non sempre) esegue controlli più astratti, come la sintassi o la grammatica.
Per questo è importante avere un sistema di blocchi impilato che lavorano sulla stessa ricerca ma con operazioni di controllo differenti.
## Risultati e limiti. Guardare dentro un modello
Un modello reale è nota la struttura esterna ma non quella interna, Per esempio nei modelli di entropic sono molto più complessi di quelli descritti precedentemtne e sono ancora in caso di studio attuale.
### Dal vettore finale alle probabilità sul vocabolario
Si prende il vettore finale (in uscita dal modello) dell'ultimo token d'ingresso e si calcola il punteggio (**logit**) per ogni riga del nostro vocaoblario.
eusti punteggi diventano probabilità tramite la softmax.

Il token da scrivere non ha ancora un vettore, la prevsione si legge dall'ultimo token letto.

Il vocabolario di un LLM è fatto di token, quindi tramite l'ultimo token riusciamo a ipotizzare dei punteggi per i token all'interno del vocabolario.

Come si procede da questo punto in poi?
Ad ogni passo entra tutto il testo scritto finora ad esce solo un token. Oniti token può guarrdare **solo quelli scritti prima di lui**.
La generazione è **autoregressiva**, ovvero il modello prevede il prossimo elemento di una sequenza a partire da quelli che ha già prodotto. La scelta avviene nel modo della parte 6.
Il token scelto si aggiunge in fondo all'igresso e diventa l'ultimo, ripetendo col nuovo ultimo l'operazione e così via.

[Slide 52]