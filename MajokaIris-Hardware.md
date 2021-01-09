# マジョカアイリス - ハードウェア解析まとめ


<br>


# ロット番号によるハードウェアの差

|  ロット番号  | メイン基板  |  LCD  | SDカード |
| ---- | ---- | ---- | ---- |
|  J1018B  |  Rev.2 |  緑  | 2GB | 
|  J2018B  |  Rev.2 |  緑、金  | 2GB, 4GB | 
|  J2418B  |  Rev.2 |  金  | 2GB, 4GB | 
|  J3118C  |  REV:01 |  金  | なし | 

参考
 - https://twitter.com/AjiNekomemo/status/1347855655500013570
 - https://twitter.com/zins_work_shop/status/1346990344617922561
 - https://twitter.com/komikoni/status/1346836944173469696
 - https://twitter.com/twi_kingyo/status/1346796038070308864
 - https://twitter.com/degochi/status/1347806633661906944
 - https://twitter.com/itatyoko/status/1347464568549740544
 - https://twitter.com/sgch07/status/1347810917883338752
 - https://twitter.com/Natsu_umidigi/status/1347111999788863488
 - https://twitter.com/Natsu_umidigi/status/1346788792779227139
 - https://twitter.com/keshinomi_88pro/status/1347892414380273664

<br>

## メイン基板

 2種類あり

 - Magic Wand Main Rev.2 ([Cepia LLCの製品](https://ofdragonsfairiesandwizards.com/wizard-wand/)を流用？)
 - Iris Wand Main PCB REV:01

 REV:01の方が後期型だと思われる。<br>
 Rev.2基板に比べてコストダウンが進んでいることや、REV:01のシルク印字に「Iris」と固有名詞が入っていることが理由。

 参考
 - https://twitter.com/keshinomi_88pro/status/1345996472727212032
 - https://twitter.com/takumidevices/status/1345744849052389382
 - https://twitter.com/devemin/status/1346297632176570368?s=20

## LCD

 2種類あり

 - 緑色(リジッド)
   - https://twitter.com/devemin/status/1346276698887651329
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
 - [GitHub - keshikan/Iris_LCD_sample](https://github.com/keshikan/Iris_LCD_sample) 　（[@keshinomi_88pro](https://twitter.com/keshinomi_88pro) による STM32 のテストスケッチ）


<br>











