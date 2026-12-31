# Creality SparkX i7 : régler le plateau à la main

[English version](README.md) · [Version web](https://printaxis.github.io/sparkx-i7-bed-leveling/fr.html) · [Vérifier mon mesh](https://printaxis.github.io/sparkx-i7-bed-leveling/fr.html#calc) · [Voir la vidéo (1 min)](docs/video/bed-leveling-fr.mp4)

[![Voir la vidéo (1 min)](docs/img/cover-fr.jpg)](docs/video/bed-leveling-fr.mp4)

La SparkX i7 a 4 vis sur les côtés du plateau, avec des ressorts. Elles permettent de régler la hauteur de chaque coin à la main. Je n’ai trouvé aucune documentation officielle de Creality sur le sujet, voici donc un guide.

## Ce guide est pour vous si

- La première couche accroche d’un côté et pas de l’autre
- Vos pièces se décollent toujours dans le même coin
- Votre mesh dans Fluidd montre plus de 0,4 mm entre le point le plus haut et le plus bas

L’auto-leveling rattrape une partie des défauts par logiciel, mais il ne redresse pas le plateau. Plus il est droit au départ, moins il y a à corriger.

## Un résultat réel

Ma propre SparkX i7, mesurée dans Fluidd avant et après le réglage des vis. L’écart entre le point le plus haut et le plus bas est presque trois fois plus petit. Le coin avant gauche reste un peu bas : un tour de plus aiderait.

| Avant: 1,15 mm | Après: 0,42 mm |
|---|---|
| ![Mesh du plateau dans Fluidd](docs/img/real-before.jpg) | ![Mesh du plateau dans Fluidd](docs/img/real-after.jpg) |

## Où sont les vis

2 à gauche, 2 à droite, sur les côtés du plateau. Une par coin.

![Les 4 vis sur les côtés du plateau](docs/img/screws-fr.jpg)

## Comment ça marche

Vis serrée, le coin est bloqué. Quand vous la desserrez, le ressort pousse le coin vers le haut. Desserrez, laissez la buse caler la hauteur, puis resserrez. Le geste est le même si le coin est trop bas ou trop haut.

![Animation : desserrer, buse à Z0, resserrer](docs/img/how-it-works-fr.gif)

## Avant de commencer

> [!WARNING]
> Ce n’est pas une procédure officielle Creality. Vous la suivez à vos risques.

- Desserrez **une seule vis à la fois**, jamais les 4.
- Desserrez la vis **avant** de descendre la buse, sinon elle peut taper dans un coin trop haut.
- Buse propre et froide, plateau vide et propre.
- Gardez l’arrêt d’urgence à portée. Si ça force, arrêtez, remontez la buse et vérifiez.
- Si un coin **ne remonte pas** quand vous desserrez sa vis, n’allez pas plus loin : votre machine est peut-être montée autrement. Ouvrez une issue pour me le dire.

## Étape par étape

Il vous faut un outil adapté aux vis et l’accès à Fluidd sur `http://IP_DE_L_IMPRIMANTE:4408`.

1. Dans Fluidd, faites **Home All** puis **Calibrate**. Gardez une capture du mesh pour comparer après.

2. Dans la console, faites le home, effacez le mesh et remontez la buse.

   ```gcode
   G28
   BED_MESH_CLEAR
   G1 Z10 F600
   ```

3. Allez au premier coin, avant gauche.

   ```gcode
   G1 X30 Y30 F6000
   ```

4. Desserrez la vis de ce coin, juste assez pour le libérer.

5. Descendez doucement la buse. Elle cale le coin à la bonne hauteur.

   ```gcode
   G1 Z0 F120
   ```

6. Resserrez la vis sans forcer, puis remontez la buse **avant de bouger**.

   ```gcode
   G1 Z10 F600
   ```

7. Refaites les étapes 3 à 6 pour les autres coins, en croix.

   | Ordre | Coin | Commande |
   |---|---|---|
   | 1 | Avant gauche | `G1 X30 Y30 F6000` |
   | 2 | Arrière droite | `G1 X230 Y230 F6000` |
   | 3 | Arrière gauche | `G1 X30 Y230 F6000` |
   | 4 | Avant droite | `G1 X230 Y30 F6000` |

   ![Ordre des coins](docs/img/order-fr.jpg)

8. Refaites **Home All** puis **Calibrate** et comparez. Un 2e tour est souvent utile, car les coins agissent les uns sur les autres.

## Lire le mesh

| Écart entre le plus haut et le plus bas | Ce que ça veut dire |
|---|---|
| 0,2 à 0,3 mm | Très bien |
| Jusqu’à 0,4 mm | Correct |
| Plus de 0,4 mm | Refaites un tour |

Ces repères viennent de la communauté, pas de Creality. Les valeurs sur les images sont des exemples.

![Mesh avant](docs/img/mesh-before-fr.jpg)

![Mesh après](docs/img/mesh-after-fr.jpg)

## Vérifiez votre mesh

Entrez vos valeurs : la page vous dit quel coin régler, et de combien. Rien ne quitte votre navigateur.

[Vérifier mon mesh](https://printaxis.github.io/sparkx-i7-bed-leveling/fr.html#calc)

## Des macros pour Fluidd

Ces macros amènent la buse à chaque coin à votre place : un bouton par coin, un autre pour descendre la buse. Elles refusent de démarrer si la buse est chaude ou si une impression est en cours.

> [!NOTE]
> Testées dans une simulation de Klipper, pas encore sur une vraie i7. Surveillez bien le premier essai, l’arrêt d’urgence à portée.

[Télécharger bed_corners.cfg](docs/bed_corners.cfg)

1. Dans Fluidd, envoyez le fichier à côté de `printer.cfg`.
2. Ajoutez `[include bed_corners.cfg]` vers le haut de `printer.cfg`, puis enregistrez et redémarrez.
3. Lancez `BED_START`, puis pour chaque coin : sa macro, desserrez la vis, `BED_SET`, resserrez la vis. Terminez par `BED_END`.

## Questions

**Quel écart est normal ?**

Entre le point le plus haut et le plus bas, 0,2 à 0,3 mm est très bien, et jusqu’à 0,4 mm reste correct. Ces repères viennent de la communauté, pas de Creality.

**L’auto-leveling ne suffit pas ?**

Il suit la forme du plateau pendant l’impression, mais le plateau reste penché. Si un coin est loin des autres, mieux vaut d’abord corriger l’inclinaison.

**Mes coins sont bons mais l’écart reste élevé. Pourquoi ?**

Le plateau est sans doute voilé plutôt que penché. Les vis ne déplacent que les coins : elles ne peuvent pas aplatir une bosse au milieu.

**À quelle fréquence le faire ?**

Contrôlez le mesh de temps en temps, avant une grosse impression et après avoir déplacé l’imprimante. Ne touchez aux vis que si l’écart a augmenté.

**Mon plateau est plat mais ça n’accroche toujours pas.**

Cherchez ailleurs : une plaque grasse, le Z offset, ou la température du plateau pour votre filament.

**Ça marche sur d’autres imprimantes Creality ?**

Ce guide ne concerne que la SparkX i7. Les autres modèles ont un plateau différent.

**Et la garantie ?**

Je ne sais pas ce qu’en dirait Creality. Si votre imprimante est encore sous garantie, demandez-leur d’abord.

## Vous avez essayé ?

Postez votre mesh avant et après dans les issues. Si votre machine réagit autrement, dites-le-moi, je mettrai le guide à jour.

[Partager mon résultat](https://github.com/PrintAxis/sparkx-i7-bed-leveling/issues/new?template=mesh-result.yml)

## Crédits

Guide réalisé par [PrintAxis](https://printaxis.fr), atelier d’impression 3D à Saint-Quentin (Aisne).

## Licence

Vous pouvez réutiliser le texte, les images et les vidéos en citant PrintAxis avec un lien vers cette page ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr)). Le modèle 3D des images est simplifié. Ce projet n’est pas affilié à Creality.
