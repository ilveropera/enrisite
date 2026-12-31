# enrisite: guida rapida

sito jekyll: <https://ilveropera.github.io/enrisite/>  
repo: <https://github.com/ilveropera/enrisite>  
jekyll 4.3.x (vedi `Gemfile`).


## configurazione (`_config.yml`)

```yaml
title: enrisite
description: "enrisite"
baseurl: "/enrisite"
url: "https://ilveropera.github.io"

mastodon_url: "https://puntarella.party/@enri"

category_order:
  - "macro"
  - "medio"
  - "micro"
  - "immagini"
  - "slide"
  - "scritto"

collections:
  articles:
    output: true
    permalink: /articles/:title/

defaults:
  - scope:
      path: ""
      type: "articles"
    values:
      layout: "post"

plugins:
  - jekyll-target-blank
```

- `baseurl: "/enrisite"`: il sito vivo è in `https://ilveropera.github.io/enrisite/`; tutti i percorsi interni usano `relative_url`.
- `mastodon_url`: usato dal titolo "il mio feed:" in home e dal link "altri pensieri". per cambiare profilo si modifica qui.
- `category_order`: ordine delle sezioni del menu. valori attuali: macro, medio, micro, immagini, slide, scritto.
- `collections.articles` + `defaults`: l'articolo prende `layout: post` da qui; non serve scriverlo nel frontmatter.

## articoli

### nome file e URL

crea un `.md` in `_articles/`. **non serve la data nel nome** e l'URL dipende dal **nome del file**:

| file | URL |
|------|-----|
| `_articles/tesi porto.md` | `/articles/tesi-porto/` |

### frontmatter

```yaml
---
title: "titolo del mio articolo"
category: "nome-sezione"
date: 2026-08-15 10:00:00 +0200
date_display: "marzo 2026"
---
```

| campo | uso |
|-------|-----|
| `title` | titolo nel menu e h1 |
| `category` | sezione del menu(category_order: di config.yml); se manca, l'articolo non compare nel menu |
| `date` | ordina articoli e sezioni (l'ora non viene mostrata) |
| `date_display` | testo libero al posto della data (`"2007-2009"`, `"marzo 2026"`); con `""` la data non compare |
| `description` | descrizione per meta e anteprime social |
| `image` | immagine di anteprima social: `/assets/images/foto.jpg` |
| `video_url` | video di anteprima social (`og:video` / twitter player) |
| `vimeo_url` / `peertube_url` | alternative a `video_url`, usate se manca |

- `date` si scrive `AAAA-MM-GG HH:MM:SS +0200`.
- se manca `date_display`, la data appare in inglese (`13 Dec 2025`); scrivila sempre in italiano.
- `layout: post` arriva dai `defaults`: non va aggiunto.
- obbligatori: `title`, `category`, `date`.

### corpo

il titolo h1 lo mette già il layout; nel corpo usa `##` e `###`.

```markdown
_con chiara e giacomo_          <!-- corsivo -->
**grassetto**
`codice`

## sottotitolo
### sottotitolo

un paragrafo, poi un a capo forzato<br>
con il tag br.

> citazione

- lista
- di elementi

[testo del link](https://esempio.com)
```

- per andare a capo dentro un paragrafo: `<br>` oppure due spazi a fine riga.
- le righe vuote separano i paragrafi: non toglierle.

## categorie e menu

il menu (`_includes/navigation.html`) è generato dagli articoli: non c'è una lista da mantenere.

- legge tutte le `category` presenti in `_articles/`;
- le ordina secondo `category_order`; le categorie non elencate finiscono in fondo;
- dentro una categoria ordina per `date`, dal più recente;
- la categoria dell'articolo aperto si apre da sola e la voce è evidenziata.

per cambiare: **nuova sezione** = nuova `category`; **spostare** = cambia `category`; **ordine dentro la sezione** = cambia `date`; **ordine sezioni** = `category_order`.

### sezione `slide`

la categoria `slide` contiene **SECURITY**, un articolo il cui corpo è un iframe verso una presentazione HedgeDoc/reveal.js:

```yaml
title: "SECURITY"
category: "slide"
date: 2026-12-30 23:00:00 +0100
date_display: "dicembre 2026"
slide_url: "https://doc.cisti.org/p/aHAktj1Xab"
```

```html
<div class="slide-embed">
  <iframe src="{{ page.slide_url }}" title="{{ page.title }}" allowfullscreen></iframe>
</div>
```

- `slide_url` è il link della presentazione: lo usano l'iframe e il titolo (che apre HedgeDoc in una nuova scheda).
- la pagina prende la classe `page-slide` sul body; `.slide-embed` riempie lo spazio verticale rimasto senza bordo né margine; il titolo è centrato, nero, 80% (come "il mio feed:"), attaccato alla linea dell'header; la data è grigia a destra, stessa dimensione del titolo e attaccata alla linea; su mobile il titolo va a sinistra e la presentazione occupa tutta l'altezza sotto l'header.
- il titolo dell'iframe viene da `page.title`; non va ripetuto a mano.
- per cambiare presentazione modifica `slide_url`; per togliere la sezione elimina il file o cambia `category`.
- l'articolo compare anche nel feed atom, come tutti gli articoli.

### voci fisse nel menu

oltre agli articoli, in `_includes/navigation.html` ci sono due voci scritte a mano.

**tazzala**, primo elemento della categoria `immagini`:

```html
{% if cat == "immagini" %}
  <li class="tree-article-item">
    <a href="https://tazzala.tumblr.com" target="_blank" title="tazzala">tazzala</a>
  </li>
{% endif %}
```

**info**, in fondo al menu:

```html
<div class="tree-category info-category">
  <a href="{{ '/info/' | relative_url }}" class="info-btn {% if page.url == '/info/' %}active-link{% endif %}" style="text-decoration: none;">
    <span class="tree-icon" style="visibility: hidden;">&gt;</span>
    <span>info</span>
  </a>
</div>
```

per aggiungere un'altra voce fissa: crea la pagina, duplica questo blocco **sopra** quello di info e cambia `href`, testo e `page.url == '/.../'`.

## link interni

```markdown
[articolo]({{ '/articles/tesi-porto/' | relative_url }})
[info]({{ '/info/' | relative_url }})
[file]({{ '/assets/docs/motolab.pdf' | relative_url }})
[ancora]({{ '/articles/ricette/' | relative_url }}#olive-in-salamoia)
```

- regola unica: **sempre `relative_url`**; senza filtro il link online dà 404 perché manca `/enrisite`.
- lo slug è il nome del file, non il titolo. attenzione a maiuscole e `/` finale.
- gli URL sono case-sensitive.
- le pagine `.md` in radice possono essere riscritte da GitHub Pages (`jekyll-relative-links`), ma **gli articoli e i percorsi in html non vengono toccati**: non contare sulla correzione automatica.
- gli id delle ancore nascono dal titolo: `## olive in salamoia` → `#olive-in-salamoia`.

## link esterni

```markdown
[thingiverse](https://www.thingiverse.com/make:1026722)
[scrivimi](mailto:esempio@dominio.it)
```

`jekyll-target-blank` aggiunge `target="_blank" rel="noopener noreferrer"` **solo in locale**: la build di GitHub Pages lo ignora, quindi online i link esterni si aprono nella stessa scheda. per essere sicuro di aprirlo in una nuova scheda, scrivilo in html:

```markdown
<a href="https://www.casadom.org/roma-non-esiste.html" target="_blank" rel="noopener noreferrer">ROMANONESISTE</a>
```

lo stesso vale per i link in html dentro `_includes/` o `_layouts/`: lì `target` va messo a mano.

## immagini

```markdown
![descrizione della foto]({{ '/assets/images/nome-foto.jpg' | relative_url }})
```

- le immagini si impilano una sotto l'altra, alternate al testo. **non esiste carosello/lightbox**.
- prepara i file: max 2000px lato lungo, senza metadati con questo codice

```bash
mogrify -resize "2000x2000>" -quality 85 -strip *.jpg *.jpeg *.png
```

- nomi minuscoli e senza spazi: `scala_dettaglio.jpg`.
- i video `.mp4` stanno in `assets/images/` insieme alle foto.

## video

### include (peertube / youtube / vimeo)

```markdown
{% include video-player.html url="https://tubocatodico.bida.im/w/ofj9oxHkBCXhjQoLxweRg2" %}
{% include video-player.html url="https://www.youtube.com/watch?v=pvfeKZlSK2E" %}
{% include video-player.html url="https://vimeo.com/76979871" %}
```

l'include converte l'URL normale in embed: peertube `/w/` e `/videos/watch/`, youtube `watch`, `youtu.be`, `live`, `shorts`, vimeo. aggiunge anche il contenitore 16:9 responsive, `loading="lazy"`, `allowfullscreen` e, per peertube, `?color=808080`.

per un video verticale (reel, stories) il 16:9 lascia bande nere: meglio un `.mp4` locale.



### mp4 locale

```markdown
<video autoplay loop muted playsinline width="100%">
  <source src="{{ '/assets/images/nome_video.mp4' | relative_url }}" type="video/mp4">
  browser non supporta i video
</video>
```

`muted` è obbligatorio per l'autoplay; `playsinline` evita il fullscreen su iphone. gli `<video>` non hanno il bordo delle immagini.


## pdf

```markdown
{% include pdf-viewer.html url="/assets/docs/nome-documento.pdf" %}
```

- il pdf viene mostrato pagina per pagina con pdf.js (da CDN), con navigazione, contatore, fullscreen e link di download.
- il path scritto qui parte da `/assets/`: **non** usare `relative_url` dentro l'include.


## pagine fisse

pagina con voce nel menu: crea un `.md` in radice con `layout: default`, `title`, `permalink` e poi aggiungi la voce in `_includes/navigation.html` (vedi "voci fisse nel menu").

```markdown
---
layout: default
title: "contatti"
permalink: /contatti/
---

# contatti

scrivimi a esempio@dominio.it
```

pagina nascosta: stessa cosa ma **senza** toccare il menu.

```markdown
---
layout: default
title: "cv"
permalink: /cv/
---

# cv

[scarica il cv]({{ '/assets/docs/cv_perini.pdf' | relative_url }})
```

se vuoi lo stile degli articoli, avvolgi il contenuto a mano:

```html
<div class="article-container">
  <header class="article-header">
    <h1 class="article-title">contatti</h1>
  </header>
  <section class="article-body">
    <p>scrivimi a esempio@dominio.it</p>
  </section>
</div>
```

## home, feed rss

la home (`index.html`) è:

```html
<h2 class="feed-title">
  <a href="{{ site.mastodon_url }}" target="_blank" rel="me">il mio feed:</a>
</h2>

<div class="mastodon-feed-container" id="mastodon-feed">
  <p class="feed-loading">caricamento...</p>
</div>

{% include footer.html %}
```

- il titolo "il mio feed:" è **fuori** da `#mastodon-feed`: il js svuota quel contenitore all'avvio.
- "il mio feed:" è centrato, grassetto, 80% e attaccato alla linea dell'header (`.feed-title` + `.page-home .main-content` in `style.css`).
- il feed è caricato dal browser con `loadMastodonFeed()` in `assets/js/main.js`: non serve ricompilare dopo un post.
- l'API usa l'**id numerico** dell'account: cambiando profilo aggiorna anche l'URL in `main.js`, non solo `mastodon_url`.
- i video linkati (peertube/youtube/vimeo) diventano iframe; l'anteprima video sta sopra il testo, gli allegati Mastodon sotto.
- in fondo alla home `_includes/footer.html` mette "altri pensieri >" sempre verso `site.mastodon_url`.

il sito pubblica `feed.xml` con gli ultimi **20** articoli, con l'html completo e i percorsi interni resi assoluti. la pagina `info.md` linka il feed del sito; il feed nativo di Mastodon (`https://puntarella.party/@enri.rss`) non è linkato.

## dettagli tecnici

- ogni sessione sceglie uno dei sei font in `assets/fonts/` (Cascadia Code, Iosevka, Victor Mono, Departure Mono, Commit Mono, Space Grotesk) e uno dei cinque colori acido; le liste sono in `_layouts/default.html`. I font sono self-hostati: nessuna richiesta a Google Fonts. al refresh cambiano di proposito.
- le cartelle del menu ricordano lo stato in `localStorage` (`enri-open-categories`); il refresh lo azzera.
- servono rete per pdf.js (cdnjs) e API Mastodon.
- i video incorporati da link stanno sopra il testo; gli allegati Mastodon sotto (ordine in `loadMastodonFeed()`).

## lavorare in locale

```bash
bundle install
bundle exec jekyll serve --livereload
```

apri `http://localhost:4000/enrisite/` (il `/enrisite/` è il `baseurl`; senza non vedi il sito).

```bash
bundle exec jekyll build              # build in _site/
bundle exec jekyll build --trace      # solo gli errori
bundle exec jekyll serve --baseurl "" # anteprima in radice, solo per prove
```

prima di pubblicare:

- [ ] build senza errori
- [ ] l'articolo è nella categoria giusta e nell'ordine giusto
- [ ] link, immagini e file usano `relative_url`
- [ ] push su GitHub: il sito si aggiorna su `https://ilveropera.github.io/enrisite/`

## problemi comuni

| sintomo | causa probabile | rimedio |
|---------|-----------------|---------|
| immagine rotta online, ma in locale si vede | manca `relative_url` | passa `/assets/images/...` da `relative_url` |
| link interno → 404 | slug sbagliato, maiuscola o `/` finale | verifica `/articles/<nome-file>/` e aggiorna i link |
| articolo non appare nel menu | manca `category` | aggiungi/correggi `category` |
| categoria in fondo al menu | non è in `category_order` | aggiungila in `_config.yml` |
| categoria doppia | grafia diversa (`Macro` / `macro`) | uniforma la grafia |
| ordine articoli sbagliato | `date` sbagliata | correggi `date:` |
| data in inglese | manca `date_display` | aggiungi `date_display: "..."` |
| link esterno stessa scheda | GitHub Pages ignora `jekyll-target-blank` | scrivi il link in html con `target` |
| video nero | URL non embed o istanza che blocca | usa l'include con URL normale o correggi l'embed |
| mp4 che non parte da solo | manca `muted`/`playsinline` | aggiungi gli attributi |
| pdf lento | file troppo grande | comprimi o usa un link di download |
| "il mio feed:" sparisce | è dentro `#mastodon-feed` | mettilo fuori dal contenitore |
| font/colore cambiano a ogni refresh | scelta casuale di sessione | voluto (`default.html`) |

## dove si cambia cosa

| cosa | dove |
|------|------|
| URL di un articolo | nome del file in `_articles/` |
| ordine delle sezioni | `category_order` in `_config.yml` |
| link profilo Mastodon | `mastodon_url` in `_config.yml` |
| feed Mastodon (account) | URL API in `assets/js/main.js` |
| titolo "il mio feed:" | `index.html` + `.feed-title` in `style.css` |
| font casuale | lista in `_layouts/default.html` + file in `assets/fonts/` |
| stile del sito | `assets/css/style.css` |
| voci fisse del menu | `_includes/navigation.html` |
| link esterno in nuova scheda | html con `target` |
| presentazione slide | `slide_url` in `_articles/security.md` |
| pagina fissa | `.md` in radice + voce in `navigation.html` |
## regole base

- si scrive in `_articles/`, `assets/`, `_includes/`, `_layouts/`, `_config.yml` e nei `.md` in radice. `_site/` e `.jekyll-cache/` sono generati: non toccarli.
- ogni percorso interno passa da `relative_url` (il sito è in `/enrisite/`, non in radice):
  `{{ '/percorso/' | relative_url }}`
- gli articoli stanno in `_articles/`; l'URL è `/articles/<slug-del-file>/`, non il `title`.
- dopo le modifiche: `bundle exec jekyll build`. per l'anteprima: `bundle exec jekyll serve --livereload`.
- `README.md` è pubblicato online.
- github pages gira in safe mode: `jekyll-target-blank` non viene eseguito online; per un link esterno in nuova scheda serve html con `target`.
- per un AI: leggi questa sezione, `_config.yml` e i file coinvolti in `_layouts/` e `_includes/` prima di modificare; non toccare `_site/` e non aggiungere plugin che GitHub Pages non esegue.

## struttura

```
SITO_jakyll/
├── _config.yml
├── index.html              # home: "il mio feed:" + feed mastodon + "altri pensieri"
├── info.md                 # pagina fissa /info/, in menu
├── cv.md                   # pagina nascosta /cv/
├── feed.xml                # feed atom /feed.xml
├── _articles/              # gli articoli (collezione jekyll)
├── _layouts/
│   ├── default.html        # head, header, sidebar, script
│   └── post.html           # pagina articolo (titolo, data, corpo)
├── _includes/
│   ├── navigation.html     # menu a albero
│   ├── sidebar.html
│   ├── date-display.html
│   ├── video-player.html   # embed peertube/youtube/vimeo
│   ├── pdf-viewer.html     # lettore pdf
│   └── footer.html
├── assets/
│   ├── css/style.css       # tutti gli stili + @font-face
│   ├── js/main.js          # menu, pdf, feed mastodon
│   ├── fonts/              # woff2 self-hostati + OFL.txt
│   ├── images/             # foto e mp4
│   └── docs/               # pdf
├── _site/                  # generato: non modificare (in .gitignore)
└── README.md
```
