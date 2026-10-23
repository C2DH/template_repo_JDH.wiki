# Résin ‐ Le Journal of Digital History: des articles à plusieurs couches au savoir‐faire de la reproductibilité

## Agenda

|               | Activité                                                                                                                                                                                                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 16:00 - 16:30 | Présentation de l'équipe, du site web et de l'aspect éditorial                                                                                                                                                                                            |
| 16:30 - 17:00 | **Partie 1 : Environnement d'écriture**                                                                                                                                                                                                                   |
| 17:00 - 17:10 | Pause café ☕️                                                                                                                                                                                                                                             |
| 17:10 - 17:30 | **Partie 2 : <br> 1. Comment valoriser le travail d'ingénieur de recherche par la couche herméneutique et la couche code & data ? <br> 2. Reproduction des articles <br> 3. Manque d'homogénéisation des pratiques sur les outils (exemple de Git) <br>** |
| 17:30 - 18:00 | Finalisation des notebooks et partage des articles <br> Visualisation des fingerprints                                                                                                                                                                    |

## Liens utiles :link:

- [Présentation de l'équipe](https://docs.google.com/presentation/d/1PqwDINCiAVqIeQUau3XfODdSMCjgR_G6znpOSzLZS2Y/edit?usp=sharing)

### Journal of Digital History

- [Le guide d'écriture pour les auteurs](https://journalofdigitalhistory.org/en/guidelines)
- [La page de soumission d'article](https://journalofdigitalhistory.org/en/submit)
- [Le pré-visualiseur d'article](https://journalofdigitalhistory.org/en/notebook-viewer-form)
- [Le pré-visualiseur du fingerprint](https://journalofdigitalhistory.org/en/fingerprint-viewer)

### GitHub

- [Le modèle de répertoire](https://github.com/C2DH/template_repo_JDH)

## Partie 1 : Environnement d'écriture 📝

**What you need to do:** Choose your setup approach.

| Approche                                                                                                                                                                                                    | Idéal pour                                                                                       | Valeur principale                                                                                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Installation locale](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#part-3--writing-environments-for-jdh-notebooks---advantages-and-limitations) | Pratique/Bricolage                                                                               | Contrôle, mais vous gérez l'installation et les dépendances                                                                                                                                                                          |
| [Jupyter Stack avec Docker](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#2-jupyter-stack-with-docker)                                           | Reproductible/Conteneurisé                                                                       | Isolation, portabilité, une méthodologie durable                                                                                                                                                                                     |
| [Google Colab](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#3-google-collab)                                                                    | Clé en main                                                                                      | Commodité, support, Gemini, GPU, cloud                                                                                                                                                                                               |
| [Positron](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#4-positron)                                                                             | Analyste d'abord/IDE polyglotte                                                                  | Un IDE natif pour la science des données destiné aux utilisateurs de Python et R : explorateur de variables et de données, graphiques, console et notebooks réunis en un seul endroit, avec gestion d'environnement intégrée         |
| [JupyterHub](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#5-jupyterhub)                                                                         | Équipes/institutions avec un serveur partagé et géré                                             | Un serveur géré pour de nombreux utilisateurs : installation, authentification et ressources centralisées, afin que chaque personne dispose d'un environnement prêt à l'emploi sans rien installer                                   |
| [Notebook.link](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#6-notebooklink)                                                                    | Auteurs, enseignants et lecteurs souhaitant exécuter ou partager un notebook sans rien installer | Les notebooks s'exécutent entièrement dans le navigateur grâce à JupyterLite et WebAssembly, avec des projets stockés dans le cloud, des liens permanents vers des notebooks partageables, et aucun serveur ni installation requise. |

## Partie 2

### Partie 2.1 : Comment valoriser le travail d'ingénieur de recherche par la couche herméneutique et la couche code & data ? 📊

#### Comment sourcer un logiciel dans un article ?

- [Tracking and tracing audiovisual reuse: Introducing the Video Reuse Detector](https://journalofdigitalhistory.org/en/article/BuWvtJFxh3wy?idx=26)
- [In search of an interpretative environment for digital traces: the building of Arvest](https://journalofdigitalhistory.org/en/article/8X2RX68Qavxr)

Se pose aussi dès fois, la question de l'affiliation des auteurs.

#### Les entretiens : mise en forme des dialogues

- ["Chronoferencing the Italian-Slovenian Borderlands. Citizen Science, Oral History and Output Criticism"](https://journalofdigitalhistory.org/en/article/6ig87tC5GKjQ?idx=40)

#### Intéractivité avec les cartes

- ["Secret Societies and Revolving Doors: Using Mapping the Gay Guides to Study LGBTQ Life in the United States, 1965-1989"](https://journalofdigitalhistory.org/en/article/X3MGSKqAycaT?layer=hermeneutics&idx=36&pidx=36&lh=1187&y=661&pl=narrative)
- [“Murderous, Unwarrantable, and Very Cold”: Mapping the Rise of Extralegal Collective Killing in the United States, 1783-1865](https://journalofdigitalhistory.org/en/article/8pGzPyTDKBjR?layer=narrative&idx=34)

### Partie 2.2 : Reproduction des articles

| Étape                                                                             | Ce que nous faisons                                                                                                                                                                                                                                                           | Résultat                                                                                            |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **1. Vérification du dépôt** :writing_hand:                                       | Vérifier que le dépôt GitHub est accessible, qu’il respecte le modèle JDH et qu’il ne dépasse pas les limites de taille.                                                                                                                                                      | Dépôt validé                                                                                        |
| **2. Reconstitution de l’environnement** :gear: :writing_hand:                    | Recenser toutes les versions des paquets, y compris celles des imports non déclarés repérés dans le notebook. Définir la version de Python et vérifier la compatibilité des paquets.                                                                                          | `requirements.txt` avec versions épinglées — vérification automatique par l’action GitHub Nbconvert |
| **3. Exécution dans un environnement propre** :gear:                              | Exécuter le notebook de bout en bout dans un environnement neuf (Binder ou Docker), jamais dans mon propre environnement. Conserver les sorties partielles et les traces d’erreur.                                                                                            | Journal d’exécution                                                                                 |
| **4. Comparaison des sorties** :writing_hand:                                     | Comparer, cellule par cellule avec ReviewNB, les sorties réexécutées à celles enregistrées par l’auteur.                                                                                                                                                                      | Liste des cellules identiques et différentes — vérification manuelle                                |
| **5. Vérification des ressources** :gear: :writing_hand:                          | Vérifier que toutes les URL, les liens GitHub et les jeux de données existent et se chargent. Signaler les chemins locaux codés en dur et les identifiants personnels, et recommander l’utilisation de comptes génériques propres au projet plutôt que de comptes personnels. | Rapport sur les liens et les données                                                                |
| **6. Vérification des références** :writing_hand:                                 | Vérifier que chaque référence citée comporte les champs Zotero obligatoires.                                                                                                                                                                                                  | Bibliographie vérifiée                                                                              |
| **7. Conformité aux exigences du JDH** :gear:                                     | Vérifier les balises, les métadonnées et les chemins d’accès aux ressources par rapport aux consignes.                                                                                                                                                                        | Liste de contrôle de conformité                                                                     |
| **8. Retour à l’auteur par courriel ou dans la discussion GitHub** :writing_hand: | Effectuer des échanges jusqu’à ce que le notebook s’exécute sans erreur.                                                                                                                                                                                                      | Article vérifié et reproductible                                                                    |
