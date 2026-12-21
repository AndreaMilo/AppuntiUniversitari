## Punti tipici che appaiono all'esame
Sia nelle domande aperte che chiuse sono presenti questi punti fondamentali da tenere a mente prima di spiegare cos'è l'html:
- In HTML5 l'attributo `type` dell'elemento `<input>` è stato esteso fino a supportare **23 tipologie di campi di input**, diversamente dall'HTML4 dove erano 10
- Il tag `<footer>` contiene tutti i contenuti visualizzati in fondo alla sezione di quella pagina
- i **microdata** sono metadati non visibili all'utente che servono ad enfatizzare la semantica della pagina, migliorando l'indicizzazione nei motori di ricerca (SEO).
  Per esempio immaginiamo di avere la seguente pagina web con le informazioni di una persona/libro:
  ```html
  <div>
	  <h1>Informatica Teorica</h1>
	  <p>Autore: Mario Rossi</p>
	  <p>Prezzo: 25.00€</p>
  </div>
  ```
  Un utente umano capisce subito che _"Informatica Teorica"_ è il titolo di un libro, _"Mario Rossi"_ è l'autore e _"25.00 €"_ è il prezzo.
  Tuttavia, per un motore di ricerca (come Google) o uno strumento automatico, questo è solo **testo generico** contenuto in tag generici (`<h1>`, `<p>`). Il computer non "sa" con certezza se Mario Rossi sia l'autore, il personaggio principale di una storia o un cliente. Per questo si ricorre ai microdata. I **Microdata** aggiungono particolari attributi (`itemscope`, `itemtype`, `itemprop`) ai tag HTML esistenti. **Non cambiano l'aspetto visivo** della pagina per l'utente, ma danno al motore di ricerca la **semantica esatta** di ciascun dato.
  
  ```html
<!-- itemscope indica che questo blocco descrive un elemento specifico -->
<!-- itemtype definisce il "tipo" di elemento, in questo caso un Libro (Book) -->
<div itemscope itemtype="https://schema.org/Book">

    <!-- itemprop="name" indica che questo è il titolo del libro -->
    <h1 itemprop="name">Informatica Teorica</h1>

    <!-- itemprop="author" indica che questo è l'autore -->
    <p>Autore: <span itemprop="author">Mario Rossi</span></p>

    <!-- itemprop="offers" indica l'offerta commerciale / prezzo -->
    <div itemprop="offers" itemscope itemtype="https://schema.org/Offer">
        <p>Prezzo: <span itemprop="price">25.00</span> <meta itemprop="priceCurrency" content="EUR">€</p>
    </div>

</div>
  ```
  In questo modo il motore di ricerca capisce che il tipo di oggetto è un libro e può comparire in un **Rich Snippet**, mostrando risultati migliori.
- Il tag `<audio>` Consente di inserire un file audio all'interno della pagina riproducendolo tramite un player integrato; la compatibilità dei formati dipende dal **dispositivo/browser** utilizzato dall'utente.
- il tag `<canvas>` crea una tela grafica sulla quale siu possono creare animazioni di elementi tramite le funzioni di **JavaScript**
- **Style CSS3**: Un codice di stile definito **inline** (cioè direttamente all'interno di un tag HTML con l'attributo `style`) **sovrascrive** lo stile definito in un foglio esterno o nella sezione `<head>`.
  In CSS3 abbiamo un tpo di dato chiamato **selettore**, i quali possono essere:
	- `.name` (con il punto): seleziona tutti gli elementi HTML appartenenti alla **classe** `name`.
	- `#name` (con il cancelletto): seleziona l'unico elemento avente l'**ID** `name`.
	- `tag` (solo nome del tag): seleziona tutti gli elementi di quel determinato **tipo di tag** (es. `p`, `h1`).
### Cos'è una classe cosa è un ID
Secondo w3school [Inserire link cliccabile di W3S] il sito più famoso su cui andare ad apprendere tutta la logica di html.
>[!NOTE] ID
> L'ID è un **identificatore unico**. Funziona esattamente come il codice di una matricola, all'intero  di una pagina HTML non possono esistere due elementi con lo stesso ID.

- **Utilizzo tipico:** Si usa per identificare elementi unici e strutturali della pagina (es. la barra di navigazione principale, la form di login, il piè di pagina principale).
- **Sintassi CSS:** Nel foglio di stile CSS si seleziona preceduto dal simbolo del **cancelletto (`#`)**.
![[Pasted image 20261221140211.png]]

>[!NOTES] La classe
> Una classe è un **etichetta di gruppo**. Funziona come una categoria e può essere usata su più elementi. Uno stesso elemento può avere più classi

 Si usa quando più elementi (anche diversi tra loro) devono condividere lo stesso stile visivo o lo stesso comportamento (es. tutti i bottoni del sito, tutti i paragrafi di evidenziamento, tutte le immagini con bordo). Nel foglio di stile CSS si seleziona preceduto dal punto (`.`).
 ![[Pasted image 20261221144420.png]]
 In termini di **priorità CSS (specificità)**, le regole definite tramite **ID** sono più "forti" di quelle definite tramite **Classe**.
Se lo stesso elemento ha uno stile definito sia tramite ID che tramite classe che vanno in conflitto (es. `#testo { color: red; }` e `.testo { color: blue; }`), prevarrà lo stile indicato dall'**ID** (diventerà rosso).
## Evoluzione e vantaggi di HTML5
Agli esordi del Web, le pagine erano costituiti da semplici ipertesti testuali. Con l'aumento delle prestazioni della rete e il cambio di esigenze degli utenti, i contenuti multimediali complessi venivano integrati tramite plugin proprietari (es. **Adobe Flash**). Nel 2014 il W3C ha rilasciato lo standard **HTML5**, abbandonando i plugin esterni a favore di soluzioni native, più leggere ed efficienti.

I vabtaggi fondamentali di html5 sono:
- **Interattività nativa**: gestione di animazioni, audio e video senza l'uso di pulg in esterni
- **Pulizia del codice**: sintassi snella che migliora la velocità di caricamento e la leggibilità da parte dei motori di ricerca
- **Semantica intuitiva**: i tag defiscono le porizioni strutturali del documento (`<header>`, `<nav>`, `<article>`, `<section>`, `<footer>`)
- **Form efficaci**: controlli e validazioni native dei dati nei campi di input senza dover richiamare JS esterni
- **Compatibilità cross-browser**: supporto uniforme garantito dai moderni browser destkop e mobile
- **Cache non in linea**: possibilità di visualizzare il sito web (in parte) anche senza internet
- **Abbandono dei tradiozni cookie**: introduzione di `LocalStorage` e `SessionStorage` per salvare dati in locale con maggiore velocità, capacità e sicurezza.
- **Geolocalizzazione**: funzionalità nativa utilizzabile in qualsiasi punto della pagina per definire la posizione
- **SEO**: informazioni semantiche strutturate nei dati di ricerca che aggiungo informazioni oltre ai classici tag title e description
- **Fogli di stile moderni CSS3**: Gestione nativa di elementi estetici come bordi arrotondati, sfumature, ombreggature ed effetti di transizione. 
  >[!NOTE] Nota di Andrea 
  >    Alcuni plug in come bootstrap lo facevano al tempo, ora è integrato
### JavaScript
**JavaScript (JS)** è il **linguaggio di programmazione del Web** che rende le pagine HTML **dinamiche e interattive**.
Per capire la differenza all'interno di un sito web:
- **HTML** crea la **struttura** (il "scheletro": testi, titoli, immagini).
- **CSS** definisce lo **stile** (l'estetica: colori, font, layout).
- **JavaScript** aggiunge il **comportamento** (la "mente": cosa succede quando l'utente interagisce).

Con JavaScript una pagina web non è solo una scheda statica da leggere, ma diventa un'applicazione attiva in grado di:

1. **Rendere la pagina reattiva agli eventi**: mostrare menu a comparsa al click, validare i form prima dell'invio, creare animazioni o gallerie di immagini.
2. **Aggiornare i contenuti in tempo reale**: modificare testi, colori o immagini senza dover ricaricare l'intera pagina (es. la chat che riceve un nuovo messaggio).
3. **Disegnare sul `<canvas>`**: controllare pixel per pixel la "tela" grafica di HTML5 per creare grafici interattivi, mappe o videogiochi nel browser.
### Struttura semantica della pagina html5
Con la semantica di html5 si attribuisce una nuova struttura che non si basa più sull'uso dei blocchi di contenitore generici precedenti (ovvero racchiudere le istruzioni di un area tra i `div`).

- **Prima (HTML4/XHTML)**: La pagina veniva suddivisa mediante contenitori generici del tipo `<div id="header">`, `<div id="nav">`, `<div class="post">`, `<div id="footer">`.
- **Dopo (HTML5)**: Ogni area della pagina ha un tag dedicato con valore semantico proprio.
#### Intestazione del Documento
- **Doctype Semplificato**:
    ```
    <!DOCTYPE html>
    ```
    _(In HTML4 la dichiarazione era verbosa e complessa)_.
- **Intestazione `<head>` e META Tag**:
    Contiene le impostazioni che non vengono visualizzate direttamente nella pagina ma servono al browser e ai motori di ricerca:
    ```
    <head>
        <meta charset="UTF-8">
        <meta name="description" content="Esercizio di IUM">
        <meta name="keywords" content="HTML5, CSS3, IUM, Universita">
        <meta name="author" content="Nome Studente">
        <title>Titolo della Pagina</title>
    </head>
    ```
#### Nuovi tag
1. `Article`: rappresenta un contenuto autonomo e indipendente dalla pagina, concepito per esser distribuito o riutlizzato
   ![[Pasted image 20261221151853.png]]
2. `Header`: rappresenta l'intestazione di una pagina o di una singola sezione. Può essere presente più volte all'interno del medesimo documento
   ![[Pasted image 20261221152204.png]]
3. `Section`: Indica una sezione generica all'interno del documento, utilizzata per raggruppare argomenti omogenei. Di norma contiene un titolo esplicativo iniziale, per identificare una canzone
   ![[Pasted image 20261221174936.png]]
4. `Aside`: racchiude informazioni secondarie collegate al contenuto principale, come barre laterali, box con note correlate e pubblicità
   ![[Pasted image 20261221175052.png]]
5. `Footer`: Cotneien le informazioni di piè di pagina, sia generali come il copywright del sito che le noti legali della sezione, i contatti ecc...
   ![[Pasted image 20261221175136.png]]
## Gestione dei contenuti e dei Web Form
L'elemento `<figure>` raggruppa contenuti autonomi come illustrazioni, diagrammi, foto o blocchi di codice. Il tag `<figcaption>` definisce la didascalia esplicativa visibile associata.

``` html
<figure>
    <img src="sede-dipartimento.jpg" alt="Dipartimento di Informatica" title="Sede del DIB" width="400" height="200" />
    <figcaption>Vista esterna della sede del Dipartimento.</figcaption>
</figure>
```
#### Elementi di input
HTML5 introduce il controllo nativo dei dati inseriti nei form direttamente dal browser, evitando funzioni scritte a mano di Js di controllo.

Ad esempio il campo di input per l'email: **`input type="email"`**, verifica automaticamente che la stringa inserita rispetti la sintassi di un indirizzo e-mail valido prima dell'invio del modulo. L'attributo booleano `multiple` consente l'inserimento di più indirizzi.
```html
<form name="registrazione" method="post" action="/send">
    <label>Email:
        <input type="email" name="email" placeholder="nome@dominio.it" required>
    </label>
    <input type="submit" value="Registrati">
</form>
```

Il tipo di input di ricerca:  `input type="search"` è un campo di ricerca che, in base all'interfaccia utente/browser, aggiunge una "X" per azzerare il testo inserito o mostra bordi arrotondati.
```html
<form name="ricerca" method="post" action="/search">
    <label>Cerca:
        <input type="search" name="keyword" placeholder="HTML5, CSS3..." required maxlength="50" autocomplete="on">
    </label>
    <input type="submit" value="Ricerca">
</form>
```
#### Contenuti Multimediali
Per quanto riguarda il campo audio-visivo HTML5 lo divide in tag già autoctoni suoi:
- **`<audio>`**: Integra un lettore audio nativo.
  ```html
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    Il tuo browser non supporta l'elemento audio.
</audio>
  ```

- **`<canvas>`**: Elemento contenitore utilizzabile come "superficie da disegno" tramite script JavaScript. `<canvas id="myCanvas" width="200" height="100"></canvas>`
## CSS3 e Fogli di Stile
Il CSS3 usa uno stile a **cascata**, ovvero indica la gerarchia con cui il browser applica le regole di stile quando un medesimo elemento è associato a più definizioni.
Chi sta sopra viene applicato per primo riversandosi su chi sta sotto.
La gerarchia segue queste regole:
- Lo stile **inline** è il primo e sovrascrive gli altri
- Lo stile **Interno**, quello definito nel tag `<style>` dentro la sezione di `<head>`
- Stile **Esterno** è quello collegato al file `.css` che si collega tramite link a monte del file html, `<link rel="stylesheet">`

![[Pasted image 20261221180301.png]]
## Ripasso per l'esame
![[Pasted image 20261221180404.png]]