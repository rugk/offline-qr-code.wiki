## How to save the QR code on disk?

Just right-click on the QR code and save it:

![right click menu on QR code -> Save QR code](https://raw.githubusercontent.com/rugk/offline-qr-code/master/assets/screenshots/qrSaveSvg.png)

In this exampple it will create an SVG image.

If you generate your QR code as a canvas, you can save it in a similar way as a PNG image.

![right click menu on QR code -> Save Image As…](https://raw.githubusercontent.com/rugk/offline-qr-code/master/assets/screenshots/qrSaveOld%E2%80%93Canvas.png)

## What is a Quiet Zone?

A "quiet zone" is the white border around the QR code. The quiet zone is used to buffer the code from its surroundings to prevent any adjacent images or text from being interpreted as part of the code image itself and interfering with the scanning of the code.
Increasing it can improve the readability/"scannability" of a QR code for some QR code readers.

This image shows the quiet zone in _green_:   
![Structure of a QR code, highlighting functional elements. Green part outside of QR code itself shows the "quiet zone"](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1d/QR_Code_Structure_Example_3.svg/640px-QR_Code_Structure_Example_3.svg.png)

Image from [Wikipedia Commons](https://commons.wikimedia.org/wiki/File:QR_Code_Structure_Example_3.svg) by _Bobmath_ [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.en).