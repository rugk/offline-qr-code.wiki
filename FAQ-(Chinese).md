## 如何將 QR 碼儲存到磁碟中？

只要用右鍵點一下 QR 碼，即可儲存成 SVG 或 PNG（圖檔）：

![滑鼠右鍵點 QR code -> Offline QR Code Generator -> 儲存 QR code as SVG…](https://raw.githubusercontent.com/rugk/offline-qr-code/master/assets/screenshots/qrSaveSvg.png)

![right click menu on QR code -> Offline QR Code Generator -> Save QR code as image…](https://raw.githubusercontent.com/rugk/offline-qr-code/master/assets/screenshots/qrSavePng.png)

## 什麼是安穩區？

安穩區（Quiet zone）是 QR 碼周圍的白色邊框。安穩區用在區分 QR 碼與周圍環境邊界，以防止任何相鄰的圖像或文字被當作 QR 碼的一部分並干擾條碼讀取。
增加安穩區可以提高 QR 碼的可讀性（可掃描性）。

這張圖以 _綠色_ 標示了安穩區：  
![Structure of a QR code, highlighting functional elements. Green part outside of QR code itself shows the "quiet zone"](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1d/QR_Code_Structure_Example_3.svg/640px-QR_Code_Structure_Example_3.svg.png)

圖片來自 [Wikipedia Commons](https://commons.wikimedia.org/wiki/File:QR_Code_Structure_Example_3.svg) 由 _Bobmath_ 以 [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.zh_TW) 提供。