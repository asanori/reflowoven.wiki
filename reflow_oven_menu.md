[[スイッチサイエンス社製　リフロートースターコントローラーキット|https://www.switch-science.com/catalog/1690/]]用スケッチ



----


必要な外部ライブラリ
* m2tklib http://m2tklib.googlecode.com/
* pid lib https://github.com/br3ttb/Arduino-PID-Library

必要な追加部品
* スイッチ１つ

>  スピーカーピン（デジタル９ピン）に接続してください。

> TFTのライブラリなどが混じっていますが必要ありません。

[[こちらの方|http://masahirosuzuka.hatenablog.com/]]が作成されたソースを元にしています。

WDTのソースは[[こちらの方|http://radiopench.blog96.fc2.com/]]のものをそのまま使用しています。

追加したボタンとスタートボタンで操作を行います。
m2tklibはシリアルポートでのエミュレートをサポートしていますので、

M2tk m2(&top_el_menu, m2_es_arduino, m2_eh_2bs, m2_gh_lc);　

を以下に変更し

M2tk m2(&top_el_menu, m2_es_arduino_serial, m2_eh_4bs, m2_gh_arduino_serial);

 case COOLDOWN: のbreak直前に 

STATE = 0;を追加すれば

LCDなしでも使えると思います。容量が足りれば・・・・ですが。　