**Welcome to the micropython dev wiki!**

### What is MicroPython
[MicroPython](https://micropython.org/)由劍橋大學科學中心的物理學家Damien P. George於2013年於Kickstarter上募資建立[專案](https://www.kickstarter.com/projects/214379695/micro-python-python-for-microcontrollers)。Damien教授開發一款在ARM微處理晶片執行Python3直譯器的微控制開發板名為pyboard並且募集近9萬８千英鎊。

MicroPython的可以與一般Python盡可能相容，可以簡單將程式傳輸到微處理器上不需再經由組譯器編譯在傳入微處理器上。MicroPython當在處理器運行，使用者使用REPL(Read-Eveal-Print Loop)，可以立即執行指令與匯入微處理器檔案系統中腳本。

並且Micropyton盡可能相容我們所認知的一般的Python(所稱為CPython)，相對於當你熟悉了Micropython同時對於Python也了解也會更好。主要MicroPython將Python3程式語將精簡有效呈現於有限環境境的微算理器上，它將包含Python3的一部份標準函式庫，MicroPython除了實現了Python的部份也包含如機器之類函式模組，用於操作微處理器上底層硬體。

### Boards
[MT7697](https://docs.labs.mediatek.com/resource/mt7687-mt7697/zh_tw) for MicroPython
* 基於ARM Cortex-M4的MT7697系統單晶片時脈192MHz
* 802.11b/g/h 無線網路支援
* Bluetooth 4.2低功秏藍芽
* 352KB RAM
* 4MB外接快閃記憶體
* 提供系統重置按鈕與使用者自定義按鈕
* 提供下列周邊介面:GPIO、UART、I2C、SPI、PWM、ADC、IrDA
![mt7697 bin out](https://user-images.githubusercontent.com/47906513/73277583-5e355c80-4225-11ea-91ef-e1697071b7ed.png)

### Mu Editor
Mu是基於教學者與學習者廣泛回饋之後發開發適合初學者的簡易式編輯器，Mu也適用於任何想要使用的簡潔編輯器的使用者。

Mu是一個模式編輯器具有的模式有
* Adafruit的CircuitPython
* micro:bit的版本MicroPython
* apk-info的MicroPython
* Two-Labs的MicroPython
* PyGame Zero
* 標準Python3

![Mu Mode](https://user-images.githubusercontent.com/47906513/73280999-49a79300-422a-11ea-8b44-3628140815f8.png)

在某些的模式可以使用REPL(在連接的CircuitPython或MicroPython設備上運行，或在Python3模式下用基於Jupyter的iPython)

Mu是用PyQt5編寫，可以在Windows, MacOS, Linux和Raspberry Pi運行，我們將Blockly也與MU結合在一起便於初學者學習程式邏輯
![Mu blockly](https://user-images.githubusercontent.com/47906513/73282351-6cd34200-422c-11ea-8e2d-411b7753ac8e.png)
