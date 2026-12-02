Questionari per raccogliere dati sia per la fase di valutazione che per la raccolta di feedback. Le interviste sono un metodo per dialogoare con l'utente e avere una sua valutazione.
La tecnica del focus group (intervista di gruppo) è usabile per l'osservazione dell'utente mentre interagisce col mio prototpio e comprendere osservare e valutare quali sono i problemi che affronta e quindi come migliorare il sistema per non riavere quelle criticità.

Queste tecniche sono definite **tecniche user-based**: Le proprietà dell'usabilità vengono valutate osservando come il sistema, o un prototipo del sistema, è utilizzato da utenti reali, o loro rappresentanti che svolgono compiti veri.

Le **ispezioni** invece sono: Valutatori esperti ispezionano l'interfaccia utente con lo scopo di trovare possibili problemi di usabilità e fornire giudizi basati sulla loro conoscenza.
## Ispezioni vs test di usabilità
![[Pasted image 20261124154134.png]]
L'ispezione euristica, fase 3, usata in questo caso del sistema serve per comprendere se le 10 regole di snitsche (nel 90) sono corrette, e il suo modello di ispezione spiega come controllare un sistema per vedere se possiede criticità.

I test di usabilità sono tecniche user-based, che coinvolgono l'utente che sfruttano la conoscenza delle persone (fase 5 caso studio) per vedere se ci sono problemi.

Nel sistema ci sono anche problemi che non vengono segnalati né dalle ispezioni ne dai test di usabilità, non tutti i problemi sono prevenibili e valutabili, è troppo costoso e oneroso, si osservano le parti più delicate e dove le perplessità sono più visibili.
Si rilasceranno nuove versioni del prodotto se si noteranno alcuni problemi.
## Stili di valutazione
La valutazione di un sistema può aver luogo in ambienti differenti:
- Laboratori di usabilità, essi dispongono di attrezzature non tipiche degli ambienti di lavoro classici, come computer potenti ad esempio. Nei laboratori il contesto viene manipolato al fine di trovare più problemi possibili, simulando casi irrealistici anche.
- Ambiente di lavoro in cui gli utenti reali utilizzeranno il sistema. Questi ambienti sono tipici di rumori alti garantendo così una difficoltà maggiore per lo studio e l'osservazione del dominio ma garantiscono anche la possibilità di osservare il sistema usato dagli utenti.
  
La valutazione può essere effettuata da **esperti** o da l'unione di **utenti reali**.
Come attuare la scelta del metodo di valutazione viene eseguita tramite una escalation di steps:
- Progetto vs Implementazione
- Stile di valutazione
- Tipo di misure
- Risorse richieste

[ELENCO DI NON SO COSA SIANO]
### Ispezioni
Le ispezioni sono un tipo di stile di valutazione **economico**, sono **soggettivi** poiché basati dall'esperienza del valutatore, per questo sono difficili da stanzrdadizzare.
Alcuni esempi sono i cognitive walktrough o la valutazione eurisitica.
### Metodi user-based
I metodi user-based sono **molto affidabili** ma richiedono una precisione maggiore nella scelta del campione e per questo trovarne uno vermanet valito risulta difficoltoso.
Sono anche dispendiosi e complessi nell'esecuzione delle loro task nelle fasi successive al training [di cosa?] specialmente la loro breve durata.

A loro volta i metodi user-based sono divisibili in 3 classificazioni:
- #### Osservazione
  I metodi basati sull'osservazione a loro volta sono divisi in due sottogruppi:
	  - **Osservazione diretta**: dei supervisori osservano il lavoro degli utenti alle task da loro stessi assenganti nell'ambiente di lavoro.
	  - **Thinking aloud**: il supervisore richiede un ragionamento a voce all'utilizzatore del sistema.
- #### Survey
  Le tecniche di survey si dividono in 3 concetti:
	  - **Interviste**: gli sperimentatori trascrivono le esperienze degli utenti e le loro opinioni.
	  - **Questionari**: Personale anche esterno alle caratteristiche del progetto può richiedere la compilazione di questionari da parte di coloro che hanno usato il sistema per avere risposte specifiche a determinate sistuauzioni.
	  - **Focus di gruppo**: Sono discussioni moderate da parte di un esperto di Human-Computer Interaction. 
- #### Sperimentali
### Valutazioni basate sulle euristiche
Il sistema viene analizzato verificandone delle conformità dogmatiche definite regole d'oro, per questo **euristiche**, quindi generalmente accettate.
Le euristiche possono essere differenti tra loro e più o meno dettagliate, ma principalmente si preferisce usare euristiche costituite da principi brevi e molto generali che linee guida troppo dettagliate.
#### Euristiche nelle app odierne
Le euristiche di Nielsen, viste nelle varie lezioni precedenti, sono differenti dalle euristiche che si usano nei giorni odierni nelle applicazioni, di fatto sono le seguenti 10:
1. **Visibilità dello stato**: tracciamento in tempo reale
2. **Corrispondenza col mondo reale**: portafolgio digitale disegnato con le carte come tessere fisiche
3. **Libertà e controllo**: modificare o eliminare un mezzaggio appena inviato
4. **Consistenza e standard**: gesti di navigazione coerenti con le linee guide di iOS e Android
5. **Prevenzione degli errori**: il riepilogo prima di un bonifico istantaneo
6. **Riconoscere, non ricordare**: ricerche recenti nelle mappe
7. **Flessibilità ed efficienza**: scorciatoie e command palette come il Ctrl-K
8. **Design minimalista**: Banner dei cookie, pop-up delle newsletter e chat che comprono parzialmente il contenuto appena si apre una pagina
9. **Messaggi di errore**: Pagamento non riuscito
10. **Guida e documentazione** Suggerimenti contestuali al primo utilizzo di una funzione e non scaricare l'intero manuale
![[Pasted image 20261202160550.png]]
### Ma cos'è la valutazione euristica?
La valutazione euristica la fanno **esperti di usabilità** che ispezionano l'interfaccia schermata per schermata.
Generalmente le valutazioni euristiche si fanno tramite **task rappresentativi** conforntanto l'interfaccia con una lista di euristiche tipiche, come quelle di Nielsen.
Dopo di che l'esperto controlla che ciò che di grafico presenta lo schermo, sia come funziona il sistema all'interazione con gli elementi sullo schermo. Valuta quindi sia l'estetica degli elementi **statici** che la loro **dinamicità**.

Il termine _discount_ ("scontato / economico") introdotto da Nielsen nel 1993 indica che è un metodo **veloce e poco costoso** rispetto ai test di laboratorio con utenti reali. Nonostante il costo ridotto, riesce a individuare una grande quantità di problemi, garantendo un **ottimo rapporto costi-benefici**..

![[Pasted image 20261202161723.png]]
Questo grafico riassume uno studio conseguito da Nielsen nel 1993 assieme a Landauer, lo studio si chiama ****Persone diverse trovano problemi diversi***. Ovvero ogni esperto nota alcuni diffetti e se ne lascia sfugire però altri, che troveranno altre persone e così via:
- L'asse $x$ rappresenta il numero di valutatori indipendenti che analizzano la stessa interfaccia.
- L'asse delle$y$ rappresenta la percentuale totale dei problemi scoperti.

Analizzando la funzione scopriamo che:
- **Circa 5 valutatori (il punto ottimale):** la curva sale rapidamente e si arriva a scoprire intorno al **75%** dei problemi.
- **Da 10 a 15 valutatori:** la curva si appiattisce quasi del tutto; raddoppiare o triplicare gli esperti fa salire molto i costi ma porta a scoprire pochissimi errori nuovi (la maggior parte saranno doppioni già trovati dai primi 5).
### Caso Citibank 
Per comprendere l'impatto concreto di una cattiva progettazione dell'interfaccia, si può analizzare il celebre incidente che ha coinvolto Citibank nell'agosto del 2020. La banca avrebbe dovuto accreditare ai creditori della società Revlon circa 7,8 milioni di dollari di soli interessi, ma per sbaglio finì per trasferire quasi 900 milioni di dollari, versando cioè l'intero capitale del prestito.

(le fortune tutte agli altri)
L'origine del problema risiedeva nel funzionamento del software utilizzato (Oracle Flexcube): per impedire il pagamento del capitale non bastava una singola opzione chiara, ma era necessario compilare più campi distinti, e l'operatore ne aveva impostato correttamente soltanto uno. La gravità della situazione è dimostrata dal fatto che nemmeno la procedura di controllo "a sei occhi", basata sulla verifica da parte di tre persone diverse, riuscì a individuare l'anomalia prima che il caso finisse in tribunale.

Analizzando l'accaduto con la logica di una tabella di ispezione euristica, il difetto si colloca nella **schermata di pagamento**, dove l'importo effettivo in uscita non risultava evidente perché dipendeva da più impostazioni separate e poco autoesplicative. I principi violati sono due: la **prevenzione degli errori** e la **visibilità dello stato del sistema**. Una possibile soluzione progettuale sarebbe stata mostrare un riepilogo esplicito della somma reale in uscita, accompagnato da una conferma rafforzata in presenza di importi fuori scala. Le prime ricostruzioni tendevano a liquidare l'episodio come un semplice "errore umano", la valutazione di usabilità non cerca la colpa nella persona, ma indaga i difetti strutturali nel progetto dell'interfaccia.
#### Grado di severità
Quando si conduce una valutazione euristica, bisogna ricordare che il giudizio di un singolo esperto resta pur sempre un'opinione individuale e va trattato come tale. Il vero punto di forza del metodo emerge quando si combinano le analisi di 3–5 valutatori in un unico elenco più ampio, eliminando i duplicati. Una volta uniti i risultati, a ciascun valutatore viene chiesto di assegnare un punteggio a ogni problema presente nella lista, valutando sia le criticità scoperte personalmente sia quelle segnalate dai collegh

Per questa operazione si adotta generalmente una **scala a 5 punti**, in cui il valore **0** indica che l'esperto non ritiene si tratti di un problema, mentre il valore **4** identifica una vera e propria "catastrofe di usabilità", lasciando ai punteggi intermedi i difetti di gravità minore. Calcolando la media dei voti ricevuti da ciascun problema si riesce a individuare quali sono le criticità più urgenti. Se tutti i valutatori concordano sul fatto che un difetto sia una catastrofe, quell'intervento andrà immediatamente in cima alla lista delle correzioni; gli errori classificati più in basso potranno invece essere risolti gradualmente.
### Limiti del metodo
Per quanto economico e rapido, la valutazione euristica presente 3 incovegnenti:
- **Fortemente dipendente dall'esperienza del valutatore**
- **Genericità delle euristiche**: come detto prima le epsressioni euristiche sono troppo generiche
- **Terminologio poco rigorosa**: Il metodo offre un supporto limitato nell'uso di un vocabolario preciso, con il rischio che le segnalazioni prodotte dagli ispettori risultino troppo vaghe e difficili da tradurre in modifiche concrete.

Per garantire risultati attendibili e ridurre la soggettività, la valutazione euristica segue una procedura organizzata in tre fasi distinte.

Nella **fase di progettazione** si costituisce innanzitutto il team di valutazione e si definiscono i compiti (task) specifici che ogni ispettore dovrà eseguire sul sistema. Si passa poi alla **fase di esecuzione**, nella quale ciascun membro del team svolge i compiti **in modo rigorosamente individuale**: lavorare separatamente permette di far emergere criticità diverse sul sistema o sul prototipo, che ogni ispettore annota nella propria tabella di valutazione. Infine, nella **fase di analisi dei problemi**, il team si riunisce per discutere e confrontare i difetti rilevati singolarmente. L'esito di questo confronto è la stesura di una tabella di valutazione finale, contenente l'elenco consolidato dei problemi unici di usabilità, ognuno corredato dal rispettivo **grado di severità**.
### Rivisitazione delle eurisitche di Giorgio Brajnik
Proprio per ovviare al limite della genericità delle euristiche originali di Nielsen, Giorgio Brajnik ha proposto una versione rivista e leggermente annotata dei principi. L'idea alla base di questa revisione è affiancare a ogni euristica un insieme di **domande concrete e specifiche** che aiutino l'ispettore a condurre un'analisi più approfondita e meno dispersiva, ferma restando la necessità per il valutatore di integrare l'elenco con ulteriori domande pertinenti al contesto.
![[Pasted image 20261202163502.png]]
#### Esempio
![[Pasted image 20261202163531.png]]