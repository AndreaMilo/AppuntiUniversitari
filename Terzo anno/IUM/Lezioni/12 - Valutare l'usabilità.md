  Nei **test di usabilità** (tecnica *user-based* tipica anche della valutazione di progetto, vedi [[9 - Metodi di valutazione dell'usabilità]]), un campione rappresentativo di utenti utilizza il sistema — o un suo prototipo — in un ambiente controllato sotto l'osservazione di valutatori esperti, i quali raccolgono dati oggettivi e soggettivi sull'interazione per individuare le criticità e trarne le conclusioni progettuali.

## Tipologie di test di usabilità
A seconda di come vengono formulate le richieste sottoposte ai partecipanti, i test di usabilità si dividono in due tipologie principali:
- **Test di compito** (*task-based*): agli utenti viene chiesto di svolgere specifici compiti puntuali, scelti in modo da esercitare e mettere alla prova le funzioni principali del sistema.
- **Test di scenario**: agli utenti viene indicato un obiettivo complessivo e realistico da raggiungere, senza elencare esplicitamente la sequenza di compiti elementari necessari; spetta quindi all'utente impostare in autonomia la propria strategia d'azione.

### Esempio di test di compito
Su un sito di e-commerce alimentare viene chiesto all'utente di eseguire i seguenti compiti:
- **Task 1**: Registrarsi al sito.
- **Task 2**: Verificare se è accettato il pagamento con circuito Visa e qual è l'importo minimo di un ordine.
- **Task 3**: Verificare quali sono i tempi di consegna previsti.
- **Task 4**: Acquistare una confezione da 500 g di tonno sott'olio.
- **Task 5**: Cercare un prodotto specifico nel catalogo.
- **Task 6**: Verificare lo stato degli ordini effettuati.
- **Task 7**: Verificare se esistono offerte speciali sulla pasta.

### Esempio di test di scenario
Sullo stesso sito di e-commerce, anziché fornire una lista di azioni separate, viene proposto all'utente uno scenario d'uso aperto che ne stimola l'autonomia decisionale:

> Domani sera hai due amici a cena, ma non hai tempo di cucinare a lungo né di andare al mercato. Decidi quindi di fare la spesa online pagando con carta Visa: collegati al sito e ordina gli ingredienti per una cena veloce, poco costosa ma simpatica.

## Logistica e modalità di svolgimento
Una volta stabilita la tipologia di prova, occorre definire l'ambiente e l'assetto logistico in cui condurre le sessioni. Tradizionalmente esistono due configurazioni principali, che differiscono soprattutto per attrezzature e costi:

![[Pasted image 20261216153421.png]]

- **In laboratorio (costi alti)**: il test si svolge in strutture dedicate, dotate di cabina di regia separata da uno **specchio unidirezionale**, telecamere, microfoni e software di registrazione sincronizzata, così da osservare l'utente nel massimo controllo ambientale senza farlo sentire invaso.
- **Informale (costi bassi)**: il test viene allestito in una normale stanza o in un ufficio con strumentazione essenziale, riducendo drasticamente i costi pur mantenendo un'elevata capacità di far emergere i problemi principali.

### Organizzazione informale
Quando non si dispone di un laboratorio attrezzato con specchio unidirezionale, la sessione informale viene organizzata disponendo tre figure attorno a uno stesso tavolo, ciascuna con un ruolo ben preciso:

![[Pasted image 20261216163213.png]]

- **Utente**: siede davanti al **sistema in prova** e ha accanto il foglio con le **istruzioni** (i compiti o lo scenario da svolgere). Come indica il fumetto nello schema, durante l'esecuzione applica la tecnica del *think aloud* (*pensare ad alta voce*).
- **Osservatore**: siede accanto all'utente in posizione leggermente defilata (la freccia tratteggiata indica che ne segue con attenzione le azioni sullo schermo) e prende **appunti** sulle difficoltà, sulle esitazioni e sugli errori riscontrati, **senza mai intervenire**.
- **Facilitatore**: siede di lato e coordina l'intera sessione; accoglie il partecipante, spiega le regole iniziali (chiarendo che sotto esame è il sistema e non l'utente), consegna i compiti, sollecita l'utente a continuare a parlare ad alta voce se resta in silenzio e interviene solo in caso di blocco totale, evitando comunque di suggerire la soluzione.

### Thinking aloud
Proprio come evidenziato nello schema dell'organizzazione informale, uno degli strumenti qualitativi più efficaci durante l'osservazione è il protocollo del **thinking aloud** (*pensare ad alta voce*). Con questa tecnica si chiede all'utente di verbalizzare continuamente ciò che gli passa per la mente mentre interagisce con l'interfaccia, esplicitando in particolare:
- **che cosa sta cercando di fare** in quel momento;
- **che cosa vede** e nota sullo schermo;
- **come pensa di dover proseguire** per raggiungere l'obiettivo;
- **quali dubbi, aspettative o difficoltà** sta provando.

### I test di usabilità oggi
Oggi i test di usabilità possono essere condotti sia **in presenza** sia **da remoto**, sfruttando strumenti digitali che hanno semplificato notevolmente la raccolta dei dati:
- **In presenza**: basta un comune computer portatile per registrare simultaneamente schermo, volto (tramite webcam) e voce del partecipante. Al posto dei vecchi prototipi cartacei si testano direttamente prototipi interattivi ad alta fedeltà realizzati con strumenti come **Figma**, affiancando laddove necessario anche dispositivi di *eye tracking* per tracciare i movimenti dello sguardo.
- **Da remoto moderato**: la sessione avviene in videochiamata con condivisione dello schermo, mantenendo la guida del facilitatore e l'applicazione del *thinking aloud*. Questa modalità abbatte le barriere geografiche e rende molto più agevole coinvolgere utenti lontani oppure **persone con disabilità**, che possono partecipare dal proprio ambiente abituale utilizzando le proprie tecnologie assistive.
- **Da remoto non moderato**: ci si affida a piattaforme online dedicate che propongono automaticamente i compiti e registrano le sessioni in autonomia. Questo approccio consente di raggiungere un bacino vastissimo di partecipanti in pochissimo tempo, ma comporta un limite importante: non essendoci un facilitatore collegato in diretta, nessuno può intervenire per approfondire un comportamento inatteso o chiedere all'utente *"a cosa stai pensando?"*.

>[!IMPORTANT] Consenso informato
>In qualunque modalità si svolga il test (in presenza o da remoto), prima di iniziare è obbligatorio sottoporre al partecipante un **consenso informato scritto**: l'utente ha il diritto di sapere in anticipo **che cosa verrà registrato, per quale scopo** e come saranno trattati i dati raccolti, oltre ad avere la piena libertà di **interrompere la sessione in qualsiasi momento**.

## Organizzazione e preparazione del test
Per condurre una valutazione rigorosa, un test di usabilità non si improvvisa ma segue un processo strutturato in quattro fasi principali, illustrato nello schema seguente:

![[Pasted image 20261216163811.png]]

1. **Pianificazione** (avviata già a inizio progetto): stabilisce la strategia complessiva e produce il **Piano di test**.
2. **Preparazione**: a partire dal piano di test e dai **requisiti** del sistema, porta alla predisposizione di tutti i **materiali** operativi (modulo per le informazioni anagrafiche e il consenso, descrizione di compiti o scenari, griglie per la raccolta di annotazioni e misure, questionario per l'intervista finale e configurazione della stazione di test).
3. **Esecuzione**: coinvolge direttamente gli **utenti** campione e genera i **dati raccolti** (appunti, misure quantitative, registrazioni audio/video e interviste finali), potendo attivare cicli di **iterazione** con la fase di preparazione per affinare prove o prototipi.
4. **Analisi e proposte**: rielabora tutte le evidenze emerse e le sintetizza nel **Rapporto di valutazione**, corredato dalle proposte di miglioramento dell'interfaccia.

Entrando nel merito della **preparazione del test**, prima di avviare le sessioni i valutatori devono quindi definire con precisione sei elementi:
- gli **obiettivi** specifici della valutazione;
- le **misure** (metriche) da raccogliere;
- la **tipologia di test** più adatta (di compito o di scenario, in presenza o da remoto);
- il **profilo e il numero di utenti** da campionare;
- il **reclutamento** effettivo degli utenti campione;
- la **preparazione dei materiali** e dell'ambiente di prova.

Il numero di partecipanti da coinvolgere e la durata delle singole sessioni non sono fissi in assoluto, ma dipendono dagli **obiettivi del test** e dalla **complessità del sistema** da valutare:

![[Pasted image 20261216164015.png]]

Come mostra l'esempio tipico per un sito web, per un **check-up rapido durante lo sviluppo** sono solitamente sufficienti **5–7 utenti** impegnati su **5–7 compiti** ciascuno (per sessioni brevi di **20–40 minuti**), mentre per la **valutazione approfondita di un sito complesso** il campione sale tipicamente a **10–15 utenti**, con sessioni più estese da **1 a 1,5 ore** per partecipante.

## Quanti utenti servono? La regola dei 5 utenti di Nielsen
Per giustificare l'impiego di campioni ridotti durante lo sviluppo iterativo, **Jakob Nielsen** (sulla base del modello matematico formulato insieme a Landauer) ha studiato l'andamento della percentuale di problemi di usabilità scoperti al crescere del numero di utenti coinvolti nel test:

![[Pasted image 20261216164049.png]]

Il grafico mette in relazione il **numero di utenti campione** (asse orizzontale) con la **percentuale di problemi di usabilità trovati** (asse verticale), evidenziando una curva a rendimenti decrescenti analoga a quella vista per le ispezioni euristiche:
- **Un singolo utente non basta**: il primo partecipante fa emergere circa un terzo dei problemi di usabilità, poiché ogni persona interagisce in modo differente e può imbattersi in ostacoli diversi.
- **La soglia ottimale dei 5 utenti (~85%)**: nei primi passaggi la curva sale molto rapidamente e, testando il sistema con **5 utenti campione**, si arriva in media a scoprire circa l'**85% dei problemi di usabilità**.
- **Rendimenti decrescenti oltre i 5 utenti**: superato il quinto partecipante la curva si appiattisce progressivamente; arrivare a 12 o 15 utenti sulla **stessa versione** del sistema aumenta costi e tempi senza portare a molte scoperte nuove, poiché si finisce per riosservare più volte gli stessi difetti.

>[!NOTE] Il principio iterativo di Nielsen
>*"Dopo il quinto utente, sprecherete il vostro tempo osservando più volte gli stessi risultati, senza imparare molto di nuovo. Dopo avere osservato 5 utenti, eliminate i problemi individuati e provate di nuovo con 5 utenti."*

Conviene quindi distribuire il budget su **più cicli brevi da 5 utenti ciascuno**, correggendo l'interfaccia tra un ciclo e il successivo, anziché concentrare tutti gli utenti in un unico grande test finale.

### L'effetto di mascheramento
Un ulteriore motivo che rende indispensabile procedere per iterazioni successive è il cosiddetto **effetto di mascheramento**:

![[Pasted image 20261216164225.png]]

Come illustra lo schema, nell'**iterazione $n$** la presenza di problemi di usabilità gravi e macroscopici (le grandi macchie scure) blocca o rallenta gli utenti fin dai primi passaggi, **impedendo di vedere altri difetti** situati più avanti nel flusso di interazione o più sottili. Solo dopo aver eliminato quei blocchi principali e aver sottoposto la versione corretta a un nuovo test (**iterazione $n+1$**), gli utenti riescono a esplorare in profondità il sistema, portando alla luce le criticità secondarie che in precedenza rimanevano mascherate.

### La regola dei 5 utenti oggi
Alla luce della pratica moderna e delle indicazioni aggiornate del **Nielsen Norman Group**, la regola dei 5 utenti va interpretata con equilibrio a seconda del contesto:
- **Quando vale ancora**: resta pienamente efficace nei **test qualitativi e iterativi**, il cui scopo è individuare rapidamente i problemi principali dell'interfaccia, correggerli e ritestare il prototipo in cicli ravvicinati su un gruppo omogeneo di utenti.
- **Quando non basta**:
  - se il sistema è destinato a **più gruppi o categorie distinte di utenti** (con ruoli, competenze o comportamenti molto diversi), non bastano 5 persone in totale ma occorre testare separatamente ciascun gruppo;
  - nei **test quantitativi**, quando l'obiettivo è misurare e confrontare metriche con affidabilità statistica (come tempi di esecuzione o tassi di successo), servono campioni molto più ampi, nell'ordine di circa **40 utenti** secondo il *Nielsen Norman Group*;
  - in sistemi particolarmente ampi o articolati, inoltre, **con soli 5 utenti si può trovare anche molto meno dell'85% dei problemi**, rendendo necessario prevedere più cicli iterativi o campioni più numerosi.

## Il caso Sonos (2024–2025)
Le conseguenze concrete di una valutazione inadeguata prima del rilascio sono ben esemplificate dal recente **caso Sonos**:
- **Il lancio del 2024**: Sonos, noto produttore di altoparlanti e sistemi audio per la casa, rilascia una nuova app mobile completamente riprogettata per sostituire in blocco quella precedente.
- **Le criticità emerse**: subito dopo l'aggiornamento, gli utenti segnalano la **mancanza o il peggioramento di funzioni quotidiane** essenziali e gravi **problemi di accessibilità** per chi utilizza uno *screen reader*.
- **L'epilogo**: il CEO è costretto a scusarsi pubblicamente e ad annunciare aggiornamenti correttivi ogni due settimane per ripristinare gradualmente l'usabilità del prodotto; ciononostante, nel **gennaio 2025** il CEO lascia l'incarico e la vicenda dell'app viene indicata come la causa principale delle dimissioni.

Dal punto di vista dell'ingegneria dell'usabilità, questo episodio lascia **tre insegnamenti fondamentali**:
1. **Testare anche con gli utenti esistenti**, abituati ai flussi e alle funzioni consolidate del prodotto, e non soltanto con nuovi utenti.
2. **Verificare la parità funzionale** prima di sostituire un sistema già in uso e **includere sempre nel campione persone con disabilità** (come gli utilizzatori di *screen reader*).
3. **Rilasciare in modo graduale per iterazioni e versioni beta**, evitando di distribuire un rifacimento completo tutto insieme senza una validazione progressiva sul campo.

## Misure per la valutazione dell'usabilità
Per valutare in modo concreto la qualità di un sistema — anche al fine di decidere se una nuova versione è pronta per il rilascio — i test di usabilità prendono in considerazione tre misure fondamentali, direttamente collegate alle tre dimensioni dello standard **ISO 9241-11** (efficacia, efficienza e soddisfazione):
- **Tasso di successo** (*success rate*, misura dell'**efficacia**): la percentuale di compiti portati a termine correttamente dagli utenti.
- **Tempo di completamento** (misura dell'**efficienza**): il tempo impiegato dagli utenti per eseguire ciascun compito.
- **Soddisfazione dell'utente** (misura della **soddisfazione**): il giudizio soggettivo di comfort e gradimento espresso dai partecipanti, rilevato tipicamente tramite questionari post-test e interviste finali.

### Esempio di calcolo del tasso di successo
![[Pasted image 20261216165931.png]]

L'immagine mostra un esempio pratico di matrice dei risultati ottenuta sottoponendo **$6$ compiti** (**Compito 1 – Compito 6**, sulle colonne) a un campione di **$4$ partecipanti** (**Utente 1 – Utente 4**, sulle righe), per un totale complessivo di $4 \times 6 = \mathbf{24\text{ prove}}$.

Per non limitarsi a una valutazione rigidamente binaria (riuscito/fallito), l'esito di ogni singola prova viene classificato secondo tre livelli (proposti da Nielsen), a ciascuno dei quali è associato un punteggio:
- **`S` – Successo** (peso $= 1$): l'utente completa il compito correttamente e in autonomia.
- **`P` – Successo parziale** (peso $= 0{,}5$): l'utente porta a termine solo una parte del compito oppure raggiunge l'obiettivo con difficoltà significative o imprecisioni, ricevendo quindi metà punteggio.
- **`F` – Fallimento** (peso $= 0$): l'utente non riesce a completare il compito, commette un errore bloccante o abbandona la prova.

Contando le occorrenze all'interno della tabella si ottengono:
- **$9$ successi pieni (`S`)**: $2$ per l'Utente 1 (compiti 3, 6), $0$ per l'Utente 2, $4$ per l'Utente 3 (compiti 1, 3, 4, 6) e $3$ per l'Utente 4 (compiti 1, 3, 6);
- **$4$ successi parziali (`P`)**: $0$ per l'Utente 1, $2$ per l'Utente 2 (compiti 3, 5), $1$ per l'Utente 3 (compito 5) e $1$ per l'Utente 4 (compito 5);
- **$11$ fallimenti (`F`)**: le restanti prove, che contribuiscono con valore nullo al numeratore.

Applicando la formula del **tasso di successo** (somma dei successi pieni più i successi parziali pesati a $0{,}5$, divisa per il numero totale di prove eseguite):

$$\text{Tasso di successo} = \frac{\text{successi} + (\text{successi parziali} \times 0{,}5)}{\text{numero prove}} = \frac{9 + (4 \times 0{,}5)}{24} = \frac{9 + 2}{24} = \frac{11}{24} \approx 45{,}8\% \approx \mathbf{46\%}$$

Oltre a fornire un indice sintetico dell'efficacia complessiva (**46%**, un valore piuttosto basso che indica come il sistema non sia ancora maturo per il rilascio), la tabella permette un'immediata **lettura diagnostica**:
- **Analisi per colonne (criticità dei compiti)**: il **Compito 2** registra un fallimento totale (`F` per tutti e 4 gli utenti) e segnala un grave difetto progettuale da correggere con priorità assoluta; anche il **Compito 4** ($3$ fallimenti su $4$) e il **Compito 5** (nessun successo pieno, $3$ successi parziali e $1$ fallimento) evidenziano ostacoli rilevanti nel flusso d'uso, mentre i **Compiti 3 e 6** risultano i più intuitivi.
- **Analisi per righe (differenze tra utenti)**: permette di osservare la variabilità individuale del campione, passando dall'**Utente 2** (che non riesce a completare pienamente nessun compito) all'**Utente 3** (che ottiene $4$ successi pieni, $1$ parziale e un solo fallimento).
[Da qui]
### Preparazione materiali e ambiente di prova
- scheda utente (esperienza ed ecosistema)
- descrizione scritta dei compiti/scenari, da dare agli utenti
- Modulo di raccolta e misura osservazioni, per l'ossorvatore, uno per ogni utente e compito
- Domande per l'intervista finale agli utenti
#### Scheda utente oggi
Domande aggiornate:
- quali dispositivi usi ogni giorno?
- con quale frequenza usi app simili a quella in esame
- usi tecnologici assistenti come screen reader ecc..
- età per fasce
Mentre nel consenso informato:
viene registrato lo schermo, voce, volto. Per quale scopo e per quanto tempo si conservano i dati. Chi potrà vedere le registrazioni e ha il diritto di interrompere in qualsiasi momento, senza conseguenze.
Nessun dato non necessario, per esempio nessun dato sulla salute.

Esecuzione del test si vide in:
- briefing agli utenti
- conduzione del test
- intervista indivuduale o focus grup finale
### Briefing agli utenti
Mettere gli utenti a proprio agio, per ridurre al massimo lo stress da esame, comporta anche spiegare loro che lo scopo è di provare il sistema, non l'utente in se e che quindi le registrazioni effettuate verranno fatte ai sensi della politica sulla privacy.
Gli sarà successivamente fornito un elenco coi campi scritti degli scenari o delle task.
#### Ruolo del facilitatore
Il facilitatore deve usare delle frasi che guidino l'utente durante un test di usabilità di tipo think aloud di questo tipo:
- "a cosa stai pensando?"
- "non scorragiarti, tenta ancora"
Non bisogna fare domande che possano mirare direttamente all'interazione col test, come:
- "a cosa serve quel bottone?"
- "perché hai cliccato lì?"
Non bisogna fare interferenza cognitiva del think-aloud
## Intervista o focus del group finale
Il gruppo al termine delle intervista deve riunirsi per discutere dei punti di forza e debolezza dell'applicazione, gli aspetti da migliorare e gli aspetti che gli utenti hanno gradito.
Per questo è utile predisporre un questionario ad uso dell'intervistatore.

Al termine di questo risultato si analizzano i dettagli dei dati e della registrazione, elencando i singoli problemi, e loro gravità. Si stipula un elenco degli interventi suggeriti e le loro priorità. Tutto questo verrà poi sulla stesura del rapporto di valutazione.
### Altre tecniche basate sul'utente
Altre tecniche basate sull'utente sono le inchieste, che si dividono in questionari online, focus group, interviste individuali.
Queste tecniche non possono sostituire i test di usabilità però.

Un ulteriore tecnica sono gli esperimenti di laboratorio statisicamente signficativi.
Degli esempi di esperimenti di laboratorio:
- Leggibilità di testi sul video dimensioni font, tipo di font, colori, ottimali ecc...
- Efficacia dei banner pubblicitari su pagine web.

Richiedono una metodoogia rigorosoa che qui non trattiamo, come scelta del camione e definizione delle ipotesi.
### Leggibilità oggi
Nel 2025 iOS rilascia Apple 26, con un nuovo linguaggio basato su trapsarenze e sfocature. Gli utenti ed esperti di accessibilità segnalano testi meno leggibili e contrasto insufficente in alcune schermate.
Apple quindi modifica il design durante la beta e rimanda alle impostazioni di accessiblità.

Questo lo si nota tramite la formulazione di ipotesi, si ipotizza che più trasparenza possa portare a una lettura più lenta. Alla luce dell'ipotesi si prende un campione di persone con e senza difficoltà diverse e le si analizza eseguendo un confronto statico tra le condizioni.
### Controllo di risposte fisiologiche
Le risposte fisiologiche sono notabili tramite l'utilizzo di alcune apparecchiature che permettono di condurre test relativi all'interazione dell'utente con il sistema, a livello fisico. In particolare ci si basa sui movimenti oculari e le apparecchiature per il rilevaento di reazioni emotive, come la sudorazione, l'attività cardiaca, il sonno e il tono muscolare.

Oggi le risposte fisilogiche si basano su queste 4:
- Eye tracking diffuso
- Sensori indossabili: come gli smartwatch
- EEG portatili: strumenti di ricerca che stimano il carico cognitivo durante l'interazione.
- Con cautela: i dati biometrici sono categorie particolari per il GDPR (art.9) consenso esplicito, dati minimi, interpetazione prudente.
## Classificazione dei problemi
A prescindere dalla tecnica di valutazione dei problemi utilizzata, i problemi individuati dovranno essere classificati sulla base della loro importanza:
- Problema irrilevante
- Problema secondario
- Problema rilevante
- Problema bloccante, deve necessariamente essere risolto prima che il sistema venga rilasciato
## Gravità e accessibilità
L'european accessibility act, dal 28 giugno 2025 questa direttiva che riguarda gli e-commerce, servizi bancari, biglietteria e trasprti, ecc...
I servizi già offerti prima di quella data hanno un periodo di transizione fino al 2030.

Un problema che impedisce a chi usa uno screen reader di completare un acquisto non è secondario è **bloccante**.
Per esempio un pulsante paga senza eticheta accessibile o un testo con contrasto insufficente è bloccante per l'utilizzatore.
