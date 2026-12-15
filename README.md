# Rubelike

Phrase choc : Rubelike, le tower defense roguelike qui vous permet de battre vos ennemis à votre façon.

- Type de projet : jeu vidéo
- Auteur : Simon Paquin

## 1. L'analyse des besoins

### Le public cible

Nommer le public cible (ex. : les joueurs de 16 à 25 ans qui aiment les jeux de plateforme difficiles) : Joeurs avec esprits compétitifs et gens qui s'ennuient durant les pauses.

Ce qui est important pour ce public : Un jeu pas trop complex que tout le monde peut jouer tout en laissant de l'expression de talent pour les joueurs voulant pousser le jeu plus loin

### La concurrence

| Jeu comparable | Ses forces | Ses faiblesses | Ce qui nous distingue |
|---|---|---|---|
| Core : Idle Tower Defense | Simple et facile à comprendre, Style visuel très clean, basse exigence en performance | Très peu de nuance/façon de jouer dû au upgrades étant simplement des augmentation de stat, aucun aspect *RNG* pour donner une chance au moins bon joeur | On n'utilise un systême progressif de cartes de technologies et d'abilités d'artéfactes à la place de simple *boost* de stat. |
| slay the spire | excellent *gameplay*, basse exigence en performance | Début de jeu répétitif, trop complex pour le grand public, jeu trop lourd (Go) pour être hébergé en ligne | style de combat et style visuel |

## 2. Le concept

- Catégorie et genre : Tower defense roguelike
- Plateforme(s) : Feuille de personnage TIM (navigateurs)
- Le concept en une phrase (un personnage, un objectif, un obstacle) : Défendre son cube des ennemis se dirigeant vers lui en les visant et améliorant ses capacités
- Durée d'une partie et rejouabilité (pourquoi recommencer ?) : 8 à 40 minutes, rejouer pour battre ses amis lorsqu'ils battent ton record, améliorer ton record quand tu remarque avoir fait une erreur et pour essayer d'être le meilleur joueur à la fin de la session afin d'obtenir un prix.

### Les éléments importants appliqués au projet

<!-- Au minimum 4 éléments présentés : au moins fun, flow, mécaniques ou boucle/phases de jeu, agentivité ou narration -->

- **Le fun** (source de plaisir pour ce type de joueur, sans utiliser le mot fun) : une grande satisfaction vennant du principe simple du plus gros chiffre = content et le plaisir de pouvoir moquer ton ami quand tu bat son record
- **Le flow** (comment le défi s'équilibre avec les capacités du joueur) : tu peux durer probablement 8 à 20 minutes sans trop savoir quoi aller chercher comme technologies et reliques  
- **Les mécaniques** :
    - Objectif, condition de victoire, condition de défaite : Nombre de vague survécu le plus haut possible
    - Mécanique cœur : achat de paquet de carte de technologies
    - Mécanique secondaire : Magazin spécial à chaque 4 tour ou tu peut acheter des artéfactes, qui te donne un pouvoir temporaire avec un cooldown dont tu as une limite de 3 (que tu gagnes aussi à chaque boss au 10 vagues) et des cartes sans avoir besoin de se fier à la chance
- **La boucle et les phases de jeu** :
    - Boucle (action → rétroaction → récompense) : Tue tout les ennemis de ta vague - Obtien des crédits - Tu peut acheter un paquet de cartes de technologies ou économiser pour le prochain magazin
    - Phase 1 : *Early game* le jeu est facile donc tu achète des cartes qui vont augmenter de pouvoir dans le futur en combinant son effet avec d'autres (transition : quelque part entre vague 20)
    - Phase 2 : *Mid game* Le jeu commence à devenir plus dur donc il faut commencer à prendre des options qui donne du pouvoir immédiat sans abandonner totalement l'investissement (transition : vague 40)
- **L'agentivité** (quels choix significatifs a le joueur ?) : Choix d'agencement entre les cartes qui sont offertes dans le but de les faire fonctionner ensemble pour atteindre un but qui peux aider à survivre plus de vagues (différents *builds*)

### En quoi le concept répond aux attentes du public

Le jeu à une entrée facile, simple et gratuite, ce qui est rare en roguelike.

## 3. La direction artistique (moodboard)

![Image du jeu](/jeu.png)

- Style visuel (pixel art, 2D dessiné, 3D, etc.) et pourquoi il convient au jeu : minimaliste 2d basée sur des géométrie simple
- Palette (nommez l'ambiance, ex. : Sunset Miami vibe) : customisable, s'adapte avec la couleur de fond d'écran de la character sheet
    - Quel est le lien avec le projet? Jeux peut couvrir l'écran ou être minimalisé sur le coté de la character sheet et doit donc suivre le style visuel et être simple.
- Typographies (au moins 2 graisses, pour le titre et l'interface) : Suis encore une fois le style choisi de la character sheet
    - Quel est le lien avec le projet? Le jeu doit fit in avec la character sheet
- Ambiance sonore et musique : ambiance 8 bit moderne avec une soundtrack qui jou aléatoirement des chansons qui flow les unes dans les autres peut importe l'ordre avec un style similaire.

## 4. La maquette

- Croquis de l'interface (écran principal, HUD, menu) :

![Image du jeu](/jeu2.png)
![Image du jeu](/jeu3.png)

- Diagramme des mécaniques ou phases de jeu (phases, conditions de transition, victoire et défaite) :

![Image du jeu](/technology.webp)

## 5. Le plan de développement

### Préproduction

- Tâche : Choisir le language à utiliser
- Tâche : Créer le systême de cartes (raretés, probabilités de tirage, synergies possibles entre cartes pour créer des *builds*)
- Tâche : Créer prototype sans textures
- Intervenants : Dévelopeur indé
- Livrable de fin de phase : Principe crée, prototype jouable

### Production

- Tâche : Programmer le cœur du jeu (cube, tir/visée, déplacement des ennemis, points de vie, génération des vagues)
- Tâche : Créer les boss (aux 10 vagues) et les variantes d'ennemis (rapide, résistant, etc.)
- Tâche : Créer le leaderboard et la sauvegarde du meilleur score.
- Intervenants : Dévelopeur indé
- Livrable de fin de phase : Gameplay complet

### Postproduction

- Tâche : Créer la musique
- Tâche : Optimiser la performance du jeu
- Tâche : Tester la compatiblité entre les navigateurs (chrome, firefox, safari, ...)
- Intervenants : Dévelopeur indé, Compositeur
- Livrable de fin de phase : Jeu complet et fonctionel, publié sur la character sheet

### Opération

- Tâche : Donner la récompense du top 3 de la session à la fin de session.
- Tâche : S'assurer qu'un build ne sois pas *op*/plus fort que tout et faire des *nerf*/*buffs* au besoin
- Tâche : S'assurer qu'une méthode de triche soi bloqué si une est trouvé
- Intervenants : Développeur indé
- Livrable (ou mesure de succès) : au moin 20 joueurs par groupe de session ont complété une partie et sont donc sur le leaderboard (donc 100-120 joueurs environ total.)

### Les risques

- Risque 1 : Manque de motivation (solution : Travailler sur le projet un peu à tout les jours afin de ne pas brûler.)
- Risque 2 : Manque d'inspiration sur les technologies/artéfactes (solution : Demander de l'aide à des camarades de classe et peut être faire un formulaire de suggestion pour les élèves du cégep.)

## 6. Le plan de financement

| Palier | Récompense |
|---|---|
| Prototype jouable | Boîte de timbits |
| Assets du jeu finis | Boite de donuts |
| Jeu fini | Party pizza |

- Promotion de la campagne (1 stratégie) : Convaincre des prof de mentionner le jeux/me laisser présenter le jeux et la récompense de 1ère place (pourquoi elle rejoint le public cible : On atteint facilement tout le public cible sans avoir de dépenser d'argent)

## 7. La conclusion

- Ce qui rend le projet innovant : Il n'y a rien de la sorte en ce moment sur le site de la character sheet
- Ce qui le distingue de la concurrence : Le jeux n'est pas trop complexe tout en retenant des possibilités de combo et d'expression de talent.
- Pourquoi il pourrait attirer des contributeurs : Des contributeurs ne seraient pas nécessaire pour un petit projet de cette taille mais des camarades de classes pourait aider probablement ici et là pour gagner de l'expérience ou simplement faire un jeu.

## 8. Sources et crédits

- Contenu généré par IA : outil et version, requête utilisée : toutes mes images, nano banana 2.1 et 3.0, requêtes: https://share.gemini.google/AW9sZzTS3ATW
