# Carte historique — année par année

Carte du monde interactive avec curseur temporel, de 5000 av. J.-C. à 2024.
Deux jeux de données historiques superposables au choix de l'utilisateur.

## Déploiement

Site statique, aucune étape de build.
Cloudflare Pages : build command vide, output directory `/`.

**Avant de publier : déposer `og.png` (1200×630) à la racine.

## Données

| Fichier | Source | Licence |
|---|---|---|
| `data/cliopatria.v1.topo.json` | Cliopatria, Seshat Global History Databank (2025) | CC BY 4.0 |
| `data/historical-basemaps.v1.topo.json` | historical-basemaps, A. Ourednik et contributeurs | GPL-3.0 |
| `data/land-110m.v1.json` | Natural Earth 110m via world-atlas | domaine public |

Les deux premiers ont été **modifiés** : simplification des géométries, conversion
en TopoJSON, réorientation de 18 anneaux inversés, suppression d'un polygone
auto-sécant, normalisation du champ MemberOf. Détail complet dans le panneau
« À propos » du site.

## Licence

Ce dépôt est distribué sous **GPL-3.0**, par héritage de la couche
historical-basemaps qui est elle-même sous GPL-3.0 et que le site transmet au
navigateur du visiteur. Voir `LICENSE`.

Si la couche historical-basemaps est retirée un jour, il ne reste que des
sources permissives (CC BY 4.0 et domaine public) et le dépôt peut passer
sous une licence de ton choix.
