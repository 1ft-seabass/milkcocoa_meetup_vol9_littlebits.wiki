こんにちは、ワンフットシーバスの田中正吾です。

前回は下記の記事で、電子回路を学べるオープンソースライブラリーlittleBitsのlittleBitsのArduinoモジュールがどんな雰囲気かをお伝えしました。
 
<a href="http://liginc.co.jp/235644" title="第1回 littleBitsのArduinoモジュールで簡単にプログラミングをはじめてみよう | littleBitsではじめるArduino" target="_blank">第1回 littleBitsのArduinoモジュールで簡単にプログラミングをはじめてみよう | littleBitsではじめるArduino</a>

第2回目となる今回は、Arduinoプログラミングを書き込んでみる流れをお伝えします。前半ではWindowsでの使い方を説明し、後半ではMacでの使い方を説明しています。

# Windowsの場合

## まずインストール

<a href="https://www.arduino.cc/" title="Arduino - Home" target="_blank">Arduino - Home</a>にアクセスし、ダウンロードページよりオレンジの矢印のWindows Installerをクリックします。

![image_20160302_213354_16.png (152.3 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/3e24ba9a-3a53-48f6-a2fc-b24734d30eda.png)

Support the Arduino Softwareのページで寄付をしつつダウンロードする方はCONTRIBUTE & DOWNLOADをクリックします。すぐダウンロードする場合はJUST DOWNLOADをクリックします。

![image_20160302_212958_11.png (69.8 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/234b1908-b725-4deb-8e6a-8b47c80005a8.png)

このようなファイルがダウンロードされました。ダブルクリックしてインストールします。（執筆時点のバージョンは1.6.7）

![image_20160229_143434_3.png (5.5 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/23f2a67a-baed-461d-91e7-41677b702ee0.png)

フローを進んでいきます。

![image_20160229_143438_5.png (26.4 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/a4f840ce-52d6-4231-b747-85a44541bc0f.png)

インストールされるものは、デフォルトの通り全てチェックつけてる状態でインストールしましょう。

![image_20160229_143441_6.png (12.8 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/7db45c55-6e7b-41b4-b0bf-ec6fc59f18ec.png)

インストール先デフォルトで。

![image_20160229_143443_7.png (18.5 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/f3e1c0d5-2b34-4bb4-bd0c-c2df92420ff7.png)

インストールが開始されます。

![image_20160229_143446_8.png (13.2 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/86e6132a-af5c-476d-8bb4-d60650426bb6.png)

途中ArduinoとやりとりするUSBドライバを入れるか聞かれるのでこちらもインストールします。

![image_20160229_143448_9.png (23.8 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/3b15b716-49f7-4ee2-ad0b-274bccb0b3c0.png)

完了しました。

![image_20160229_143450_10.png (11.7 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/7177b677-6ffb-4e5a-9d82-95f4f0f7b3b5.png)

無事インストールされました！

![image_20160229_143452_11.png (17.9 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/a490ec8b-8648-43a0-8c37-4dd0c2803155.png)

##  littleBitsをつなぐ

今回は<a href="http://jp.littlebits.com/kits/arduino-coding-kit/" title="ARDUINO CODING KIT 製品情報 - littleBits" target="_blank">ARDUINO CODING KIT</a>を購入した前提で進めます。

まず、POWERモジュール（9V電源）をつなぎます。

![image_20160229_145645_17.jpg (249.5 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/b0dda0b0-094d-4598-942f-76b17509bd45.jpg)

接続時に赤いランプがついていない場合は電源がOFFになっているので、

![image_20160229_145647_18.jpg (244.4 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/bb7676ee-0225-4cb8-ae26-cf1d64fb5f24.jpg)

ONにします。赤いランプが点灯します。

![image_20160229_145649_19.jpg (232.5 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/83be27d2-9690-4dfe-bdc9-6275e2e17a5e.jpg)

以下のようにArduinoモジュール、バーグラフモジュールをつなぎます。

![image_20160229_145652_20.jpg (268.3 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/8c27bf01-38a9-4922-91dc-18ea953a9007.jpg)

これで準備完了です。

##  littleBitsのArduinoモジュールを認識して確認

![image_20160302_214920_20.png (4.6 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/791584aa-514a-4dd0-95ed-2bc072f4ea52.png)

さて、接続できたらArduinoソフトウェアを起動します。

![image_20160229_150551_23.png (17.5 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/914fe642-2cce-49bd-8745-38390528a370.png)

ツール＞マイコンボードから「Arduino Leonardo」を選択します。

![image_20160302_215913_34.png (37.6 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/5d3f8a2f-bcad-47d2-9947-4f6d03747fe6.png)

つづいて、Arduinoモジュールをつなぐ前に、ツール＞シリアルポートの欄を確認しておきます。（今回はUSBにArduino IDEが認識できるデバイスがなかったので非アクティブできなくなっています。）

![image_20160302_214933_22.png (24.9 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/a818a44e-e2c0-4835-9800-95eb3eaaaa45.png)

接続されているArduinoモジュールを認識させます。ArduinoモジュールについてくるUSBケーブルを用意します。

![image_20160229_145656_21.jpg (395.7 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/3c7a5b55-5c6a-4148-8ba3-17485b99d6af.jpg)

PC側のUSBポートに対してArduinoモジュールのUSB口とをつなぎます。

![image_20160229_145657_22.jpg (330.7 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/61942655-732e-45bc-bf1f-aa6c0da50622.jpg)

先ほどのツール＞シリアルポートの欄をもう一度見て、今回増えたCOMポートで(Arduino Leonardo)と書かれているポートを選択しましょう。今回はCOM5ですね。

![image_20160302_215049_23.png (28.2 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/aa7bd0b8-6b86-431a-8bfe-73dc78f76586.png)

これでArduinoの認識は完了です。

## プログラムを書き込んでみる

さて、いよいよプログラムを書き込んでみましょう。

<a href="http://liginc.co.jp/235644" title="第1回 littleBitsのArduinoモジュールで簡単にプログラミングをはじめてみよう | littleBitsではじめるArduino" target="_blank">第1回 littleBitsのArduinoモジュールで簡単にプログラミングをはじめてみよう | littleBitsではじめるArduino</a>で使っていたソースをコピーアンドペーストします。

```
void setup() {
  pinMode(5, OUTPUT);
}
 
void loop() {
  digitalWrite(5, HIGH);
  delay(1000);
  digitalWrite(5, LOW);
  delay(1000);
}
```

![image_20160229_150652_24.png (17.7 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/4b04923d-eac2-4306-81d5-a68bc72490ac.png)
　↓
![image_20160229_150655_25.png (18.0 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/06342545-d7bf-44d6-bc67-a9255f5db233.png)

## 検証をします

マイコンボードに書き込む前に検証をします。以下のように検証ボタンを押して、

![image_20160302_220414_35.png (10.9 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/d0809597-0701-4e0c-a8bb-cb6211b8d1e2.png)

ここまで未保存の場合は一旦保存場所を聞かれるので指定します。保存しないとエラーになるのでちゃんと保存します。

![image_20160302_220741_40.png (34.0 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/904e7d46-5361-4cd2-8ded-f7d7910bd27c.png)

問題なければコンパイルが完了します。

![image_20160302_220421_36.png (23.4 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/acd1ae34-8bf9-48f1-a654-905140168054.png)

## いよいよArduinoモジュールに書き込みます

マイコンボードに書き込むボタンを押します。

![image_20160302_220426_37.png (10.7 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/d6f9c26a-e096-44dc-bd45-81a181ad2fe0.png)

しばらくすると無事書き込まれます。

![image_20160302_220446_38.png (23.6 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/79fd4763-c28a-4d84-9504-7d33aaa0236a.png)

USBをつなげた状態で確認をします。

![image_20160302_221257_42.jpg (176.3 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/9f29dd72-e7b0-4f8e-ad0a-098b293739f7.jpg)

無事、5秒ごとに点灯しました。

![image_20160302_221256_41.jpg (176.6 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/cb89bb94-62d7-486a-b4c0-0cc373f6d4d6.jpg)

## Windowsの場合、書き込み中エラーが起きる場合がある

以下のようにWindowsの場合、USBポートが書き込み中にはずれてしまって、エラーが起きる場合があります。そのときは落ち着いて再度ポートなどを確認して書き込み直しましょう。

![image_20160229_152608_51.png (24.7 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/7b35fa78-8938-46f3-b5b1-b675bace60a4.png)

# Macの場合

<a href="https://www.arduino.cc/" title="Arduino - Home" target="_blank">Arduino - Home</a>にアクセスし、ダウンロードページよりオレンジの矢印のMac OS Xをクリックします。

![image_20160302_213406_17.png (152.4 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/2dc38d61-d8fa-4b4c-be5e-5dce50202413.png)

Support the Arduino Softwareのページで寄付をしつつダウンロードする方はCONTRIBUTE & DOWNLOADをクリックします。すぐダウンロードする場合はJUST DOWNLOADをクリックします。

![image_20160302_212958_11.png (69.8 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/234b1908-b725-4deb-8e6a-8b47c80005a8.png)

ダウンロードしました。

![image_20160302_011629_2.png (28.5 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/f6fdcf6c-c9c0-4268-bb5f-dbe8213b3404.png)

##  littleBitsをつなぐ

今回は<a href="http://jp.littlebits.com/kits/arduino-coding-kit/" title="ARDUINO CODING KIT 製品情報 - littleBits" target="_blank">ARDUINO CODING KIT</a>を購入した前提で進めます。

まず、POWERモジュール（9V電源）をつなぎます。

![image_20160229_145645_17.jpg (249.5 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/b0dda0b0-094d-4598-942f-76b17509bd45.jpg)

接続時に赤いランプがついていない場合は電源がOFFになっているので、

![image_20160229_145647_18.jpg (244.4 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/bb7676ee-0225-4cb8-ae26-cf1d64fb5f24.jpg)

ONにします。赤いランプが点灯します。

![image_20160229_145649_19.jpg (232.5 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/83be27d2-9690-4dfe-bdc9-6275e2e17a5e.jpg)

以下のようにArduinoモジュール、バーグラフモジュールをつなぎます。

![image_20160229_145652_20.jpg (268.3 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/8c27bf01-38a9-4922-91dc-18ea953a9007.jpg)

これで準備完了です。

##  littleBitsのArduinoモジュールを認識して確認

さきほどダウンロードしたものをダブルクリックして起動します。

![image_20160302_011629_2.png (28.5 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/f6fdcf6c-c9c0-4268-bb5f-dbe8213b3404.png)

ツール＞マイコンボードから「Arduino Leonardo」を選択します。

![image_20160302_211628_5.png (244.8 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/e3636f25-db5b-491f-8886-916bc4012616.png)

Arduinoを接続をつなぐ前にツール＞シリアルポートを確認しておきます。

![image_20160302_211637_6.png (127.2 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/f5413bd3-e099-43b5-9de2-1e86968b55af.png)

ArduinoモジュールについてくるUSBケーブルを用意します。

![image_20160229_145656_21.jpg (395.7 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/02/29/8131/3c7a5b55-5c6a-4148-8ba3-17485b99d6af.jpg)

Mac側のUSBポートに対してArduinoモジュールのUSB口とをつなぎます。

![image_20160302_212657_10.jpg (147.1 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/b62df6ec-5eee-4583-92f8-18fedfd827db.jpg)

ツール＞シリアルポートから(Arduino Leonardo)と書かれているポートを選択しましょう。今回は /dev/cu.usbmodem1441(Arduno Leonardo)になりました。

![image_20160302_211646_7.png (165.2 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/ae4c0e3d-6bd2-4370-b961-53f40034fbeb.png)

# プログラムを書き込んでみる

さて、いよいよプログラムを書き込んでみましょう。

<a href="http://liginc.co.jp/235644" title="第1回 littleBitsのArduinoモジュールで簡単にプログラミングをはじめてみよう | littleBitsではじめるArduino" target="_blank">第1回 littleBitsのArduinoモジュールで簡単にプログラミングをはじめてみよう | littleBitsではじめるArduino</a>で使っていたソースをコピーアンドペーストします。

```
void setup() {
  pinMode(5, OUTPUT);
}
 
void loop() {
  digitalWrite(5, HIGH);
  delay(1000);
  digitalWrite(5, LOW);
  delay(1000);
}
```

![image_20160302_223819_59.png (59.6 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/61a1f30f-65dd-4840-a244-7c4a6db987a6.png)
　↓
![image_20160302_222426_51.png (95.1 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/040ad8d2-68fb-4f76-ae80-1a012e57ad99.png)

## 検証をします

マイコンボードに書き込む前に検証をします。以下のように検証ボタンを押して、

![image_20160302_222446_52.png (69.7 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/956d71d3-4969-4702-904e-adabd6b319a3.png)

ここまで未保存の場合は一旦保存場所を聞かれるので指定します。保存しないとエラーになるのでちゃんと保存します。

![image_20160302_222455_53.png (148.1 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/d5e57621-3e74-4fbd-88db-7f6ec29b9492.png)

問題なければコンパイルが完了します。

![image_20160302_223927_60.png (120.1 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/35e6938c-6d77-4a52-9ecf-99547debe78f.png)

## いよいよArduinoモジュールに書き込みます

マイコンボードに書き込むボタンを押します。

![image_20160302_223145_57.png (51.8 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/ee8379d5-9ed3-47de-8783-cf8a3bff0a8a.png)

しばらくすると無事書き込まれます。

![image_20160302_222727_55.png (117.2 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/130f1579-3ede-4727-afc4-a6392444f505.png)

USBをつなげた状態で確認します。無事、5秒ごとに点灯しました！

![image_20160302_221300_43.jpg (112.4 kB)](https://img.esa.io/uploads/production/attachments/3062/2016/03/02/8131/e6793e17-521e-4426-b206-fe9580b66f63.jpg)

# おわりに

いかがでしたでしょうか。

あとはArduinoプログラムで出力のタイミング（delay）を調整したりしてみましょう。

次回はボタンを押した時の状態を受け取る「入力」についてお伝えします。
