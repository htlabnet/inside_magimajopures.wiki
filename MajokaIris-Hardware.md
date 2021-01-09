# マジョカアイリス - ハードウェア解析まとめ


<br>


# ロット番号によるハードウェアの差

 - https://twitter.com/Kin_iro_MK/status/1346765161068068864

<br>

## メイン基板

 2種類あり

 - Magic Wand Main Rev.2
   - https://twitter.com/keshinomi_88pro/status/1345996472727212032
 - Iris Wand Main PCB REV:01
   - https://twitter.com/takumidevices/status/1345744849052389382

## LCD

 2種類あり

 - 緑色(リジッド)
 - 金色(フレキ)
   - https://twitter.com/Kin_iro_MK/status/1346784098073755648





<br>

# 基板外見


## 基板単体写真

 - https://github.com/kingyoPiyo/TFT_Test_48x640/tree/main/doc/PWB



<br>

# 640x48 LCD パーツ詳細

| | |
----|----
| 型番 |  |
| 解像度 | 640 x 48 （内部では 320 x 96）→ [詳細](https://twitter.com/lovyan03/status/1346736246144393216) |




<br>

## ピン配置

| LCDピン番号 | ピン名 | 概要 |
----|----|----
| 1 | GND | |
| 2 | RST | |
| 3 | GND | |
| 4 | D0 | |
| 5 | D1 | |
| 6 | D2 | |
| 7 | D3 | |
| 8 | D4 | |
| 9 | D5 | |
|10 | D6 | |
|11 | D7 | |
|12 | GND | |
|13 | RD | |
|14 | WR | |
|15 | CS | |
|16 | DC | |
|17 | TE | |
|18 | VDD | |
|19 | VDDIO | |
|20 | LED+ | |
|21 | LED- | |
|22 | GND | |

似たLCDパネルを元にした推測値です。


<br>

## 動作テスト用コード

 - [GitHub - htlabnet/inside_magimajopures](https://github.com/htlabnet/inside_magimajopures)　（[@pcjpnet](https://twitter.com/pcjpnet) による ESP32 のテストスケッチ）
 - [GitHub - kingyoPiyo/TFT_Test_48x640](https://github.com/kingyoPiyo/TFT_Test_48x640) 　（[@twi_kingyo](https://twitter.com/twi_kingyo) による Arduino Nano のテストスケッチ）


<br>











