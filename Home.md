IoT初心者向けハンズオン！ Milkcocoa Meetup vol.9

# 事前におねがいしたいこと

* ノートPC必須です
    * Windows
        * Windows8 以上
        * （Windows7機はserialportライブラリがうまく入らないかも）
    * Mac
* Milkcocoaアカウント作成お願いします
    * <a href="https://mlkcca.com/" title="Milkcocoa | リアルタイムアプリ・IoTやるならMilkcocoa" target="_blank">Milkcocoa</a> からアカウント作成お願いします。
    * 当日接続してみるのでアプリをひとつ作っていただけたら。
        * 参考：<a href="https://mlkcca.com/tutorial/page2.html" title="Tutorial | Milkcocoa" target="_blank">Tutorial | Milkcocoa 「Milkcocoaを使う準備をする」</a>
* 事前にインストールお願いします
    * <a href="https://nodejs.org/en/" title="Node.js" target="_blank">Node.js</a>(v4.0)
    * <a href="https://www.arduino.cc/en/Main/Software" title="Arduino - Software" target="_blank">Arduino - Software</a>(最新1.6.8 or 1.6.7)
* 当日時間取りますが、できれば以下教材ソースもダウンロードお願いします。
    * 教材ソースはダウンロード場所はデスクトップで
    * 教材ソースはGithubよりzipダウンロードでOK
    * ダウンロード先：<a href="https://github.com/1ft-seabass/milkcocoa_meetup_vol9_littlebits" title="1ft-seabass/milkcocoa_meetup_vol9_littlebits: milkcocoa_meetup_vol9_littlebits" target="_blank">1ft-seabass/milkcocoa_meetup_vol9_littlebits: milkcocoa_meetup_vol9_littlebits</a>

# はじめるとき

* ノートPCがある
* ノートPCがネットワークにつながっている
    * 現場で当日のWifi情報お知らせします
* 「事前におねがいしたいこと」が終わっている
    * Milkcocoaアカウント作成済み
    * Milkcocoaアプリを1つ作成済み
    * NodeJS・Arduino IDEインストール済み
    * 教材ソースもダウンロード済み
        * 教材ソースはダウンロード場所はデスクトップで
        * 教材ソースはGithubよりzipダウンロードでOK

# ハンズオン時間割 19:40 - 21:15 (1h 35min)

* 19:40 - 19:45 (5min)
    * ハンズオンの流れ説明
* 19:45 - 19:55 (10min)
    * littleBitsであそんでみる。
* 19:55 - 20:15 (20min)
    * 参加者PCでArduinoモジュールとlittleBitsであそんでみる。
* 20:15 - 20:45 (30min)
    * 参加者PCでNodeJS(serial-port)でMilkcocoaを連携してみる。
* 20:45 - 21:10 (30min)
    * Milkcocoaに（Heroku経由で）IFTTTとやりとりしてみる。
* 21:10 - 21:15 (5min)
    * まとめ

# 0.ハンズオンの流れ説明

```19:40 - 19:45 (5min)```

* 流れ説明
* 購入？
* 今回の教材ソースダウンロードして準備
    * ダウンロード場所はデスクトップで
    * zipダウンロードでOK
    * <a href="https://github.com/1ft-seabass/milkcocoa_meetup_vol9_littlebits" title="1ft-seabass/milkcocoa_meetup_vol9_littlebits: milkcocoa_meetup_vol9_littlebits" target="_blank">1ft-seabass/milkcocoa_meetup_vol9_littlebits: milkcocoa_meetup_vol9_littlebits</a>
* ターミナル起動
    * フォルダまで移動
    * node -v
    * npm -v

# 1.littleBitsであそんでみる。

```19:45 - 19:55 (10min)```

* やること説明
* ARDUINO CODING KITを開けてみる
* つなげてみる
    * USBPOWER + BUTTON + BARGRAPH
    * ![image_20160323_161158_1.png](https://qiita-image-store.s3.amazonaws.com/0/56170/c74f28a5-b777-8d52-162e-998da5e9a0e1.png)
    * ![image_20160323_161158_2.png](https://qiita-image-store.s3.amazonaws.com/0/56170/ebda35d3-2c1d-b62c-f5c7-29f7433ab5d8.png)
* パーツ説明もろもろ
* つなぎ替えて遊んであそんでみる

# 2.参加者PCでArduinoモジュールとlittleBitsであそんでみる。

```19:55 - 20:15 (20min)```

![image_20160323_161158_4.png](https://qiita-image-store.s3.amazonaws.com/0/56170/25abcbe5-9d77-96ba-50a5-1af34efca785.png)

* やること説明
* 以下ページを参考に流れ確認
    * <a href="https://github.com/1ft-seabass/milkcocoa_meetup_vol9_littlebits/wiki/LittleBitsArduinoModuleInstall" title="LittleBitsArduinoModuleInstall · 1ft-seabass/milkcocoa_meetup_vol9_littlebits Wiki" target="_blank">Arduinoモジュールへのコード反映の仕方</a>
    * ![LittleBitsArduinoModuleInstall · 1ft-seabass/milkcocoa_meetup_vol9_littlebits Wiki](https://camo.githubusercontent.com/847ced15b94174bd390176f0fc58072faba395eb/68747470733a2f2f696d672e6573612e696f2f75706c6f6164732f70726f64756374696f6e2f6174746163686d656e74732f333036322f323031362f30332f30322f383133312f37393135383461612d353134612d346464302d393565642d3262633037326634656135322e706e67)
* littleBitsをつなぐ
    * ![image_20160323_161158_3.png](https://qiita-image-store.s3.amazonaws.com/0/56170/72faf728-ce7f-3822-5589-ecce1241c817.png)
* littleBitsのArduinoモジュールを認識して確認
* プログラムを書き込んでみる
    * ダウンロードソースSimpleBlinkを使います
        * arduino/SimpleBlink/SimpleBlink.inoをオープン
* 検証をします
* いよいよArduinoモジュールに書き込みます
* うまくいくはず
    * 点滅します

# 3.参加者PCでNodeJS(serial-port)でMilkcocoaを連携してみる。

```20:15 - 20:45 (30min)```

* やること説明
* ダウンロードソースMilkcocoaMeetupVol9LittleBitsをArduinoモジュールに書き込む
    * arduino/MilkcocoaMeetupVol9LittleBits/MilkcocoaMeetupVol9LittleBits.ino
    * シリアルモニタで動作確認
* NodeJS起動確認
    * ターミナル起動
    * ダウンロードしたフォルダに移動
    * pwdで現在位置確認
* npmインストール
    * npm install
    * （Windows7機はserialportライブラリがうまく入らないかも）
* サンプル起動して試す
    * serialport.js起動
        * ```node serialport.js```
* うまくいくはず
    * カチカチとボタンを押すとターミナルが反応するはず
* いよいよMilkcocoaに接続
    * Milkcocoaのアプリ取得
    * MILKCOCOA_APP_IDを編集
    * index.js起動
        * ```node index.js```
* うまくいくはず
    * カチカチとボタンを押すとMilkcocoaに記録されるはず

# 4.Milkcocoaに（Heroku経由で）IFTTTとやりとりしてみる。

```20:45 - 21:10 (25min)```

* やること説明
    * IFTTTの話
    * 今回のしくみ
* 私のMilkcocoaサーバーに振り向ける
   * APP ID:（当日お伝えします）
* デモ

# 5.まとめ(5min)

* まとめ

# 復習記事

* littleBits Arduinoモジュールの使い方
    * 近々、LIG DevRel記事に載ります
* <a href="http://www.1ft-seabass.jp/memo/2015/09/04/littlebits-arduino-module-my-rule/" title="そろそろlittleBits Arduinoモジュール使用時のルールを決めて使いやすくしておくメモ – 1ft-seabass.jp.MEMO" target="_blank">そろそろlittleBits Arduinoモジュール使用時のルールを決めて使いやすくしておくメモ – 1ft-seabass.jp.MEMO</a>
* <a href="http://www.1ft-seabass.jp/memo/2015/09/05/littlebits-arduino-node-serialport/" title="入出力を整えたlittleBits ArduinoモジュールとNodeJS(node-serialport)で連携するメモ – 1ft-seabass.jp.MEMO" target="_blank">入出力を整えたlittleBits ArduinoモジュールとNodeJS(node-serialport)で連携するメモ – 1ft-seabass.jp.MEMO</a>