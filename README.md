# writings.dev — Static Webpage

Reproduction en HTML/CSS d'une maquette Figma d'un blog pour développeurs : hero, filtres de catégories, grille d'articles, pagination et footer.

## Aperçu

- Maquette Figma : [writings.dev](https://www.figma.com/design/nh0V05z3NB87ue9v5PcO3R/writings.dev?node-id=39-40)
- Palette : fond sombre `#232830`, accent rouge/rose `#ff7575`, bleu `#4a9de0`
- Police : Franklin Gothic Medium (fallback Arial Narrow / Arial / sans-serif)

## Structure

```
.
├── Index.html
├── style.css
└── res/
    ├── Logo.png
    ├── Grid Icon.png
    ├── List Icon.png
    ├── imageX.png
    └── imageArticles/
```

## Sections implémentées

- **Header** — logo texte "writings.dev" + navigation (categories / articles / about)
- **Hero** — logo (plume/encrier), titre "Writings for Developers", sous-titre
- **Filtres de catégories** — icônes grille/liste + liste de tags (JavaScript, DevOps, Cloud, Terraform, Architecture, Scalability, Explainers)
- **Grille d'articles** — 9 cards (image, titre, description, date + catégorie) en grid 3 colonnes
- **Pagination** — Previous / numéros de page / Next, page active soulignée
- **Footer** — crédit "by @xxx" et bouton "Follow"

## Écarts connus avec la maquette

- Le contenu des cards est répété à l'identique (placeholder) au lieu d'avoir un titre/texte propre par article comme dans la maquette.
- Les pseudos du footer (`@chenlaug`) diffèrent de ceux de la maquette (`@kamrify` / `@writingsdev`).

## Lancer le projet

Ouvrir `Index.html` directement dans un navigateur, ou servir le dossier avec un petit serveur statique :

```bash
python -m http.server 8000
```

puis visiter `http://localhost:8000/Index.html`.
