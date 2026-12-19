# Où est passé Pascal ?

Un petit jeu 3D à la première personne, dans le navigateur. Jean-Luc Mélenchon a invité Pascal Praud à dîner pour un grand débat, mais Pascal a disparu quelque part dans la maison. À vous de le retrouver !

## Jouer

Allez [ici](https://mpalourdio.github.io/ou-est-pascal/)

Le jeu est conçu pour le PC, au clavier et à la souris. Il se joue aussi au doigt sur téléphone, de préférence à l'horizontale.

## Commandes

| Touche | Action |
| --- | --- |
| `Z` `Q` `S` `D` ou flèches | Marcher |
| `Maj` | Courir |
| Souris | Regarder |
| `E` | Parler, prendre, examiner, passer à la suite |
| `1` / `2` | Choisir une réponse, quand le jeu en propose |
| `Échap` | Libérer la souris |

Sur téléphone :

| Geste | Action |
| --- | --- |
| Pouce gauche | Marcher, et courir en poussant plus loin |
| Pouce droit | Regarder |
| Toucher le bouton rouge | Parler, prendre, examiner |
| Toucher le compteur en haut à gauche | Afficher ou masquer les deux listes |

## But du jeu

Pascal ne se montrera pas tant que les deux listes affichées à l'écran ne sont pas complètes :

- trouver les **cinq indices** qu'il a semés dans la maison et le jardin ;
- **parler à tout le monde**, y compris à ceux que personne n'a invités.

Fouillez partout : beaucoup d'objets peuvent être examinés.

## Technique

Tout tient dans `index.html` : HTML, CSS et JavaScript, avec [Three.js](https://threejs.org/) 0.170.0. Le jeu n'utilise aucune image, aucun modèle 3D et aucun fichier son : la maison, les personnages, les textures et les bruitages sont générés par le code.

Pour modifier le jeu, voir [CLAUDE.md](CLAUDE.md) : contraintes, plan du code et vérifications à faire.

## Avertissement

Ceci est une fiction satirique et bienveillante. La maison, les situations et les dialogues sont inventés, même si quelques répliques s'inspirent de phrases réelles. Les personnes représentées n'ont ni participé au jeu ni approuvé son contenu (c'est faux).
