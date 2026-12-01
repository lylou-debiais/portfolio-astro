# Portfolio - base de départ (Astro + Tailwind)

## Installation

```sh
npm install
npm run dev
```

Le site est alors disponible sur http://localhost:4321

## Structure

```text
src/
├── database/
│   └── projects.json        # Les données de vos projets
│   └── sections.json        # Les rubriques du portfolio et leurs liens
├── components/
│   └── DeskMap.astro        # Le bureau et ses liens interactifs
├── layouts/
│   └── Layout.astro         # Structure commune (head, nav, footer)
├── pages/
│   ├── index.astro          # Le bureau                 → /
│   ├── [slug].astro         # Les autres rubriques      → /a-propos
│   └── projets/
│       ├── index.astro      # Liste des projets         → /projets
│       └── [slug].astro     # Page d'un projet          → /projets/projet-1
└── styles/
    └── global.css           # Import de Tailwind
```

## Ajouter un projet

Ajoutez un objet dans `src/database/projects.json` et placez son image dans
`public/images/`. Le champ `slug` sert à construire l'URL de la page du projet :
il doit être unique, en minuscules, sans espaces ni accents.

Les liens de navigation et les zones cliquables du bureau utilisent les mêmes
rubriques, définies dans `src/database/sections.json`.

La rubrique 03 est le CV, la rubrique 05 est le parcours et le ping-pong se
trouve dans la rubrique « En dehors des écrans ».
Le CV affiché et téléchargeable est le fichier `public/cv-lylou-debiais.pdf`.

```json
{
    "slug": "mon-nouveau-projet",
    "number": "09",
    "name": "Mon nouveau projet",
    "category": "Type de projet",
    "subtitle": "SAÉ ou stage — Nom du projet",
    "description": "Une courte description du projet.",
    "image": "/images/mon-nouveau-projet.png",
    "technologies": ["Astro", "Tailwind"],
    "details": {
        "target": "La compétence visée par le projet.",
        "realization": "Ce que vous avez réalisé.",
        "objectives": ["Premier objectif"],
        "question": "La question à laquelle le projet répond.",
        "steps": ["Une étape du travail réalisé."],
        "skills": ["Une compétence développée"],
        "links": [{ "label": "Voir le projet", "url": "https://example.com" }],
        "documents": [{ "label": "Consulter le document", "url": "https://example.com/document.pdf" }]
    }
}
```

La page `/projets/mon-nouveau-projet` est générée automatiquement.
Les champs `links` et `documents` sont facultatifs. Les autres champs de `details`
servent à construire la fiche détaillée du projet.

## Commandes

| Commande          | Action                                    |
| :---------------- | :---------------------------------------- |
| `npm run dev`     | Lance le serveur de développement         |
| `npm run build`   | Génère le site final dans `./dist/`       |
| `npm run preview` | Prévisualise le site généré               |

## Documentation

- Astro : https://docs.astro.build
- Tailwind CSS : https://tailwindcss.com/docs
