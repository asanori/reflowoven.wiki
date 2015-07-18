https://github.com/masahirosuzuka/reflowoven

こちらの方が作成されたソースを元にしています。

変更点

* ステージを小分けにした。
* 温度をＴＦＴにグラフ表示（４秒ごと）

* ＳＷ ＳＰＩなので非常に低速です。

* パラメータを弄るのに楽だからつけただけです。


作成に使用したハードウェア
コイズミ　ＫＯＳ－１０１２
http://kakaku.com/item/K0000604842/

banggoodで購入
Nano互換機
http://www.banggood.com/ATmega328P-Arduino-Compatible-Nano-V3-Improved-Version-With-USB-Cable-p-933647.html

ＳＳＲ（３．３ｖだと不安定なので５ｖ推奨らしいです）ｘ２
http://www.banggood.com/Solid-State-Relay-SSR-25DA-25A-p-946236.html

ＴＦＴ
http://www.banggood.com/1_8-Inch-128x160-SPI-Serial-TFT-LCD-Display-Module-p-969263.html

熱電対
http://akizukidenshi.com/catalog/g/gM-08218/

上記のMAX31855を使いましたが、adafruitのソースを参考に6675用にすれば以下でも大丈夫なはずです。
http://www.banggood.com/CJMCU-6675-MAX6675-K-type-Thermocouple-Sensor-Module-p-986084.html
http://www.banggood.com/100cm-Wire-Measuring-Temperature-K-type-Sensor-Probe-Tester-p-919180.html

耐熱電線
http://item.rakuten.co.jp/ik21/13051269/

ＳＳＲは殆ど発熱しない（１台につき５Ａ程度しか流れない）のでヒートシンクは必要なさそうですが（横に磁石でつけてます）
心配な方はこちらを取り付けてください。
http://www.banggood.com/Wholesale-Aluminum-Alloy-Heat-Sink-For-Solid-State-Relay-SSR-Small-Type-Heat-Dissipation-p-48066.html



