## Comment sauvegarder un QR-Code ?

Fais simplement un clic droit sur le QR-Code et enregistre-le sous SVG ou PNG ("image"):

![clic droit sur le QR-Code -> Enregistrer QR code sous SVG…](https://raw.githubusercontent.com/rugk/offline-qr-code/master/assets/screenshots/qrSaveSvg.png)

Dans cet exemple on crée une image au format SVG.

Si tu génères ton QR-Code en tant que canevas ("canvas"), tu peux l'enregistrer de la même manière qu'une image PNG.

![clic droit sur le QR-Code -> Enregistrer QR code sous image…](https://raw.githubusercontent.com/rugk/offline-qr-code/master/assets/screenshots/qrSavePng.png)

## Qu'est-ce qu'une Zone de Bordure ?

Une "zone de bordure" ("quiet zone") est une bordure blanche autour du QR-Code. La zone de bordure est utilisée pour créer un tampon entre le QR-Code et les éléments autour de lui, pour éviter qu'une image ou un texte adjacent soit interprété comme une partie du QR-Code et interférer avec la lecture du QR-Code.
L'augmenter peut améliorer la lisibilité d'un QR-Code pour certains lecteurs de QR-Codes.

Cette image montre la zone de bordure en _vert_:   
![Structure d'un QR-Code, mettant en avant certains éléments. La zone verte en dehors du QR-Code lui-même montre la "zone de bordure"](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1d/QR_Code_Structure_Example_3.svg/640px-QR_Code_Structure_Example_3.svg.png)

Image de [Wikipedia Commons](https://commons.wikimedia.org/wiki/File:QR_Code_Structure_Example_3.svg) par _Bobmath_ [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.en).