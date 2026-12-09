# Mettre à jour le site

Tout le contenu du site est dans des fichiers texte simples. Modifie le fichier,
fais `git commit` puis `git push` : GitHub Pages reconstruit le site en 1 à 2 minutes.

| Je veux…                         | Fichier à modifier                       |
| -------------------------------- | ---------------------------------------- |
| Ouvrir / fermer / ajouter un poste | `_data/jobs.yml` (`status: open` ou `closed`) |
| Texte de la page Work with me    | `work-with-me.md`                        |
| Poste, bio, liens, mots-clés     | `_data/profile.yml`                      |
| Expérience et formation          | `_data/experience.yml`                   |
| Axes de recherche                | `_data/research_areas.yml`               |
| Projets et financements          | `_data/grants.yml`                       |
| Publications                     | `_data/publications.yml`                 |
| Thèse                            | `_data/thesis.yml`                       |
| Mentors                          | `_data/mentors.yml`                      |
| Encadrement                      | `_data/supervision.yml`                  |
| Enseignement                     | `_data/teaching.yml`                     |
| Reviewing et service             | `_data/service.yml`                      |
| Centres d'intérêt                | `_data/interests.yml`                    |
| Ordre des sections de l'accueil  | `index.md`                               |

## Latest News est automatique

Il n'y a pas de fichier d'actualités. Ajoute `news_date: AAAA-MM-JJ` à n'importe quelle entrée
et elle apparaît dans Latest News à cette date, avec une étiquette selon le fichier :

| Fichier                     | Étiquette                              |
| --------------------------- | -------------------------------------- |
| `_data/publications.yml`    | New paper                              |
| `_data/experience.yml`      | New position                           |
| `_data/grants.yml`          | Funding / Proposal submitted           |
| `_data/supervision.yml`     | Supervision                            |
| `_data/teaching.yml`        | Teaching (un établissement ou un point de cours) |
| `_data/service.yml`         | Service                                |
| `_data/jobs.yml`            | We're hiring (tant que `status: open`) |

Facultatif : `news_title:` et `news_text:` remplacent le titre et le texte générés.
Les actualités des 12 derniers mois sont affichées (15 au maximum) (réglable en haut de `_includes/sections/news.html`). La date peut être `AAAA-MM-JJ` ou seulement `AAAA-MM`.

## Règles du format YAML

- L'indentation compte : utilise des espaces, jamais de tabulation.
- Une nouvelle entrée de liste commence par `- `.
- Les textes acceptent le Markdown : `**gras**`, `*italique*`, `[texte du lien](https://...)`.
- Si un texte contient `: ` ou commence par `*`, `[` ou `"`, mets-le entre guillemets doubles.
- Dans les publications, « G. Maudet » est mis en gras automatiquement.

## Voir le site avant de pousser (facultatif)

Avec Ruby installé : `gem install jekyll minima` puis `jekyll serve` dans ce dossier,
et ouvrir http://localhost:4000.
