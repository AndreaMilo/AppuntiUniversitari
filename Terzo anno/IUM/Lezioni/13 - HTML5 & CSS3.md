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
Secondo w3school il sito più famoso su cui andare ad apprendere tutta la logica di html.
>[!NOTE] ID
> L'ID è un **identificatore unico**. Funziona esattamente come il codice di una matricola, all'intero  di una pagina HTML non possono esistere due elementi con lo stesso ID.

- **Utilizzo tipico:** Si usa per identificare elementi unici e strutturali della pagina (es. la barra di navigazione principale, la form di login, il piè di pagina principale).
- **Sintassi CSS:** Nel foglio di stile CSS si seleziona preceduto dal simbolo del **cancelletto (`#`)**.
![[Pasted image 20261221140211.png]]
