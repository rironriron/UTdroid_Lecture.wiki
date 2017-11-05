# 「Androidゼミ」講義資料

## 座学

##### Androidとは
* [資料](https://github.com/rironriron/UTdroid_Lecture/wiki/About-Android-OS)

##### 環境構築
* [資料](https://github.com/rironriron/UTdroid_Lecture/wiki/Setup-for-Android-Dev.)
* [Android Studio 3.0へのアップデート](https://github.com/rironriron/UTdroid_Lecture/wiki/Update)（2017年10月28日追記）

##### ADBコマンド
* [資料](https://github.com/rironriron/UTdroid_Lecture/wiki/ADB-Command)

##### Android Studioのショートカットキー
* [資料](https://github.com/rironriron/UTdroid_Lecture/wiki/Android-Studio-Shortcut-Key)

##### 画面レイアウトの基礎
* [資料](https://github.com/rironriron/UTdroid_Lecture/wiki/Screen-Layout)

##### ロジックの基礎
* [資料](https://github.com/rironriron/UTdroid_Lecture/wiki/Logic)

## 実習
* サンプルコードをダウンロードしてAndroid Studioにインポートする際は、ダウンロード先のパスの長さに注意
    * プロジェクト内部を含めてパスが256文字を超えるとビルドエラーになる場合がある

##### 画面UI
* [サンプルコード](https://github.com/rironriron/UTdroid_UI)
* [資料](https://github.com/rironriron/UTdroid_UI/wiki)

##### センサー
* [サンプルコード](https://github.com/rironriron/UTdroid_Sensor)
* [資料](https://github.com/rironriron/UTdroid_Sensor/wiki)

##### HTTP通信
* [サンプルコード](https://github.com/rironriron/UTdroid_HTTP)
* [資料](https://github.com/rironriron/UTdroid_HTTP/wiki)

##### マルチスレッド処理
* [サンプルコード](https://github.com/rironriron/UTdroid_MultiThread)
* [資料](https://github.com/rironriron/UTdroid_MultiThread/wiki)

##### チャットアプリ
* [サンプルコード](https://github.com/rironriron/UTdroid_ChatApp)
* [資料](https://github.com/rironriron/UTdroid_ChatApp/wiki)

##### ファイルI/O
* [サンプルコード](https://github.com/rironriron/UTdroid_FileIO)
* [資料](https://github.com/rironriron/UTdroid_FileIO/wiki)

##### マルチメディア
* [サンプルコード](https://github.com/rironriron/UTdroid_Multimedia)
* [資料](https://github.com/rironriron/UTdroid_Multimedia/wiki)

##### カメラ
* [サンプルコード](https://github.com/rironriron/UTdroid_Camera)
* [資料](https://github.com/rironriron/UTdroid_Camera/wiki)

##### Intent
* [サンプルコード](https://github.com/rironriron/UTdroid_Intent)
* [資料](https://github.com/rironriron/UTdroid_Intent/wiki)

##### Googleマップと位置情報
* [サンプルコード](https://github.com/rironriron/UTdroid_GoogleMaps)
* [資料](https://github.com/rironriron/UTdroid_GoogleMaps/wiki)

---

## 成果発表会（2018/01/10）
#### ルール
* 冬休みを利用してAndroidアプリを1つ作っておくこと
    * 自前のオリジナルなソースコードを書くのがベスト
    * 本やWebサイトからソースコードを借用しても良いが、引用元を明示すること
        * 引用元の明示なくソースコードを借用した場合は、単位を認めない場合がある（著作権の問題があるため）
    * 借用するソースコードは、複数を組み合わせることが望ましい
        * 単一のコードを丸ごとコピペしても勉強にならないため
* 各自が制作したアプリについて、スライドで発表すること
    * スライドは、アプリの機能紹介だけでなく、工夫した点や苦労した点を含めること
    * 複数人で制作した場合は、誰がどの部分を担当したかを、明示すること
    * 発表時間は5分を目安に、上限を10分とする
* 参加者全員で投票を行い、優勝者には景品を進呈する
* どうしても発表会に参加できない人は、発表会前日までにソースコードとスライドを提出すること
    * メールの宛先は、android2017@akg.t.u-tokyo.ac.jp
    * 教務課への成績提出の都合上、事後提出は認めない場合がある

#### ネタ
* おみくじアプリ
    * 今日の運勢をランダムに表示
    * 結果を日替わり／ユーザ別にするには？
* 数独（ナンプレ）の解答作成アプリ
    * 理詰めで解ける問題は簡単
    * 仮定を置く必要があるものに対処できると非常に良い
* Googleマップで宝探し
    * 元ネタ：[2014年のGoogleのエイプリルフール](http://weekly.ascii.jp/elem/000/000/211/211228/)
    * ヒント：Marker、onClickListener
* 友達と現在地を共有するアプリ
    * 元ネタ:[Google Mapsの新機能](http://juggly.cn/archives/211973.html)
    * ヒント：Marker、Chatアプリのサンプルコード
* Twitterクライアント
    * 機能がたくさんあるが、全てを実装する必要はない
    * ヒント：twitter4j、ListView

#### 景品
* 成績上位3名に下記から1点をプレゼント
    * Googleロゴ入りのノート
    * [コクヨ CamiApp](http://www.kokuyo-st.co.jp/stationery/camiapp/)のメモ帳
    * 3in1タッチペン（ペンライト、ボールペン内蔵）
    * [ぴか〜るケーブル](http://weekly.ascii.jp/elem/000/000/190/190544/)（週刊アスキー）
    * [5in1超スマホアダプター](http://weekly.ascii.jp/elem/000/000/266/266179/)（週刊アスキー）

#### 提出物の取り扱い
* 提出されたソースコードやスライド資料は、本講義の成績評価のみに使用します。
* ソースコードやスライド資料の著作権／利用権は、提出後も受講者の方に残ります。
* Webサイトや書籍からソースコードを借用した場合は、借用元の著作権やライセンス規定に注意して下さい。

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)