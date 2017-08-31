# Android開発環境の構築

---

## 推奨環境
### OS
* Windows (10 / 8 / 7)
* Mac (macOS 10.12 Sierra / OS X 10.11 El Capitan / OS X 10.10 Yosemite)
* Ubuntu 12.04
    * この資料は初学者向けなので、Linuxを使うような上級ユーザのサポートはしません。

### ハードウェア
* ハードディスクの空き容量：2GB以上 (4GB以上を推奨)
* メモリ(RAM)：3GB以上 （8GB以上を推奨)
* 画面解像度：1280x800以上

### 備考
* 詳細は[System Requirements - Android Developers](http://developer.android.com/sdk/index.html#Requirements)を参照
* 開発用PCはMacがオススメ
    * Windowsは**ドライバ周りが面倒**なので（特にWindows 8）

---

## Windowsの32bit版/64bit版の見分け方
* デスクトップの「PC」を右クリックして「プロパティ」を選択し、以下の画面を開く
* 「システムの種類」の欄に「64 ビット オペレーティング システム」とあれば64bit版、「32 ビット オペレーティング システム」とあれば32bit版である
    * 後半部分の「x64 ベース プロセッサ」という表記は関係ない（CPUが64bit対応でもOSが32bit版である場合がある）
![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-00.png)

---

## JDK（Java Development Kit）のインストール
* **ファイルサイズが大きいため「Androidゼミ」の講義ではUSBメモリで配布します**
* [OracleのWebサイト](http://www.oracle.com/technetwork/java/javase/downloads/)からダウンロード
* JDKとJREの違いに注意
    * JDKはJavaアプリを開発するためのもの
    * JREはJavaアプリを実行するためのもの

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-01.png)
[OracleのWebサイト](http://www.oracle.com/technetwork/java/javase/downloads/)を開いて、JDKの[DOWNLOAD]ボタンをクリック。

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-02.png)
* 利用規約に同意（Accept License Agreementにチェック）して、最新バージョンをダウンロード（2017年8月現在は8u144）
    * 32ビット版Windows → Windows x86
    * 64ビット版Windows → Windows x64
    * Mac OS → Mac OS X x64
* ダウンロードしたインストーラ（Windowsならjdk-????.exe、Macならjdk-????.dmg）を開いて、JDKをインストールする
* 設定項目はデフォルトの内容で良いので、ひたすら[次へ]ボタンをクリック

---

## Android Studioのインストール
* **ファイルサイズが大きいため「Androidゼミ」の講義ではUSBメモリで配布します**
* [Android DevelopersのWebサイト](http://developer.android.com/studio/)からダウンロード

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-03.png)
* OSは自動判定されるので、[ANDROID STUDIOをダウンロード]をクリックするだけでOK

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-04.png)
* 利用規約に同意（I have read and agree with the above terms and conditionsにチェック）して、ダウンロード
* ダウンロードしたインストーラ（Windowsならandroid-studio-????.exe、Macならandroid-studio-????.dmg）を開いて、Android Studioをインストールする
* 設定項目はデフォルトの内容で良いので、ひたすら[次へ]ボタンをクリック
    * インストール先を指定する所で、パスに日本語（2バイト文字）が含まれるとトラブルの原因になるので注意
    * パスが長すぎるとトラブルの原因になるので注意(200文字を超えると危険）
    * Windows環境でユーザ名が日本語の場合は、「C:\Android」を推奨する

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-05.png)
* 途中で、上記のセキュリティ警告が表示された場合は、[アクセスを許可する]を選択
* インストール完了まで20〜30分かかる場合もあるので、[Android OSの紹介記事](./About-Android-OS)でも読みながら気長に待つ

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-06.png)
この画面が表示されたら、セットアップは完了

---

## Android端末の接続準備

* USBデバッグ機能を有効にする
    * 設定アプリ →「開発者向けオプション」→「USBデバッグ」にチェック
        * Android 4.1以降の端末で「開発者向けオプション」が見当たらない場合は、「端末情報」→「ビルド番号」を7連打する

* Android側の受け入れ準備（Android 4.2以降のみ）
    * USB接続すると「USBデバッグを許可しますか?」というダイアログが表示されるので、[OK]ボタンをタップ
    * 「常に許可する」にチェックを付けることで、次回以降はスキップが可能

* ドライバの自動インストールに失敗した場合（Windowsのみ）
    * セットアップ完了の画面で、「Configure」→「SDK Manager」を選択
    * 「SDK Tools」のタブを開いて、「Google USB Driver」にチェックを付けて[Apply]ボタンをクリック
    * インストールが完了したら、デバイスマネージャーを開く
    * Android端末の名前が表示されているのを探して右クリック
    * 「ドライバーソフトウェアの更新」
    * 「コンピュータを参照してドライバーソフトウェアを検索」
    * 以下のディレクトリを指定
    * C:¥Users¥(ユーザ名)¥AppData¥Local¥Android¥sdk¥extras¥google¥usb_driver

    * それでもドライバが見つからない旨が表示される場合は、端末メーカーが提供するドライバをインストール

---

## サンプルプログラムを動かしてみよう

* どんなプラットフォームでも、サンプルプログラムといえば「Hello World」
    * Android Studioの場合、プロジェクトを新規作成すると、画面に「Hello World」と表示するアプリが自動生成される

* ここで注目すべきポイントは以下の2点
    * プロジェクト内の各種ファイルが、どのような役割を持っているか
    * プロジェクト内の各種ファイルが、どのようにリンクしているか

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-06.png)
* プロジェクトを新規作成するには、「Start a new Android Studio project」を選択
    * 他のプロジェクトを開いている場合には、上部メニュー →「File」→「New」→「New Project」

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-07.png)
* これから作成するアプリの情報を入力する
    * Application name：アプリ名
    * Company Domain：自分（が所属する組織）が保有するドメイン名。東京大学なら"u-tokyo.ac.jp"
    * Package name：アプリを一意に特定するための識別子。Google Play上では重複が許されないので、ドメインを逆順にして含めるのが慣例
    * Project location：ソースコードの保存場所。デフォルトのままで良いが、パスに日本語（2バイト文字）が含まれたり、長すぎたりするとトラブルの原因になるので注意(200文字を超えると危険）

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-08.png)
* ターゲットとするデバイス種別、OSバージョンを指定する
    * スマホ・タブレット向けアプリなら「Phone and Tablet」
    * OSバージョンは「API 15: Android 4.0.3」以降でOK（2016年10月現在のシェア97.4%）
    * 「Help me choose」のリンクから、OSバージョン毎のシェアを確認できる

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-09.png)
* 画面構成の雛形を選択する
    * ひとまず「Empty Activity」を選択

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-10.png)
* 画面を定義するプログラムを記述するファイルの名前を指定する
    * さしあたりは、デフォルトのままでOK

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-11.png)
* Android Studioのメイン画面が起動すると、Tipsが表示される
    * 次回以降、見たくないのであれば、「Show Tips on Startup」のチェックを外してから[Close]

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-12.png)
* Android Studioのメイン画面

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-13.png)
* しばらくすると、作成したプロジェクトが読み込まれる
    * 左にディレクトリ構造、中央にソースコード、下にデバッグツールが見える

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-14.png)
* アプリを実機に送り込んで実行するには、上部メニュー →「Run」→「Run 'app'」を選択

![スクリーンショット](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-15.png)
* このダイアログで、インストール先の端末を選択する
    * もし、USBケーブルで接続した端末が表示されない場合は、セットアップがうまく行っていない

---

## サンプルプログラムのファイル構成
### 大まかなディレクトリ構造

* app
* 　　manifest
* 　　　　AndroidManifest.xml　　… **プロパティ情報**
* 　　java
* 　　　　com.example.myapp
* 　　　　　　MainActivity.java　　… **ロジックの定義**
* 　　res
* 　　　　drawable
* 　　　　　　(空)　　　　　　　…　**画像素材**
* 　　　　layout
* 　　　　　　activity_main.xml　　… **レイアウトの定義**
* 　　　　menu
* 　　　　　　menu_main.xml　　… **メニューの定義**
* 　　　　mipmap
* 　　　　　　ic_launcher.png　　… **アイコン画像**
* 　　　　values
* 　　　　　　colors.xml　　　… **色の定義**
* 　　　　　　dimens.xml　　… **寸法の定義**
* 　　　　　　strings.xml　　… **文字列の定義**
* 　　　　　　styles.xml　　… **スタイルの定義**
* Gradle Scripts
* 　　build.gradle (Module: app)　　… **パッケージ名やバージョン名の定義**

### ファイル間の参照関係（リンク）

![参照関係](https://raw.github.com/wiki/rironriron/UTdroid_Lecture/setup-relation.png)

#### AndroidManifest.xml
* ```android:name=".MainActivity"``` で、エントリーポイントを指定（MainActivity.java）
* ```android:label="@string/app_name"``` でアプリの表示名を指定（strings.xmlのapp_nameという項目）
```
<activity
    android:name=".MainActivity"
    android:label="@string/app_name"
    android:screenOrientation="portrait" >
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
```

#### MainActivity.java
* ```setContentView(R.layout.activity_main);``` で、レイアウトファイルを指定（activity_main.xml）
```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
```

#### activity_main.xml
* ```android:text="@string/hello_world"``` で、表示する文字列を指定（strings.xmlのhello_worldという項目）
```
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/hello_world" />
```

#### strings.xml
```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Sample1</string>
    <string name="hello_world">Hello Android!</string>
    <string name="menu_setting">Settings</string>
</resources>
```

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)