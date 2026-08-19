# knowledge.ade-home.de

KI-optimierte Wissensdatenbank für ADE Home auf GitHub Pages (Jekyll, eigene Layouts).

## Ziel
Produktdaten, Erfahrungsberichte, Markeninformationen und Blogbeiträge strukturiert und
maschinenlesbar bereitstellen, damit sie von KI-Suchsystemen (ChatGPT, Perplexity, Claude,
Google AI Overviews) gefunden und zitiert werden.

## Struktur
```
_config.yml            Jekyll-Konfiguration + Marke/SEO
CNAME                  Custom Domain: knowledge.ade-home.de
robots.txt             KI-Bots explizit erlaubt
llms.txt               Wegweiser für KI-Crawler
_layouts/              default, produkt, artikel, testimonial, marke (mit JSON-LD)
_data/produkte.yml     Zentrale Produktdaten
produkte/              Produktseiten (Schema.org Product)
erfahrungsberichte/    Reviews (Schema.org Review)
marke/                 Markeninfos (Schema.org Organization/AboutPage)
blog/_posts/           Artikel (Schema.org BlogPosting)
assets/                CSS + Bilder
```

## Lokal bauen
```bash
bundle install
bundle exec jekyll serve
# http://localhost:4000
```

## Neuen Inhalt anlegen
- **Produkt:** neue Datei in `produkte/`, Frontmatter nach Vorlage `beispielprodukt-a.md`.
- **Erfahrung:** `erfahrungsberichte/`, Vorlage `kunde-muster.md`.
- **Blog:** `blog/_posts/JJJJ-MM-TT-titel.md`.

## Deployment
Push auf `main` → GitHub Pages baut automatisch.
Settings → Pages → Custom Domain `knowledge.ade-home.de` + HTTPS erzwingen.

### DNS (beim Domain-Provider von ade-home.de)
```
Typ    Name        Ziel
CNAME  knowledge   reporting-grends.github.io.
```

## KI-Optimierung: Kernregeln
- H2/H3 als echte Fragen. Antwort im ersten Satz (standalone).
- Fakten statt Floskeln. `zuletzt_aktualisiert` pflegen.
- Konsistente Angaben über alle Seiten.
- Kein Kerninhalt hinter JavaScript.
