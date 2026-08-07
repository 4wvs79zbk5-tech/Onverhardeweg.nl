# Onverharde Weg — bestanden voor online zetten

## Mapstructuur (root van je hosting/GitHub Pages)

```
/ (root)
├── index.html
├── style.css
├── interim/index.html
├── advies/index.html
├── projectleiding/index.html
├── procesbegeleiding/index.html
├── over-jouko/index.html
└── contact/index.html
```

**Belangrijk:**
- Elke pagina (behalve de homepage) staat nu in zijn eigen map als `index.html`, zodat de URL geen `.html` toont (bv. `jouwsite.nl/interim/`).
- Afbeeldingen (logo, hero-foto, portretfoto) worden geladen vanaf de live GitHub Pages-URL (`https://4wvs79zbk5-tech.github.io/Onverhardeweg.nl/images/...`) — dit is tijdelijk; vervang deze URL's later door de definitieve paden op Mijn.host.
- De favicon-bestanden horen los in de root te staan.
- Upload alles in deze structuur naar de root van je hostingpartij of GitHub Pages-repository.
