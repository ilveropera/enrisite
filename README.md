# guida: come aggiungere contenuti al sito

## struttura cartelle

```
SITO_jakyll/
├── _articles/          <-- i tuoi articoli vanno qui
│   ├── 2026-07-01-benvenuto.md
│   ├── 2026-07-02-video-peertube.md
│   └── ...
├── assets/
│   ├── images/         <-- le tue foto vanno qui
│   ├── docs/           <-- i tuoi pdf vanno qui
│   ├── css/
│   └── js/
├── _config.yml
├── _layouts/
├── _includes/
└── index.html
```

---

## come creare un articolo

crea un file `.md` nella cartella `_articles/`. il nome del file deve seguire questo formato:

```
ANNO-MESE-GIORNO-titolo-breve.md
```

esempio: `2026-08-15-progetto-casa.md`

> [!IMPORTANT]
> la data nel nome del file determina l'**ordine** nel menu: i più recenti appaiono prima.

**non per forza!**
i miei aticoli sono nella cartella articles e quindi non hanno bisogno della data nel nome, a differenza della cartella posts

---

## frontmatter (l'intestazione del file)

ogni file `.md` inizia con un blocco `---` che contiene i metadati:

```yaml
---
title: "titolo del mio articolo"
category: "nome-sezione"
date: 2026-08-15 10:00:00 +0200
date_display: "marzo 2026"
---
```

| campo | cosa fa | obbligatorio |
|-------|---------|:---:|
| `title` | il titolo mostrato nel menu e nella pagina | sì |
| `category` | la **sezione** del menu dove appare l'articolo | sì |
| `date` | data e ora, usata per l'ordinamento | sì |
| `date_display` | testo personalizzato per la data (es. "11/01/2003", "marzo 2026", "2007-2009") | no |

### come funzionano le sezioni (categorie)

la `category` nel frontmatter **crea automaticamente** le sezioni nel menu laterale. non devi configurare nulla altrove.

- se scrivi `category: "fotografia"` → appare la sezione "fotografia"
- se scrivi `category: "video"` → appare la sezione "video"  
- se scrivi `category: "progetti"` → appare la sezione "progetti"

puoi inventare qualsiasi nome. per **spostare** un articolo in un'altra sezione, cambia semplicemente il valore di `category`.

per **cambiare l'ordine** degli articoli dentro una sezione, cambia la `date`: i più recenti appaiono prima.

---

## tipi di contenuto

### 1. solo testo

```markdown
---
title: "il mio testo"
category: "scritti"
date: 2026-08-15 10:00:00 +0200
---
questo è un paragrafo normale.

questo è un altro paragrafo. puoi usare **grassetto**, *corsivo*, 
e [link](https://esempio.com).

> questo è un blocco citazione

## questo è un sottotitolo

- lista
- di
- elementi
```

---

### 2. articolo con foto

metti le immagini in `assets/images/` e poi referenziale nel markdown:

```markdown
---
title: "le mie foto di viaggio"
category: "fotografia"
date: 2026-08-20 14:00:00 +0200
---
ecco alcune foto del viaggio.

![descrizione foto](/assets/images/nome-foto.jpg)

testo dopo la foto.

![altra foto](/assets/images/altra-foto.jpg)

carosello:

{% include carousel.html id="carosello" images="/assets/images/foto1.jpg|/assets/images/foto2.jpg|/assets/images/foto3.jpg" caption="Lisbona, agosto 2026" %}

```

> [!TIP]
> puoi mettere quante foto vuoi in un singolo articolo, alternate al testo.

---

### 3. articolo con video peertube o youtube

per incorporare un video peertube o youtube, usa questo codice html:

```markdown
---
title: "il mio video"
category: "video"
date: 2026-09-01 12:00:00 +0200
---
ecco il video del progetto.

<div class="peertube-embed">
  <iframe src="URL-EMBED-DEL-VIDEO" 
          frameborder="0" 
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
          allowfullscreen></iframe>
</div>

testo dopo il video.
```

**come ricavare l'url embed:**

- **peertube**:
  1. l'url standard del video sarà tipo `https://tubocatodico.bida.im/w/ofj9oxHkBCXhjQoLxweRg2`
  2. sostituisci `/w/` con `/videos/embed/` → `https://tubocatodico.bida.im/videos/embed/ofj9oxHkBCXhjQoLxweRg2`
  
- **youtube**:
  1. l'url standard del video sarà tipo `https://www.youtube.com/watch?v=VIDEO_ID` (es. `https://www.youtube.com/watch?v=dQw4w9WgXcQ`)
  2. sostituisci l'intero indirizzo per puntare all'embed → `https://www.youtube.com/embed/VIDEO_ID` (es. `https://www.youtube.com/embed/dQw4w9WgXcQ`)

---

### 4. articolo con pdf sfogliabile

metti il pdf in `assets/docs/` e usa questo blocco html:

```markdown
---
title: "documento progetto"
category: "documenti"
date: 2026-09-05 16:00:00 +0200
---
descrizione del documento.

{% include pdf-viewer.html url="/assets/docs/nome-documento.pdf" %}
```

> [!IMPORTANT]
> per cambiare il comportamento vedi file `_includes/pdf-viewer.html`


---


## come aggiungere nuove pagine

oltre agli articoli in `_articles/`, puoi creare pagine statiche indipendenti (come la pagina `info.md`).

### 1. pagina standard visibile nel menu (tipo "info")

1. crea un file `.md` nella radice del sito (es. `contatti.md`).
2. imposta il frontmatter con `layout: default`, `title` e `permalink`:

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

3. **aggiungere il link nel menu di navigazione**:
   apri il file `_includes/navigation.html` (o `_includes/sidebar.html`) e aggiungi il blocco del link in fondo al menu:

```html
<div class="tree-category info-category">
  <a href="{{ '/contatti/' | relative_url }}" class="info-btn {% if page.url == '/contatti/' %}active-link{% endif %}" style="text-decoration: none;">
    <span class="tree-icon" style="visibility: hidden;">&gt;</span>
    <span>contatti</span>
  </a>
</div>
```

---

### 2. pagina web semplice SENZA link nel menu (pagina "nascosta")

se vuoi pubblicare una pagina raggiungibile solo tramite indirizzo diretto (URL), senza che appaia nel menu laterale:

1. crea un file `.md` nella radice del progetto (es. `progetto-segreto.md`).
2. assegna un `permalink` dedicato:

```markdown
---
layout: default
title: "progetto riservato"
permalink: /progetto-segreto/
---
<div class="article-container">
  <header class="article-header">
    <h1 class="article-title">progetto riservato</h1>
  </header>
  <section class="article-body">
    <p>questa è una pagina nascosta non presente nel menu di navigazione.</p>
    <p>è accessibile unicamente conoscendo il link diretto: <code>/progetto-segreto/</code>.</p>
  </section>
</div>
```

3. **NON** modificare `_includes/navigation.html`: in questo modo la pagina rimarrà nascosta dalla navigazione ma sarà perfettamente visibile ed online all'indirizzo `/progetto-segreto/`.

---

## cheat sheet rapido

| cosa vuoi fare | come |
|----------------|------|
| aggiungere un articolo | crea un `.md` in `_articles/` |
| personalizzare la data visualizzata | usa `date_display: "testo"` nel frontmatter dell'articolo |
| creare una nuova sezione articoli | scrivi un nuovo `category:` nel frontmatter |
| cambiare l'ordine articoli | modifica la `date:` nel frontmatter |
| spostare un articolo | cambia `category:` |
| aggiungere una pagina fissa con menu | crea `nome.md` nella radice + aggiungi link in `_includes/navigation.html` |
| creare una pagina nascosta (senza menu) | crea `nome.md` nella radice con `permalink: /nome/` SENZA aggiungerla al menu |
| aggiungere un'immagine | mettila in `assets/images/`, usala con `![](/assets/images/file.jpg)` |
| aggiungere un pdf | mettilo in `assets/docs/`, copia il blocco html del viewer |
| aggiungere un video | usa `{% include video-player.html url="URL_VIDEO" %}` oppure la classe `video-embed` |

## come vedere le modifiche

```bash
bundle exec jekyll serve --livereload
```

poi apri **http://localhost:4000** — il sito si aggiorna automaticamente.

---

## integrazione feed mastodon e rss

il feed mastodon sulla homepage è caricato in modo **completamente dinamico via client-side javascript** dal browser dell'utente (senza bisogno di ri-compilare il sito statico jekyll).

1. **funzionamento**: all'avvio della pagina, uno script in `assets/js/main.js` invia una richiesta all'api pubblica dell'istanza mastodon `https://puntarella.party` per estrarre gli ultimi 20 stati pubblici di `@enri`.
2. **rendering**: il browser formatta il testo ed esegue il parsing degli allegati:
   - le immagini statiche vengono visualizzate inline.
   - i video e le gif animate (GIFV) vengono incorporati in un player `<video>` nativo (con autoplay e loop per le gif).
   - i link a peertube (sia nel formato `/w/` che `/videos/watch/`), vimeo e youtube vengono rilevati e convertiti automaticamente in un player `iframe` responsive incorporato direttamente nella card del post con `loading="lazy"`.
3. **feed rss**: nella sezione **info** del menu laterale è fornito il link diretto al feed rss nativo di mastodon: `https://puntarella.party/@enri.rss`. questo feed xml standard può essere usato da lettori di feed, aggregatori esterni o per automatizzare notifiche.

---

## ordinamento fisso delle categorie nel menu

per impostazione predefinita, le categorie estratte dal frontmatter degli articoli vengono ordinate alfabeticamente. se vuoi definire un **ordine fisso e personalizzato** per le sezioni del menu:

1. apri il file di configurazione del progetto `_config.yml`.
2. aggiungi o modifica la lista `category_order` inserendo i nomi esatti delle tue categorie nell'ordine desiderato:

```yaml
category_order:
  - "Generale"
  - "documenti"
  - "video"
  - "fotografia"
```

*se un articolo ha una categoria non inclusa in questa lista, essa verrà automaticamente aggiunta in fondo al menu.*

---
## le immagini
riduci le immagini e togli metadati

`mogrify -resize "2000x2000>" -quality 85 -strip *.jpg *.jpeg *.png`

---
## mp4

`<video autoplay loop muted playsinline width="100%">
  <source src="/assets/images/NOME_ESATTO_DEL_FILE.mp4" type="video/mp4">
</video>`

