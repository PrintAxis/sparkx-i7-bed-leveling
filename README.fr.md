# Creality SparkX i7 : régler le plateau à la main

[English version](README.md) · [Version web](https://printaxis.github.io/sparkx-i7-bed-leveling/fr.html) · [Voir la vidéo (1 min)](docs/video/bed-leveling-fr.mp4)

[![Voir la vidéo (1 min)](docs/img/cover-fr.jpg)](docs/video/bed-leveling-fr.mp4)

La SparkX i7 a 4 vis sur les côtés du plateau, avec des ressorts. Elles permettent de régler la hauteur de chaque coin à la main. J’ai trouvé aucune doc officielle de Creality là-dessus, donc voilà un guide.

## C’est pour toi si

- La première couche accroche d’un côté et pas de l’autre
- Tes pièces se décollent toujours dans le même coin
- Ton mesh dans Fluidd montre plus de 0,4 mm entre le point le plus haut et le plus bas

L’auto-leveling rattrape une partie des défauts par logiciel, mais il redresse pas le plateau. Plus il est droit au départ, moins il y a à corriger.

## Où sont les vis

2 à gauche, 2 à droite, sur les côtés du plateau. Une par coin.

![Les 4 vis sur les côtés du plateau](docs/img/screws-fr.jpg)

## Comment ça marche

Vis serrée, le coin est bloqué. Quand tu la desserres, le ressort pousse le coin vers le haut. Donc tu desserres, tu laisses la buse caler la hauteur, et tu resserres. C’est pareil si le coin est trop bas ou trop haut.

![Animation : desserrer, buse à Z0, resserrer](docs/img/how-it-works-fr.gif)

## Avant de commencer

> [!WARNING]
> Ce n’est pas une procédure officielle Creality. Tu le fais à tes risques.

- Desserre **une seule vis à la fois**, jamais les 4.
- Desserre la vis **avant** de descendre la buse, sinon elle peut taper dans un coin trop haut.
- Buse propre et froide, plateau vide et propre.
- Garde l’arrêt d’urgence à portée. Si ça force, arrête, remonte la buse et vérifie.
- Si un coin **ne remonte pas** quand tu desserres sa vis, ne va pas plus loin : ta machine est peut-être montée autrement. Ouvre une issue pour me le dire.

## Étape par étape

Il te faut un outil adapté aux vis et l’accès à Fluidd sur `http://IP_DE_L_IMPRIMANTE:4408`.

1. Dans Fluidd, fais **Home All** puis **Calibrate**. Garde une capture du mesh pour comparer après.

2. Dans la console, fais le home, efface le mesh et remonte la buse.

   ```gcode
   G28
   BED_MESH_CLEAR
   G1 Z10 F600
   ```

3. Va au premier coin, avant gauche.

   ```gcode
   G1 X30 Y30 F6000
   ```

4. Desserre la vis de ce coin, juste assez pour le libérer.

5. Descends doucement la buse. Elle cale le coin à la bonne hauteur.

   ```gcode
   G1 Z0 F120
   ```

6. Resserre la vis sans forcer, puis remonte la buse **avant de bouger**.

   ```gcode
   G1 Z10 F600
   ```

7. Refais les étapes 3 à 6 pour les autres coins, en croix.

   | Ordre | Coin | Commande |
   |---|---|---|
   | 1 | Avant gauche | `G1 X30 Y30 F6000` |
   | 2 | Arrière droite | `G1 X230 Y230 F6000` |
   | 3 | Arrière gauche | `G1 X30 Y230 F6000` |
   | 4 | Avant droite | `G1 X230 Y30 F6000` |

   ![Ordre des coins](docs/img/order-fr.jpg)

8. Refais **Home All** puis **Calibrate** et compare. Un 2e tour est souvent utile, parce que les coins jouent les uns sur les autres.

## Lire le mesh

| Écart entre le plus haut et le plus bas | Ce que ça veut dire |
|---|---|
| 0,2 à 0,3 mm | Très bien |
| Jusqu’à 0,4 mm | Ça passe |
| Plus de 0,4 mm | Refais un tour |

Ces repères viennent de la communauté, pas de Creality. Les valeurs sur les images sont des exemples.

![Mesh avant](docs/img/mesh-before-fr.jpg)

![Mesh après](docs/img/mesh-after-fr.jpg)

## Tu as essayé ?

Poste ton mesh avant/après dans les issues. Et si ta machine réagit autrement, dis-le-moi, je mettrai le guide à jour.

## Crédits

Guide réalisé par [PrintAxis](https://printaxis.fr), atelier d’impression 3D à Saint-Quentin (Aisne).

Merci à **ChrisDD96**, qui a partagé une méthode proche et les repères du mesh sur le [forum Creality](https://forum.creality.com/t/mesh-bed-and-abl/53650).

## Licence

Tu peux réutiliser le texte, les images et les vidéos en citant PrintAxis avec un lien vers cette page ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr)). Le modèle 3D des images est simplifié. Ce projet n’est pas affilié à Creality.
