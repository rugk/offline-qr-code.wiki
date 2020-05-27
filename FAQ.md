## 如何將二維條碼儲存到磁碟中？

只需按滑鼠右鍵點擊二維條碼，然後另存為 SVG 或 PNG(圖檔）即可:

![滑鼠右鍵點 QR code -> Offline QR Code Generator -> 儲存 QR code as SVG…](https://raw.githubusercontent.com/rugk/offline-qr-code/master/assets/screenshots/qrSaveSvg.png)

![right click menu on QR code -> Offline QR Code Generator -> Save QR code as image…](https://raw.githubusercontent.com/rugk/offline-qr-code/master/assets/screenshots/qrSavePng.png)

## 什麼是 quiet zone?

"quiet zone" 是二維條碼周圍的白色邊框（又稱安靜區）。  quiet zone 用在區分二維條碼與周圍環境邊界，以防止任何相鄰的圖像或文字被視為二維條碼的一部分並干擾條碼讀取。
增加白色邊框可以改善一些條碼讀取器（或程式）的 "可讀性" 與"可掃描性" 。

這張圖顯示了 _green_ 中的白色邊框
![Structure of a QR code, highlighting functional elements. Green part outside of QR code itself shows the "quiet zone"](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1d/QR_Code_Structure_Example_3.svg/640px-QR_Code_Structure_Example_3.svg.png)

Image from [Wikipedia Commons](https://commons.wikimedia.org/wiki/File:QR_Code_Structure_Example_3.svg) by _Bobmath_ [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.en).