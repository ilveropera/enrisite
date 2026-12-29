# guida: come aggiungere contenuti al sito

questa guida descrive come funziona **enrisite** (sito jekyll) e come modificarlo: articoli, foto, video, pdf, link interni ed esterni, pagine fisse e menu.

- sito online: <https://ilveropera.github.io/enrisite/>
- repository: <https://github.com/ilveropera/enrisite>
- versione jekyll: 4.3.x (vedi `Gemfile` / `Gemfile.lock`)

> [!NOTE]
> questo file `README.md` **viene pubblicato anche online** (jekyll lo copia nel sito): non inserire dati riservati, indirizzi mail private o note personali.
> online lo trovi su `https://ilveropera.github.io/enrisite/README.md`.

---

## indice

1. [struttura del progetto](#1-struttura-del-progetto)
2. [configurazione](#2-configurazione-configyml)
3. [creare un articolo](#3-creare-un-articolo)
4. [categorie e menu](#4-categorie-e-menu)
5. [link interni](#5-link-interni)
6. [link esterni](#6-link-esterni)
7. [foto e immagini](#7-foto-e-immagini)
8. [video](#8-video)
9. [pdf sfogliabile](#9-pdf-sfogliabile)
10. [pagine fisse](#10-pagine-fisse)
11. [homepage: feed mastodon e rss](#11-homepage-feed-mastodon-e-rss)
12. [dettagli tecnici (le "altre cose" nel codice)](#12-dettagli-tecnici-le-altre-cose-nel-codice)
13. [lavorare in locale](#13-lavorare-in-locale)
14. [cheat sheet](#14-cheat-sheet)
15. [checklist nuovo articolo](#15-checklist-nuovo-articolo)
16. [problemi comuni](#16-problemi-comuni)
17. [cosa è cambiato in questa guida](#17-cosa-è-cambiato-in-questa-guida)
18. [modifiche recenti al codice](#18-modifiche-recenti-al-codice)

---

## 1. struttura del progetto

```
SITO_jakyll/
├── _config.yml             # configurazione: baseurl, collezione articles, categorie
├── Gemfile / Gemfile.lock  # dipendenze ruby (jekyll 4.3, jekyll-target-blank)
├── index.html              # home: titolo "feed mastodon" + feed + "altri pensieri"
├── info.md                 # pagina fissa /info/ (in menu)
├── cv.md                   # pagina fissa /cv/ (NON in menu: pagina "nascosta")
├── feed.xml                # feed atom del sito, servito su /feed.xml
├── _articles/              # ← qui vanno gli articoli (collezione jekyll)
├── _layouts/
│   ├── default.html        # <html>, <head>, meta social, header, sidebar, script
│   └── post.html           # impaginazione articolo (titolo, data, corpo)
├── _includes/
│   ├── sidebar.html        # contenitore del menu
│   ├── navigation.html     # menu a albero, generato dalle categorie
│   ├── date-display.html   # mostra date_display oppure date
│   ├── video-player.html   # embed video responsive (peertube / youtube / vimeo)
│   ├── pdf-viewer.html     # pdf sfogliabile (pdf.js)
│   └── footer.html         # link "altri pensieri" verso mastodon
├── assets/
│   ├── css/style.css       # tutti gli stili
│   ├── js/main.js          # menu mobile, albero categorie, pdf, feed mastodon
│   ├── images/             # foto E video mp4
│   └── docs/               # pdf scaricabili / sfogliabili
├── _site/                  # SITO GENERATO dalla build: non modificare (in .gitignore)
└── .jekyll-cache/          # cache di build (in .gitignore)
```

regola d'oro: **si scrive solo dentro `_articles/`, `assets/`, i file `.md` in radice, `_includes/` e `_config.yml`**. tutto il resto è infrastruttura.

---

## 2. configurazione (`_config.yml`)

```yaml
title: enrisite
description: "enrisite"
baseurl: "/enrisite"
url: "https://ilveropera.github.io"

# profilo mastodon: unico punto da modificare per cambiare il link
mastodon_url: "https://puntarella.party/@enri"

category_order:
  - "macro"
  - "medio"
  - "micro"
  - "immagini"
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

cosa significano le voci che contano davvero:

| voce | effetto |
|------|---------|
| `baseurl: "/enrisite"` | il sito online vive in una **sottocartella** (`/enrisite/...`), non in radice. questo è il motivo per cui tutti i percorsi interni devono passare da `relative_url` (vedi [§5](#5-link-interni)). |
| `url` | dominio di pubblicazione, usato per i link assoluti del feed e delle anteprime social. |
| `mastodon_url` | indirizzo del profilo mastodon: è usato dal titolo **"feed mastodon"** in home e dal link "altri pensieri" in fondo alla home. per cambiare profilo si modifica **solo questa riga**. |
| `collections.articles` | gli articoli sono una **collezione**, non `_posts`: non serve la data nel nome del file. |
| `permalink: /articles/:title/` | l'indirizzo di un articolo si costruisce dal **nome del file**. |
| `defaults` | ogni file in `_articles/` riceve automaticamente `layout: post`: non va scritto nel frontmatter. |
| `category_order` | ordine fisso delle sezioni nel menu. valori attuali: macro, medio, micro, immagini, scritto. |
| `plugins` | `jekyll-target-blank` aggiunge `target="_blank"` e `rel="noopener noreferrer"` ai link esterni. **funziona solo in build locale** (vedi [§6](#6-link-esterni)). |

---

## 3. creare un articolo

### 3.1 nome del file e indirizzo (URL)

crea un file `.md` dentro `_articles/`. **non serve la data nel nome** (a differenza di `_posts/`).

l'indirizzo pubblico non dipende dal `title`, ma dal **nome del file**: gli spazi diventano trattini, le maiuscole restano.

| nome del file | indirizzo generato |
|---------------|--------------------|
| `_articles/tesi porto.md` | `/articles/tesi-porto/` |
| `_articles/casaletto.md` | `/articles/casaletto/` |
| `_articles/porto fluviale rec house.md` | `/articles/porto-fluviale-rec-house/` |
| `_articles/un cortile che diventa CIRCO.md` | `/articles/un-cortile-che-diventa-CIRCO/` |

> [!IMPORTANT]
> - **rinominare un file cambia l'URL** e rompe i link interni che lo puntano (vanno cercati e aggiornati a mano).
> - gli indirizzi sono **case-sensitive**: verificato online, `/articles/un-cortile-che-diventa-CIRCO/` → 200 ma `/articles/un-cortile-che-diventa-circo/` → 404.
> - per i nuovi file usa nomi semplici, tutti minuscoli, con i trattini: `2026-nuovo-progetto.md`, `sala-da-te-2.md`.
> - evita spazi e accenti nel nome (funzionano, ma vengono codificati in `%20` e sono facili da sbagliare nei link).

### 3.2 frontmatter (l'intestazione del file)

ogni articolo inizia con un blocco `---`:

```yaml
---
title: "titolo del mio articolo"
category: "nome-sezione"
date: 2026-08-15 10:00:00 +0200
date_display: "marzo 2026"
---
```

ecco **tutti** i campi che il codice legge davvero:

| campo | cosa fa | obbligatorio |
|-------|---------|:---:|
| `title` | titolo nel menu e nella pagina (h1) | sì |
| `category` | sezione del menu in cui appare l'articolo | sì |
| `date` | data/ora usata per l'ordinamento nel menu | sì |
| `date_display` | testo libero al posto della data (`"2007-2009"`, `"marzo 2026"`…). con `""` la data **non viene mostrata** | no |
| `description` | descrizione per i motori di ricerca e le anteprime social | no |
| `image` | immagine di anteprima social, percorso dalla radice: `/assets/images/foto.jpg` | no |
| `video_url` | video di anteprima social (`og:video` / twitter player) | no |
| `vimeo_url` / `peertube_url` | come sopra, usati solo se `video_url` non c'è | no |
| `layout` | **non serve**: arriva dai `defaults` di `_config.yml` | no |

note pratiche:

- `date`: l'ora non viene mostrata, serve solo a ordinare. il formato usato in tutti gli articoli è `AAAA-MM-GG HH:MM:SS +0200`.
- se non metti `date_display`, la data appare come `13 Dec 2025` (mesi in inglese, formato `%d %b %Y`). meglio scriverla sempre in italiano.
- `date_display: ""` è il trucco usato in `ricette.md` per **non mostrare nessuna data**.
- se manca `category`, l'articolo **non compare nel menu** (l'URL funziona lo stesso, ma diventa una pagina nascosta).

### 3.3 corpo dell'articolo (markdown)

sintassi usata negli articoli esistenti:

```markdown
_con chiara e giacomo_          <!-- corsivo -->
**grassetto**
`codice`

## sottotitolo (h2)
### sottotitolo (h3)

un paragrafo normale, poi un a capo forzato<br>
con il tag br.

> citazione

- lista
- di elementi

[testo del link](https://esempio.com)
```

dettagli che ricorrono nel sito:

- il titolo h1 lo mette già il layout: dentro il corpo usa `##` e `###`.
- per andare a capo dentro un paragrafo: `<br>` (usato in `motolab.md`, `sala da te.md`, `tesi porto.md`) oppure due spazi a fine riga (usato in `ricette.md`).
- le righe vuote separano i paragrafi: **non toglierle**, altrimenti il testo si incolla.

---

## 4. categorie e menu

il menu laterale (`_includes/navigation.html`, inserito da `_includes/sidebar.html`) è **generato automaticamente** dagli articoli: non c'è una lista da mantenere.

come funziona:

1. legge tutte le `category` distinte presenti in `_articles/`.
2. le ordina secondo `category_order` in `_config.yml`; le categorie non elencate finiscono **in fondo**, nell'ordine in cui compaiono negli articoli.
3. dentro ogni categoria gli articoli sono ordinati per `date`, **dal più recente al più vecchio**.
4. la categoria dell'articolo che stai leggendo si apre da sola e la voce è evidenziata (classe `active`).
5. lo stato aperto/chiuso delle cartelle è ricordato in `localStorage` (`enri-open-categories`)… ma viene azzerato a ogni **refresh** della pagina (vedi [§12](#12-dettagli-tecnici-le-altre-cose-nel-codice)).

quindi:

- **nuova sezione**: basta scrivere una nuova `category:` in un articolo.
- **spostare un articolo**: cambia `category:`.
- **cambiare l'ordine dentro una sezione**: cambia `date:`.
- **cambiare l'ordine delle sezioni**: modifica `category_order` in `_config.yml`.

### voci fisse e link speciali nel menu

due cose non nascono dagli articoli e sono scritte a mano in `_includes/navigation.html`:

1. **tazzala** — link esterno mostrato come primo elemento della categoria `immagini`:

```html
{% if cat == "immagini" %}
  <li class="tree-article-item">
    <a href="https://tazzala.tumblr.com" target="_blank" title="tazzala">
      tazzala
    </a>
  </li>
{% endif %}
```

2. **info** — voce fissa in fondo al menu, con la classe `info-category` (senza freccia, stile diverso):

```html
<div class="tree-category info-category">
  <a href="{{ '/info/' | relative_url }}" class="info-btn {% if page.url == '/info/' %}active-link{% endif %}" style="text-decoration: none;">
    <span class="tree-icon" style="visibility: hidden;">&gt;</span>
    <span>info</span>
  </a>
</div>
```

per aggiungere un'altra voce fissa (es. "contatti"): crea la pagina, poi duplica questo blocco **sopra** quello di info e cambia href, testo e il confronto `page.url == '/contatti/'`. il `{% if %}` serve solo a evidenziare la voce quando sei su quella pagina.

---

## 5. link interni

regola unica: **ogni percorso interno passa da `relative_url`**.

```markdown
[testo del link]({{ '/percorso/' | relative_url }})
```

il filtro `relative_url` antepone il `baseurl` (`/enrisite`) e rende il link corretto sia in locale sia online. senza filtro il link si rompe online.

### 5.1 link a un altro articolo

l'indirizzo è lo **slug del nome file** (vedi [§3.1](#31-nome-del-file-e-indirizzo-url)), non il titolo:

```markdown
[porto fluviale occupato]({{ '/articles/tesi-porto/' | relative_url }})
[il cortile che diventa CIRCO]({{ '/articles/un-cortile-che-diventa-CIRCO/' | relative_url }})
```

esempi reali: in `openhouse.md` e `prototipox.md` trovi il link a `/articles/tesi-porto/`; in `sala da te.md` e `tesi porto.md` il link a `/articles/un-cortile-che-diventa-CIRCO/`.

### 5.2 link a una pagina fissa

```markdown
[info]({{ '/info/' | relative_url }})
[curriculum]({{ '/cv/' | relative_url }})
```

### 5.3 link a un file (pdf, ecc.)

```markdown
[scarica il pdf]({{ '/assets/docs/motolab.pdf' | relative_url }})
```

esempio reale in `porto fluviale rec house.md`:

```markdown
[qui altre parole]({{'/assets/docs/CEF_619_CHAPITRE 7.pdf' | relative_url }})
```

nel file reale lo spazio dopo `{{` c'è (`{{'/assets/docs/...`). con o senza spazio funziona uguale: scegli uno stile e mantienilo.

### 5.4 link a un punto preciso della pagina (ancora)

i titoli `##` e `###` ricevono un `id` automatico generato dal testo (minuscolo, spazi → `-`). esempio: `## olive in salamoia` diventa `id="olive-in-salamoia"`, quindi:

```markdown
[le olive]({{ '/articles/ricette/' | relative_url }}#olive-in-salamoia)
```

### 5.5 errore classico

```markdown
<!-- SBAGLIATO negli articoli: online dà 404, perché manca /enrisite -->
[tesi porto](/articles/tesi-porto/)
![foto](/assets/images/porto1.png)
```

```markdown
<!-- GIUSTO -->
[tesi porto]({{ '/articles/tesi-porto/' | relative_url }})
![foto]({{ '/assets/images/porto1.png' | relative_url }})
```

verifica fatta sul sito online: `https://ilveropera.github.io/assets/images/ciabatta.jpg` → **404**, mentre `https://ilveropera.github.io/enrisite/assets/images/ciabatta.jpg` → **200**.

> [!NOTE]
> c'è un'eccezione che può trarre in inganno: la build di github pages esegue `jekyll-relative-links` sulle **pagine `.md` della radice** e riscrive i link markdown assoluti che puntano a un file esistente, aggiungendo `/enrisite`. è per questo che i link di `cv.md` (scritti `/assets/docs/...`, senza filtro) funzionano online.
> ma: **gli articoli** (`_articles/`) sono documenti di una collezione e **non** vengono riscritti, e i percorsi scritti in **html** (iframe, `<video>`, `<img>`…) non vengono toccati.
> quindi la regola resta una sola: **usa sempre `relative_url`** e non contare sulla correzione automatica (che in locale non esiste).

altri errori che generano 404: dimenticare la `/` finale, sbagliare una maiuscola, usare il `title` al posto dello slug del file.

---

## 6. link esterni

nei contenuti basta il markdown normale:

```markdown
[thingiverse](https://www.thingiverse.com/make:1026722)
[OROORA](https://www.orooralab.com/)
```

`jekyll-target-blank` (configurato in `_config.yml`) dovrebbe aggiungere in automatico `target="_blank" rel="noopener noreferrer"`.

> [!WARNING]
> **la build di github pages gira in modalità "safe" e ignora i plugin non whitelisted**, quindi `jekyll-target-blank` viene saltato. verificato sul sito online: i link esterni degli articoli **non** hanno `target="_blank"` e si aprono nella stessa scheda.
> in locale, con `bundle exec jekyll serve`, invece il plugin funziona e i link si aprono in una nuova scheda.

se ti serve **garantito** che un link esterno si apra in una nuova scheda, scrivilo in html:

```markdown
<a href="https://www.casadom.org/roma-non-esiste.html" target="_blank" rel="noopener noreferrer">ROMANONESISTE</a>
```

lo stesso vale per i link scritti in html dentro gli include (es. `navigation.html`, `footer.html`): lì `target` va messo a mano, e `rel` se serve (nel titolo del feed c'è `rel="me"`, utile per la verifica del profilo). il plugin, quando gira, aggiunge `noopener noreferrer` da solo.

email: `[scrivimi](mailto:esempio@dominio.it)` — anche in questo caso, se vuoi il comportamento nuovo-scheda, serve l'html.

---

## 7. foto e immagini

### 7.1 inserire una foto

1. metti il file in `assets/images/`.
2. richiamala nel markdown con `relative_url`:

```markdown
![descrizione della foto]({{ '/assets/images/nome-foto.jpg' | relative_url }})
```

questo è il formato usato in **tutti** gli articoli. esempio reale (`casaletto.md`):

```markdown
![casaletto]({{'/assets/images/casaletto_sito.png' | relative_url }})
```

- il testo tra `[]` è l'`alt`: descrizione per accessibilità e per quando l'immagine non carica. negli articoli è spesso il nome del progetto ripetuto; per le foto nuove scrivi qualcosa di più utile ("scala, vista frontale").
- le immagini sono `display: block`, larghe al massimo il 100%, con bordo e margine sopra/sotto (`assets/css/style.css`).
- **non c'è un carosello e non c'è il lightbox/zoom**: non esistono `_includes/carousel.html` né gallerie javascript. il modello reale è: tante immagini una sotto l'altra, alternate al testo.

### 7.2 più foto di seguito

basta metterle su righe consecutive: si impilano verticalmente. esempio reale (`gevenalle.md`):

```markdown
![gevenalle]({{'/assets/images/gevenalle_1.jpg' | relative_url }})
![gevenalle]({{'/assets/images/gevenalle_2.jpg' | relative_url }})
![gevenalle]({{'/assets/images/gevenalle_3.jpg' | relative_url }})
```

`casaletto.md` fa lo stesso con 8 immagini. è così che si costruisce una "galleria": non c'è altro meccanismo.

### 7.3 preparare i file

prima di caricare, riduci le foto (max 2000px lato lungo) e togli i metadati:

```bash
mogrify -resize "2000x2000>" -quality 85 -strip *.jpg *.jpeg *.png
```

poi verifica il peso: immagini da 2-3 MB rendono gli articoli lenti da caricare, soprattutto da telefono.

altre regole:

- nomi semplici, minuscoli, senza spazi: `scala_dettaglio.jpg` (le maiuscole e gli spazi funzionano ma sono una fonte di errori nei link).
- puoi riusare la stessa immagine in più articoli, non serve duplicarla.
- i video `.mp4` stanno in `assets/images/` insieme alle foto (è così che li richiamano gli articoli).

---

## 8. video

ci sono tre modi, a seconda di dove vive il video.

### 8.1 video su peertube / youtube / vimeo (consigliato: include)

usa l'include, passando l'URL **normale** del video: la conversione all'embed la fa lui.

```markdown
{% include video-player.html url="https://tubocatodico.bida.im/w/ofj9oxHkBCXhjQoLxweRg2" %}
{% include video-player.html url="https://www.youtube.com/watch?v=pvfeKZlSK2E" %}
{% include video-player.html url="https://vimeo.com/76979871" %}
```

`_includes/video-player.html` riconosce e converte automaticamente:

| URL che scrivi | embed generato |
|----------------|----------------|
| `.../w/ID` (peertube) | `.../videos/embed/ID` |
| `.../videos/watch/ID` (peertube) | `.../videos/embed/ID` |
| `.../videos/embed/ID` | lasciato com'è |
| `youtube.com/watch?v=ID` | `youtube.com/embed/ID` |
| `youtu.be/ID` | `youtube.com/embed/ID` |
| `youtube.com/live/ID` (dirette) | `youtube.com/embed/ID` |
| `youtube.com/shorts/ID` (shorts) | `youtube.com/embed/ID` |
| `vimeo.com/ID` | `player.vimeo.com/video/ID` |

inoltre, senza che tu debba fare nulla:

- avvolge tutto in `<div class="video-embed">`: contenitore **16:9 responsive** con bordo, quindi l'iframe si adatta alla colonna;
- aggiunge `loading="lazy"`, `allowfullscreen` e i permessi `allow="..."` per autoplay e schermo intero;
- per peertube aggiunge il tema grigio (`?color=808080`).

> [!TIP]
> il contenitore è forzato a 16:9. per un video **verticale** (reel, stories) il risultato è una striscia con bande nere: in quel caso meglio un `.mp4` locale (vedi [§8.3](#83-mp4-locale-autoplay-e-loop)).

### 8.2 iframe scritto a mano (quello che usano gli articoli)

gli articoli esistenti non usano l'include: scrivono direttamente l'iframe dentro un `<div class="peertube-embed">`. funziona identico, perché la classe ha lo stesso css di `video-embed`.

```markdown
<div class="peertube-embed">
  <iframe src="https://tubocatodico.bida.im/videos/embed/eN58szxTAayxz5uBgrTLgb"
          frameborder="0"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen></iframe>
</div>
```

esempi reali: `arti civiche.md`, `prototipox.md`, `video francia.md`, `tesi porto.md` (quest'ultimo con un iframe youtube). puoi aggiungere `loading="lazy"` come fa l'include, se vuoi che l'iframe si carichi solo quando serve.

in questo caso l'URL deve essere **già** quello di embed:

- **peertube**: da `https://istanza.tld/w/ID` → `https://istanza.tld/videos/embed/ID` (sostituisci `/w/` con `/videos/embed/`). al termine puoi aggiungere `?color=808080` per il tema grigio.
- **youtube**: da `https://www.youtube.com/watch?v=ID` → `https://www.youtube.com/embed/ID`.
- **vimeo**: da `https://vimeo.com/ID` → `https://player.vimeo.com/video/ID`.

se il video resta nero, quasi sempre è l'URL sbagliato (manca `/embed/`) o l'istanza che non permette l'incorporamento.

### 8.3 mp4 locale (autoplay e loop)

per un video caricato nel repo, metti il file in `assets/images/` e usa il tag `<video>` (è così che sono fatti i video di `enricloud`, `gioielli`, `scala`, `prototipox`):

```markdown
<video autoplay loop muted playsinline width="100%">
  <source src="{{ '/assets/images/nome_video.mp4' | relative_url }}" type="video/mp4">
  browser non supporta i video
</video>
```

cosa servono gli attributi:

| attributo | perché |
|-----------|--------|
| `autoplay` | parte da solo |
| `loop` | va in ciclo (per i vecchi gif) |
| `muted` | **obbligatorio**: i browser bloccano l'autoplay con audio |
| `playsinline` | su iphone non apre il player a schermo intero |
| `width="100%"` | occupa la colonna come le foto |

la riga dentro `<video>` è il messaggio di fallback per browser vecchi. nota: gli `<video>` **non** hanno il bordo che il css applica alle `<img>`.

nel sito gli `.mp4` hanno sostituito le gif animate (scelta fatta per il peso e la qualità): se hai una gif, meglio convertirla in mp4.

### 8.4 anteprima social del video (`og:video`)

`_layouts/default.html` genera i meta tag per le anteprime (mastodon, twitter/x, ecc.). se un articolo è **un video**, aggiungi al frontmatter:

```yaml
video_url: "https://tubocatodico.bida.im/w/ofj9oxHkBCXhjQoLxweRg2"
```

il layout converte l'URL all'embed (peertube `/w/` → `/videos/embed/`, vimeo → player) e produce `og:video` + `twitter:card: player`. in alternativa puoi usare `peertube_url:` o `vimeo_url:`; l'ordine di priorità è `video_url` → `vimeo_url` → `peertube_url`.

per un articolo fatto di **foto**, indica l'immagine di copertina:

```yaml
image: "/assets/images/casaletto_sito.png"
```

(in questo caso viene usata con `absolute_url`, quindi diventa `https://ilveropera.github.io/enrisite/assets/...`; scrivi il percorso a partire da `/assets/`).

nessun articolo attuale usa ancora questi campi: sono già pronti nel layout e vale la pena aggiungerli.

> [!NOTE]
> **codice video ripulito**: in `style.css` c'era un blocco `.video-facade-*` (finta anteprima con bottone play) che nessuno script usava: è stato rimosso. è stato tolto anche il `replace` `grey`→`gray` sugli url peertube, che era superfluo e poteva alterare un id video. restano solo le due strade che funzionano: l'include `video-player.html` e l'iframe scritto a mano con classe `video-embed` o `peertube-embed`.

---

## 9. pdf sfogliabile

metti il pdf in `assets/docs/` e inserisci il viewer:

```markdown
{% include pdf-viewer.html url="/assets/docs/nome-documento.pdf" %}
```

esempi reali: `motolab.md`, `tesi porto.md` (`portobook.pdf`), `un cortile che diventa CIRCO.md`.

cosa ottieni (`_includes/pdf-viewer.html` + `assets/js/main.js`):

- il pdf viene renderizzato **pagina per pagina** su canvas con **pdf.js** (caricato da CDN): non serve scaricarlo per leggerlo;
- pulsanti `<` `>` per pagina precedente/successiva, contatore "pagina X di Y";
- pulsante **fullscreen**; in fullscreen funzionano anche le frecce ← → e PageUp/PageDown;
- link **scarica pdf** sempre presente;
- al ridimensionamento della finestra la pagina viene ridisegnata;
- se pdf.js non è raggiungibile o il file manca, compare un riquadro rosso con il link per scaricare.

note:

- il font dei **controlli** (pulsanti, contatore, link "scarica pdf") è `--site-font`, lo stesso del resto del sito: la regola è `font-family: var(--site-font, monospace)` su `.pdf-viewer` in `assets/css/style.css` e i figli la ereditano;
- il testo **dentro** le pagine del pdf, invece, è il font originale del documento: viene disegnato su un canvas da pdf.js e non è modificabile via css;
- il path va scritto dalla radice (`/assets/docs/...`): `relative_url` lo applica l'include, **non** scriverlo tu;
- i nomi con spazi o accenti funzionano (`CEF_619_CHAPITRE 7.pdf`) ma sono scomodi: meglio evitarli;
- il pdf viene renderizzato nel browser: file molto grandi (il libro CIRCO è ~39 MB) sono lenti da aprire. per un semplice download usa un link normale:

```markdown
[scarica il libro]({{ '/assets/docs/2021_CIRCO_un_immaginario_di_città_ospitale.pdf' | relative_url }})
```

- il viewer si può usare più volte nello stesso articolo.

---

## 10. pagine fisse

oltre agli articoli puoi avere pagine indipendenti, come `info.md` e `cv.md`.

### 10.1 pagina con voce nel menu

1. crea `contatti.md` nella radice.
2. frontmatter con `layout: default`, `title`, `permalink` (con la `/` finale):

```markdown
---
layout: default
title: "contatti"
permalink: /contatti/
---

# contatti

scrivimi a esempio _chiocciola_ dominio _punto_ it
```

questo è lo stile delle pagine reali: markdown semplice, si vede il titolo del layout come `<title>` e l'h1 lo scrivi tu. il contenuto **non** riceve gli stili dell'articolo (`.article-body`), quindi niente bordo alle immagini e niente spaziatura da articolo.

3. se vuoi lo stesso impaginato degli articoli (titolo grande + data + corpo formattato), avvolgi il contenuto a mano:

```markdown
---
layout: default
title: "contatti"
permalink: /contatti/
---

<div class="article-container">
  <header class="article-header">
    <h1 class="article-title">contatti</h1>
  </header>
  <section class="article-body">
    <p>scrivimi a esempio@dominio.it</p>
  </section>
</div>
```

4. aggiungi la voce nel menu: apri `_includes/navigation.html` e duplica il blocco della voce `info` (snippet in [§4](#voci-fisse-e-link-speciali-nel-menu)) cambiando href, testo e confronto `page.url`.

### 10.2 pagina "nascosta", senza voce nel menu

esempio reale: **`cv.md`** (permalink `/cv/`), che non è linkata nel menu ma è online.

1. crea il file con un `permalink` dedicato:

```markdown
---
layout: default
title: "cv"
permalink: /cv/
---

# cv

[scarica il cv]({{ '/assets/docs/cv_perini.pdf' | relative_url }})
```

> [!NOTE]
> nel `cv.md` attuale i link sono scritti in forma assoluta (`/assets/docs/cv_perini.pdf`) e funzionano online solo grazie alla riscrittura automatica di github pages descritta in [§5.5](#55-errore-classico): meglio allinearli a `relative_url`.

2. **non** toccare `navigation.html`: la pagina resta fuori dal menu ma raggiungibile all'indirizzo `/cv/`.
3. per raggiungerla da un articolo o da un'altra pagina, linkala normalmente:

```markdown
[curriculum]({{ '/cv/' | relative_url }})
```

---

## 11. homepage: feed mastodon e rss

### 11.1 feed mastodon

la homepage (`index.html`) è composta dal titolo-link e dal contenitore del feed:

```html
<h2 class="feed-title">
  <a href="{{ site.mastodon_url }}" target="_blank" rel="me">feed mastodon</a>
</h2>

<div class="mastodon-feed-container" id="mastodon-feed">
  <p class="feed-loading">caricamento...</p>
</div>

{% include footer.html %}
```

il titolo **"feed mastodon"**:

- è un link al profilo definito in `_config.yml` (`mastodon_url`), non un url scritto a mano;
- è **centrato**, in **grassetto**, con `font-size: 80%` e margini/padding a zero (`.feed-title` in `assets/css/style.css`);
- è un link normale: **usa la sottolineatura standard del sito** (colore acido, 3 px, 4 px al passaggio del mouse) perché non ha nessun override di `text-decoration`;
- ha il **primo pixel attaccato** alla linea orizzontale sotto "enri": in home `.page-home .main-content` azzera il padding superiore e `.feed-title` usa `text-box-trim: trim-both` + `text-box-edge: cap alphabetic` per eliminare il leading del font. nei browser che non supportano `text-box-trim` resta un distacco di 1-3 px (nessun errore);
- **deve stare fuori** da `#mastodon-feed`: `loadMastodonFeed()` svuota quel contenitore con `innerHTML = ''` all'avvio, quindi un titolo messo dentro verrebbe cancellato (era esattamente il bug dei tentativi precedenti).

il contenuto del feed è caricato **dal browser dell'utente** via javascript (`assets/js/main.js` → `loadMastodonFeed()`), quindi **non** serve ricompilare il sito quando pubblichi su mastodon.

- API: `https://puntarella.party/api/v1/accounts/113990812722585031/statuses?limit=20&exclude_replies=true&exclude_reblogs=true`
  (ultimi 20 post pubblici, senza risposte e senza boost). **attenzione**: l'api usa l'**id numerico** dell'account, non l'url del profilo, quindi `mastodon_url` da sola non cambia il feed: per cambiare account si aggiorna anche questa riga in `main.js`.
- data del post → link al post originale (nuova scheda, `rel="noopener noreferrer"`).
- il testo arriva già in html da mastodon e viene inserito così com'è.
- allegati: immagini mostrate inline (lazy), `gifv` e video resi con un `<video>` nativo (`autoplay`+`loop`+`muted` per le gif, controlli per i video).
- link a peertube (`/w/` e `/videos/watch/`), vimeo e youtube (inclusi live e shorts) vengono riconosciuti e trasformati in iframe incorporati (`loading="lazy"`), con l'aggiunta del tema grigio per peertube.
- **ordine nel post**: se c'è un video incorporato da link, l'anteprima compare **sopra** il testo (quindi sopra il link al video); gli allegati Mastodon (immagini, gif, video diretti) restano **sotto** il testo. l'ordine è deciso in `loadMastodonFeed()`.
- senza rete, o se l'istanza blocca le richieste, compare "impossibile caricare il feed.".
- in fondo alla home, `_includes/footer.html` mette il link "altri pensieri >" sempre a `{{ site.mastodon_url }}`.

### 11.2 feed rss

- il sito pubblica un feed **atom** su `/feed.xml` (`feed.xml` in radice) con gli ultimi **20** articoli.
- il contenuto è l'**html completo** dell'articolo (`<content type="html">`): paragrafi, a capo, grassetto/corsivo, link, immagini e video arrivano formattati nel lettore di feed. prima veniva usato `strip_html`, che riduceva tutto a testo piatto.
- i percorsi interni vengono resi **assoluti** (`site.url` + `baseurl`) prima di scrivere il contenuto nel feed, così immagini e link funzionano anche fuori dal sito. per questo in `feed.xml` c'è un `replace` su `src="` e `href="` prima di `xml_escape`.
- l'html viene **codificato** con `xml_escape` (obbligatorio per `type="html"` in atom), non rimosso: è il motivo per cui nel file generato si vedono `&lt;p&gt;` e non `<p>`.
- la pagina `info` linka il feed del sito:

```markdown
[feed rss]({{ '/feed.xml' | relative_url }})
```

- il profilo mastodon ha anche un feed rss nativo: `https://puntarella.party/@enri.rss`. **non è linkato da nessuna parte nel sito** (la vecchia versione di questa guida lo dava per presente nella pagina info): se lo vuoi, aggiungi il link in `info.md`.

---

## 12. dettagli tecnici (le "altre cose" nel codice)

queste cose sono già attive e non richiedono interventi, ma è utile sapere che esistono prima di "aggiustare" qualcosa.

**font e colore casuali a ogni sessione** (`_layouts/default.html`)

- a ogni caricamento il sito sceglie un font tra `Fira Code`, `Inconsolata`, `JetBrains Mono`, `Share Tech Mono`, `VT323`, `Space Grotesk` e un colore "acido" tra `#ccff00`, `#ff007f`, `#00f6ff`, `#ff5f00`, `#ffff00`;
- vengono salvati in `sessionStorage` (`site-session-font`, `site-session-acid-color`) e applicati come variabili css `--site-font` e `--acid-color`;
- **al refresh** i valori vengono azzerati e ne vengono scelti di nuovi: il sito cambia aspetto a ogni ricarica. è voluto.
- le liste dei font e dei colori sono all'inizio dello `<script>` in `default.html`.

**stato del menu** (`assets/js/main.js`)

- le cartelle aperte sono salvate in `localStorage` con la chiave `enri-open-categories`;
- al refresh `default.html` cancella quella chiave, quindi il menu riparte chiuso (tranne la categoria dell'articolo che stai leggendo). comodo per "resettare" il menu.

**menu mobile**

- header con logo `enri` a sinistra e hamburger a destra; la sidebar si apre a tutto schermo con overlay scuro; si chiude con la `x`, cliccando l'overlay o cliccando un link.

**home page: titolo del feed**

- `_layouts/default.html` mette `class="page-home"` sul `<body>` solo quando `page.url == '/'`;
- `.page-home .main-content` azzera il padding superiore: è così che il titolo parte dal bordo inferiore dell'header (la linea sotto "enri");
- `.feed-title` sta **fuori** da `#mastodon-feed` e usa `text-box-trim`/`text-box-edge` per togliere il leading del font; `text-transform: lowercase` e `font-size: 80%` sono già nella regola;
- il link del titolo e quello "altri pensieri" in `_includes/footer.html` leggono `site.mastodon_url` (vedi [§2](#2-configurazione-configyml)).

**risorse esterne** (servono rete, altrimenti il sito si degrada)

- **pdf.js 3.11.174** da cdnjs (worker compreso), usato dal viewer dei pdf;
- **google fonts** con 6 famiglie;
- **api mastodon** per la homepage.

**ordinamento e struttura**

- gli articoli sono documenti della collezione `articles`; l'`url` pubblico è `/articles/<slug-del-file>/`;
- il menu usa `site.articles | where: "category", cat | sort: "date" | reverse`; il confronto della categoria con `category_order` è **case-insensitive**, ma il raggruppamento degli articoli è esatto: `Macro` e `macro` creano due sezioni (una delle due finirà in fondo). scegli una grafia e usala sempre.

**build e file ignorati** (`.gitignore`)

- `_site/`, `.jekyll-cache/`, `.sass-cache/`, `.bundle/`, `vendor/`, `bundle-install.log` non vanno versionati;
- `README.md` **non** è ignorato: viene copiato nel sito (vedi nota iniziale).

**plugin**

- versioni: jekyll 4.3.4, jekyll-target-blank 2.0.2 (vedi `Gemfile.lock`);
- il blocco `target_blank: force_rel: ...` che c'era in `_config.yml` **non faceva nulla**: il plugin legge la chiave `target-blank` e non conosce `force_rel`. è stato rimosso; il plugin usa i suoi valori di default (`noopener` + `noreferrer`);
- la build di github pages esegue solo i plugin whitelisted: `jekyll-relative-links` sì (da cui l'eccezione delle pagine descritta in [§5.5](#55-errore-classico)), `jekyll-target-blank` no (vedi [§6](#6-link-esterni)).

---

## 13. lavorare in locale

prima volta (o dopo aver cambiato `Gemfile`):

```bash
bundle install
```

anteprima con ricarica automatica:

```bash
bundle exec jekyll serve --livereload
```

poi apri:

```
http://localhost:4000/enrisite/
```

attenzione: **l'indirizzo contiene `/enrisite/`**, perché è il `baseurl`. se apri `http://localhost:4000/` non vedi il sito.

se vuoi l'anteprima "in radice" (utile solo per prove):

```bash
bundle exec jekyll serve --baseurl ""
```

build statica in `_site/` (per ispezionare l'output o servirlo altrove; `_site/` è in `.gitignore`):

```bash
bundle exec jekyll build
```

per vedere solo gli errori di build aggiungi `--trace`; se una pagina non si aggiorna, cancella `.jekyll-cache/` e riavvia.

---

## 14. cheat sheet

| cosa vuoi fare | come |
|----------------|------|
| aggiungere un articolo | crea un `.md` in `_articles/` con `title`, `category`, `date` |
| sapere l'URL di un articolo | `/articles/` + nome del file (spazi → `-`), es. `tesi porto.md` → `/articles/tesi-porto/` |
| cambiare la data mostrata | `date_display: "testo libero"` (`""` per nasconderla) |
| creare una nuova sezione | scrivi una nuova `category:` in un articolo |
| cambiare l'ordine degli articoli | modifica `date:` |
| spostare un articolo | cambia `category:` |
| ordinare le sezioni | `category_order` in `_config.yml` |
| cambiare il link a mastodon | modifica `mastodon_url` in `_config.yml` (lo usano il titolo del feed e "altri pensieri") |
| cambiare testo o stile del titolo feed | `index.html` + regola `.feed-title` in `assets/css/style.css` |
| cambiare account/numero del feed | url api in `assets/js/main.js` (`loadMastodonFeed`) |
| link a un altro articolo | `[testo]` + `/articles/slug/` passato a `relative_url` (vedi §5.1, snippet sotto) |
| link a una pagina | `[testo]` + `/info/` con `relative_url` (§5.2) |
| link a un pdf/file | `[testo]` + `/assets/docs/file.pdf` con `relative_url` (§5.3) |
| link esterno | `[testo](https://esempio.com)` |
| link esterno che si apre in nuova scheda | html con `target="_blank" rel="noopener noreferrer"` |
| inserire una foto | `![alt]` + `/assets/images/file.jpg` con `relative_url` (§7.1) |
| galleria di foto | più `![...]` su righe consecutive (si impilano) |
| video peertube/youtube/vimeo | `{% include video-player.html url="URL_NORMALE" %}` |
| video incorporato a mano | `<div class="peertube-embed"><iframe src="URL_EMBED" ...></iframe></div>` |
| video mp4 locale | `<video autoplay loop muted playsinline width="100%">` + `relative_url` |
| anteprima social di un video | `video_url:` (o `peertube_url:` / `vimeo_url:`) nel frontmatter |
| anteprima social di una foto | `image: "/assets/images/copertina.jpg"` nel frontmatter |
| pdf sfogliabile | `{% include pdf-viewer.html url="/assets/docs/file.pdf" %}` |
| pagina fissa con voce nel menu | `pagina.md` con `permalink` + blocco in `_includes/navigation.html` |
| pagina nascosta | `pagina.md` con `permalink`, senza aggiungerla al menu (es. `cv.md`) |
| ridurre le foto | `mogrify -resize "2000x2000>" -quality 85 -strip *.jpg *.jpeg *.png` |

### snippet pronti da copiare

```markdown
<!-- link a un altro articolo (lo slug è il nome del file) -->
[porto fluviale]({{ '/articles/tesi-porto/' | relative_url }})

<!-- link a una pagina fissa -->
[info]({{ '/info/' | relative_url }})

<!-- link a un file (pdf) -->
[scarica il pdf]({{ '/assets/docs/motolab.pdf' | relative_url }})

<!-- foto -->
![descrizione]({{ '/assets/images/foto.jpg' | relative_url }})

<!-- video peertube / youtube / vimeo (URL normale, non serve /embed/) -->
{% include video-player.html url="https://www.youtube.com/watch?v=ID" %}

<!-- pdf sfogliabile (percorso dalla radice, senza filtro) -->
{% include pdf-viewer.html url="/assets/docs/documento.pdf" %}

<!-- video mp4 caricato nel repo -->
<video autoplay loop muted playsinline width="100%">
  <source src="{{ '/assets/images/video.mp4' | relative_url }}" type="video/mp4">
  browser non supporta i video
</video>
```

---

## 15. checklist nuovo articolo

- [ ] file in `_articles/` con nome minuscolo e trattini (niente data obbligatoria)
- [ ] frontmatter con `title`, `category`, `date`, `date_display`
- [ ] se il file è nuovo e vuoi linkarlo, annotati il suo slug: `/articles/<slug>/`
- [ ] immagini in `assets/images/`, ridimensionate, richiamate con `relative_url`
- [ ] video/pdf richiamati con include o con `relative_url`
- [ ] anteprima locale: `bundle exec jekyll serve --livereload` → `http://localhost:4000/enrisite/`
- [ ] controllo del menu: l'articolo appare nella sezione giusta, in cima se la data è la più recente
- [ ] controllare i link interni: `/` finale, maiuscole giuste
- [ ] `bundle exec jekyll build` senza errori
- [ ] push: la pubblicazione su github pages aggiorna `https://ilveropera.github.io/enrisite/`

---

## 16. problemi comuni

| sintomo | causa probabile | rimedio |
|---------|-----------------|---------|
| immagine rotta online, ma in locale si vede | percorso assoluto senza `relative_url` | applica `relative_url` a `/assets/images/...` |
| immagine rotta ovunque | nome file sbagliato, maiuscole diverse, file non caricato | controlla il nome esatto, tutto minuscolo |
| link interno → 404 | slug sbagliato o file rinominato | verifica `/articles/<nome-file>/`; aggiorna i link |
| l'articolo non appare nel menu | manca `category` (o è scritta diversamente) | aggiungi/correggi `category` |
| la categoria è in fondo al menu | non è in `category_order` | aggiungila alla lista in `_config.yml` |
| la categoria appare due volte | grafia diversa (`Macro` vs `macro`) | uniforma la grafia in tutti gli articoli |
| ordine degli articoli sbagliato | `date` sbagliata | correggi `date:` |
| la data in testa è in inglese | manca `date_display` | aggiungi `date_display: "..."` |
| il titolo "feed mastodon" sparisce | è dentro `#mastodon-feed`, che il js svuota | mettilo fuori dal contenitore (vedi `index.html`) |
| il titolo non è attaccato alla linea | manca `page-home` sul body o il browser non supporta `text-box-trim` | controlla `.page-home .main-content` e `.feed-title`; fallback 1-3 px |
| il video youtube/peertube resta nero | URL non-embed o istanza che blocca l'incorporamento | usa `video-player.html` con l'URL normale, o converti in `/embed/` |
| mp4 che non parte da solo | manca `muted` (o `playsinline` su iphone) | aggiungi gli attributi |
| pdf non si vede | pdf.js bloccato (rete/cdn) o file mancante | controlla la console; il link "scarica pdf" resta |
| il pdf è lentissimo | file troppo grande | comprimi il pdf o usa un semplice link di download |
| link esterno non si apre in una nuova scheda | github pages ignora `jekyll-target-blank` | scrivi il link in html con `target`/`rel` |
| il menu è "tutto chiuso" | è lo stato normale dopo un refresh | clicca le sezioni |
| font/colore cambiano a ogni refresh | scelta casuale di sessione | è voluto (`_layouts/default.html`) |

---

## 17. cosa è cambiato in questa guida

correzioni rispetto alla versione precedente del README (allineate al codice attuale):

1. **nome file**: non serve la data (`_articles/` è una collezione, non `_posts/`). l'URL deriva dal **nome del file**, non dal `title`: questa era l'informazione mancante più importante.
2. **percorsi delle immagini**: gli esempi con `/assets/images/...` non funzionano negli articoli online (404, manca il `baseurl /enrisite`). ora tutti gli esempi usano `relative_url`. documentata anche l'eccezione delle pagine `.md` della radice, che github pages riscrive da solo (per questo `cv.md` funziona nonostante i suoi link assoluti).
3. **link interni**: aggiunta la sezione che mancava, con la sintassi `{{ '/articles/slug/' | relative_url }}`, il caso delle ancore e gli errori tipici (maiuscole, `/` finale, slug).
4. **carosello**: `_includes/carousel.html` **non esiste** (non è mai esistito nella storia del repo). il pattern reale è: immagini consecutive impilate. rimossi gli esempi del carosello.
5. **video**: l'include `video-player.html` esiste ed è la via più comoda (converte peertube/youtube/vimeo in automatico), ma gli articoli usano iframe manuali con la classe `peertube-embed`: documentati entrambi, più il caso mp4 e i meta social `video_url`.
6. **plugin link esterni**: `jekyll-target-blank` funziona in locale ma **non** nella build di github pages (safe mode): i link esterni online si aprono nella stessa scheda. documentato come comportarsi.
7. **feed**: la pagina `info` linka il feed **atom del sito** (`/feed.xml`), non il feed rss di mastodon. corretto; il `.rss` di mastodon esiste ma non è linkato.
8. **frontmatter**: documentati i campi che il codice legge ma che nessuno usava: `description`, `image`, `video_url`/`vimeo_url`/`peertube_url`. documentato anche `date_display: ""` per nascondere la data.
9. **sezioni**: aggiornati i valori reali di `category_order` (macro, medio, micro, immagini, scritto) e documentate le due voci fisse nel menu (tazzala dentro "immagini", info in fondo).
10. **pagine fisse**: indicato `cv.md` come esempio reale di pagina nascosta (permalink `/cv/`, nessun link nel menu) e chiarito che le pagine reali usano markdown semplice, con la variante `article-container` per avere lo stile articolo.
11. aggiunte: sezione "dettagli tecnici" (font/colore casuali, stato menu, cdns), comandi di build con il `baseurl`, cheat sheet aggiornata, checklist, tabella problemi comuni.
12. aggiunta la nota che **questo README viene pubblicato online**.
13. **verifiche fatte sul sito online** (sono la base delle correzioni): percorsi con e senza `baseurl` (404 vs 200), case-sensitivity degli slug (`...CIRCO/` 200, `...circo/` 404), assenza di `target="_blank"` nei link esterni degli articoli, riscrittura automatica dei link assoluti nelle pagine della radice.

---

## 18. modifiche recenti al codice

interventi fatti sul codice del sito, non solo sulla guida:

1. **`mastodon_url` in `_config.yml`**: unico punto in cui è definito il profilo mastodon. il titolo del feed in home e il link "altri pensieri" in `_includes/footer.html` usano `site.mastodon_url`, quindi si cambia il link in un posto solo. l'api del feed in `main.js` resta separata perché usa l'**id numerico** dell'account, non l'url del profilo.
2. **titolo "feed mastodon" in home**: aggiunto in `index.html` **fuori** da `#mastodon-feed` (che il js svuota all'avvio, cancellando qualsiasi titolo messo dentro: era il bug dei tentativi precedenti). è un link al profilo, centrato, in grassetto, `font-size: 80%`, con la **sottolineatura standard del sito** (nessun override: vale la regola globale `a`); il primo pixel tocca la linea dell'header grazie a `.page-home .main-content { padding-top: 0 }` e a `text-box-trim` su `.feed-title`.
3. **feed rss**: `feed.xml` ora pubblica l'**html completo** dell'articolo (`<content type="html">`) con grassetto, link, immagini, a capo e video, e con i percorsi interni resi assoluti (`site.url` + `baseurl`) prima di `xml_escape`. prima `strip_html` riduceva tutto a testo piatto.
4. **lettore pdf**: `.pdf-viewer` ora dichiara `font-family: var(--site-font, monospace)`, quindi pulsanti, contatore e link usano lo stesso font del sito. il testo dentro le pagine del pdf resta il font del documento (è un canvas).
5. **pulizia video**: rimossi il css morto `.video-facade-*` (`video-facade-container`, `video-play-btn`, `play-icon`, `video-provider-badge`) mai usato dal js, il replace `grey`→`gray` sugli url peertube e la classe duplicata `video-embed peertube-embed` nel feed; aggiunto il supporto **youtube shorts** sia nell'include sia in `main.js`.
6. **config e markup**: rimosso il blocco `target_blank: force_rel: ...`, che non veniva letto (il plugin usa la chiave `target-blank` e non conosce `force_rel`): era una modifica inattiva. tolti anche i `rel="noopener noreferrer"` scritti a mano su `footer.html` e sul link tazzala in `navigation.html`: in locale il plugin li aggiunge da solo, quindi si duplicavano. il titolo del feed mantiene `rel="me"` (verifica del profilo), a cui il plugin aggiunge `noopener noreferrer` una volta sola.
7. **ordine nel feed mastodon**: nei post con un video incorporato da link (youtube/peertube/vimeo) l'anteprima ora sta **sopra** il testo e quindi sopra il link al video; gli allegati Mastodon (immagini/gif/video) restano sotto il testo. il margine `.mastodon-media .video-embed` è stato reso simmetrico (0.75rem sopra e sotto).
