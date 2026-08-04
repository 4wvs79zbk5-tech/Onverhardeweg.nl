# Onverharde Weg — bestanden voor online zetten

## Mapstructuur (root van je hosting/GitHub Pages)

```
/ (root)
├── index.html
├── interimmanagement.html
├── advies.html
├── projectleiding.html
├── procesbegeleiding.html
├── style.css
└── images/
    ├── portret-hoofd.jpg
    ├── portret-in-actie.jpg
    ├── sfeerbeeld-werkplek.jpg
    └── logo-onverhardeweg.png
```

**Belangrijk:**
- De map met de foto's moet exact `images` heten (kleine letters) — zo heten de bestanden in de HTML.
- De favicon-bestanden (`apple-icon-*.png`, `android-icon-192x192.png`, `favicon-*.png`, `ms-icon-144x144.png`, `manifest.json`) horen **los in de root** te staan (niet in `images/`) — de tags in elke pagina verwijzen naar `/bestandsnaam.png`. Zodra je deze bestanden aanlevert, in de root plaatsen.
- Vervang de 3 placeholder-foto's en het logo in `images/` later gewoon door de definitieve bestanden met dezelfde naam — er hoeft niets in de HTML aangepast te worden.
- Upload alles in deze structuur naar je hostingpartij of naar de root van je GitHub Pages-repository.
