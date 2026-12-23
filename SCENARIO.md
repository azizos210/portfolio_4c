# Scénario du portfolio d'Aziz Mhamdi

**Idée :** le visiteur fait défiler la page, et le défilement fait avancer l'histoire. Aziz se présente, marche jusqu'à sa bibliothèque, puis chaque livre sort de l'étagère, s'ouvre et se feuillette. Chaque livre est un projet. Le dernier est le CV.

**Style :** celui de la vidéo de référence. Lumière beige, grands rayons obliques, feuilles volantes, fond flou, grand titre en bas à gauche, boutons Index et Contact en haut à droite.

**Règle :** rien n'avance tout seul. Si le visiteur s'arrête, le marcheur s'arrête. S'il remonte, l'histoire revient en arrière.

L'unité de durée est la hauteur d'écran (1 = un écran de défilement).

## Scène 1. Ouverture (0 à 0,9)

| Élément | Ce qu'on voit |
|---|---|
| Image | La photo d'Aziz, grande, dans un hall clair. Des feuilles volent. |
| Texte | « Aziz Mhamdi ». Étudiant ingénieur à ESPRIT, cybersécurité et cloud. |
| Défilement | La photo descend et quitte le cadre. À sa place, on découvre un homme en costume noir, de dos. |

## Scène 2. La marche (0,9 à 5)

L'homme avance dans le hall. Ses pas suivent la distance parcourue, donc ses pieds ne glissent pas. Son ombre l'accompagne et la caméra le suit de derrière. Quatre phrases passent, reprises du portfolio d'origine :

1. **Ingénieur de formation, bâtisseur par habitude.** Je veux comprendre comment un système se comporte avant de décider comment le protéger.
2. **D'abord, cartographier.** Avant d'écrire une ligne, je suis le trajet des données, des services et des utilisateurs.
3. **Ensuite, livrer par petites étapes.** Des morceaux qui marchent plutôt que des maquettes polies.
4. **Et durcir, par habitude.** Journaux, moindre privilège, réglages prudents.

## Scène 3. La bibliothèque (5,1 à 6,5)

Les colonnes laissent place aux étagères. L'homme s'arrête devant un mur rempli de livres beiges. Dix livres seulement sont en couleur.

> **Voici ma bibliothèque.** Neuf livres pour neuf projets. Le dixième est mon CV.

## Scènes 4 à 12. Un livre par projet (3,9 écrans chacun)

Chaque livre suit le même mouvement :

1. Il quitte l'étagère et vole vers le visiteur. Le fond devient flou.
2. La couverture s'ouvre.
3. Les pages tournent une à une, avec un temps d'arrêt pour lire.
4. Le livre s'envole à gauche pendant que le suivant arrive.

| Double page | À gauche | À droite |
|---|---|---|
| 1 | Papier de garde | Titre du projet |
| 2 | Illustration propre au projet | Le projet en une phrase |
| 3 | Technologies | Comment ça marche |
| 4 | Lettre géante, ou ce qui a été réalisé | Lien GitHub, ou période |

| Ordre | Livre | Couleur | Source |
|---|---|---|---|
| 1 | NetGuardian AI | Bleu cobalt | Portfolio |
| 2 | MatchiMission AI | Safran | Portfolio |
| 3 | 3alemni | Vert, avec le titre en arabe | Portfolio |
| 4 | Network Lab Series | Ivoire | Portfolio |
| 5 | Smart Hire | Rouge orangé | Portfolio |
| 6 | Spring Cloud | Bleu ciel | Portfolio |
| 7 | Détection du cancer de la peau | Rose | CV |
| 8 | Infrastructure réseau sécurisée | Noir et vert | CV |
| 9 | Plateforme éducative intelligente | Lilas | CV |

## Scène 13. Le dernier livre : le CV (4,7 écrans)

Couverture noire et or, avec le monogramme « am » du portfolio d'origine.

| Double page | À gauche | À droite |
|---|---|---|
| 1 | Papier de garde | Photo, nom, titre |
| 2 | Résumé | Contact, langues |
| 3 | Stage de fin d'études chez Designet | Tunisie Telecom, Commune de Chebika |
| 4 | Éducation, certifications | Compétences |
| 5 | Projets | Merci de votre lecture |

## Scène 14. La fin (1,7)

La caméra recule. L'homme est toujours devant sa bibliothèque.

> **Construisons quelque chose de sûr.** Ouvert aux stages et aux postes juniors.

Boutons : e-mail, GitHub, relire le CV.

## Interactions

- **Clic sur un livre :** son texte s'ouvre en grand, facile à lire.
- **Index :** la liste des dix livres, avec accès direct.
- **Repères à droite :** dix traits, un par livre.
- **Soleil :** la bibliothèque passe en lumière de nuit.
- **Flèches gauche et droite :** livre précédent ou suivant.
- **Téléphone :** le livre s'affiche page par page.
- **Sans 3D :** le même contenu s'affiche en page simple.

## Modifier le contenu

Tous les textes et toutes les couleurs sont dans `js/data.js`. Pour ajouter un projet, copiez un bloc de `LIVRES`, placez-le avant celui du CV et changez ses valeurs. L'étagère a dix places de couleur : au-delà, il faut aussi ajouter une place dans `PLACES` (`js/scene.js`).
