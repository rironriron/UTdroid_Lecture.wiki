# 画面レイアウトの基礎

### 画面の向き

##### アプリを作成する時点で画面の向きが決まっている場合
* AndroidManifest.xml内でメタ情報として定義する
* activityタグ内でscreenOrientationを指定
    * 縦：portrait
    * 横：landscape
```
<activity
    android:name=".MainActivity"
    android:label="@string/app_name"
    android:launchMode="singleInstance"
    android:screenOrientation="portrait" >
```

##### 状況に応じて臨機応変に画面の向きを変えたい場合
* Javaのソースコード内で、必要な時に命令する
* onCreateメソッド内でsetRequestedOrientationを実行
    * 縦：ActivityInfo.SCREEN_ORIENTATION_PORTRAIT
    * 横：ActivityInfo.SCREEN_ORIENTATION_LANDSCAPE
    * 不定：ActivityInfo.SCREEN_ORIENTATION_UNSPECIFIED
```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_LANDSCAPE);
}
```

### レイアウトの構成
* LinearLayoutとFrameLayoutの入れ子構造で、ほぼ全てのレイアウトを記述可能

* LinearLayout
    * Androidの標準的なレイアウト
    * 上(左)から順にViewを詰めていく
    * 縦･横の向きを指定できる

<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-linearlayout01.png" width="200px">
<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-linearlayout02.png" width="200px">
<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-linearlayout03.png" width="200px">

* FrameLayout
    * 複数のViewを重ねて配置するレイアウト
    * 画面右下の丸いボタンはFrameLayoutで配置されている

<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-framelayout01.png" width="200px" align="top">
<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-framelayout02.png" width="240px">

* RelativeLayout
    * 各Viewの相対位置を指定するレイアウト
    * GUIでレイアウト作成する時は手軽に使いやすい
    * CUIでレイアウト作成する時はメンテナンス性が低く使いにくい

### View（画面要素）の配置に関するプロパティ

* layout_height, layout_width
    * 意味：Viewの高さと幅
    * match_parent（親要素に合わせる）、wrap_content（コンテンツの大きさに合わせる）、ピクセル数で指定、の3通り
    * ピクセルでの指定は、後述する"dp"単位で行う

<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-layout-attr01.png" width="256px">

* layout_weight
    * 意味：親要素の余白を兄弟要素で分け合う際の配分比
    * 数値で指定する（デフォルト値は0）
    * layout_weightを指定する際は、layout_height（layout_width）を0dpにすることが多い

<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-layout-attr02.png" width="256px">

* layout_margin
    * 意味：Viewの外側につく余白（隣り合うViewとの間の距離）
    * 上下左右で個別に値を指定することも可能（layout_marginLeft、layout_marginTop、layout_marginRight、layout_marginBottom）

* padding
    * 意味：Viewの内側につく余白（Viewの境界とコンテンツの間の距離）
    * 上下左右で個別に値を指定することも可能（paddingLeft、paddingTop、paddingRight、paddingBottom）

<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-layout-attr03.png" width="256px">

* gravity
    * 意味：Viewの中のコンテンツの配置
    * 定数で指定する（center、top、left、right、bottom、center_horizontal、center_verticalなど）
    * 複数指定も可能（例：top|right）

* layout_gravity
    * 意味：View自体の配置
    * 定数で指定する（center、top、left、right、bottom、center_horizontal、center_verticalなど）
    * 複数指定も可能（例：top|right）

<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-layout-attr04.png" width="256px">

### マルチ解像度への対応

* 大原則：リキッドレイアウト
    * なるべく数値指定しない
    * layout_weightで余白を調整する

* dp：Density Independent Pixel
    * 画面の物理解像度に依存しない仮想的なピクセル
    * ほとんどのスマホは画面幅が360dpになる（一部320dp,410dpの端末あり）

* sp：Scale Independent Pixel
    * 文字サイズ指定用のピクセル
    * dpをベースとしているが、端末の文字サイズの設定に影響される

* 解像度別の画像フォルダ
    * 画面の物理解像度に応じて、適切な画像が自動選択される
    * drawable-hdpi（480px幅の端末）
    * drawable-xhdpi（720px幅の端末）
    * drawablw-xxhdpi（1080px幅の端末）
    * drawablw-xxxhdpi（1440px幅の端末）

* ScrollViewの利用
    * レイアウトが画面からハミ出るほど縦長になっても、自動的にスクロールはしない
    * 縦横比が異なる端末をサポートするためScrollViewを使うのが定石
    * ScrollViewは子要素を1つしか持てない
    * ポイント：子要素の高さはwrap_contentにする

```
<ScrollView
    android:layout_width="match_parent"
    android:layout_height="match_parent" >

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical" >
        
        (ここにコンテンツを配置)

    </LinearLayout>
</ScrollView>
```
# ImageViewのプロパティ

* src
    * ImageViewに表示する画像を指定
    * ScaleType（後述）に応じて画像が拡大縮小される
    * 9-patch（後述）は適用されない

* background
    * （ImageViewに限らず）Viewの背景画像を指定
    * Viewの範囲いっぱいに画像が引き伸ばされる（縦横比は考慮されない）
    * ScaleType（後述）も考慮されない
    * 9-patch（後述）が適用される

* scaleType
    * 画像をどのように拡大縮小するかを指定
    * 7通りの定数が用意されているが、よく使うのは以下の3つ
    * fitXY（縦横比を考慮せずView全体に引き延ばして表示）
    * centerCrop（縦横比を維持したまま、スキマがなくなるまで拡大して中央部分を表示）
    * centerInside（縦横比を維持したまま、画像が欠けない限界まで拡大して中央に表示）

# 9-patch画像

### 9-patchとは

* 画面解像度によらず、画像をキレイに表示するための仕組み
* サイズ調整時に引き伸ばして良い領域とコンテンツを入れる領域を指定する
    * 画像上端/左端の1ピクセル: 引き伸ばして良い領域
    * 画像下端/右端の1ピクセル: コンテンツを入れる領域
* 拡張子は、(ファイル名).9.png

<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-9-patch-01.png" width="360px">
<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/screen-9-patch-02.png" width="240px">

### 作り方

* Android SDKに付属のツール（draw9patch）
    * GUI操作で簡単に作成できる
    * 挙動を確認できる

* 任意のペイントソフト
    * 上下左右に1pxずつ、不透明の黒色（#ff000000）でマーキングをすればOK
    * 引き伸ばし領域は左と上
    * コンテンツ領域は右と下


# XML画像

### ボタンのタップ時に画像を変える方法

* 独自デザインのボタンを設置した場合、タップ時に暗転エフェクトが効かない

* 以下のディレクトリの2種類のpng画像を配置
    * res/drawable-*dpi/button_normal.png（平常時）
    * res/drawable-*dpi/button_tapped.png(タップ時)

* XMLファイルで状態別に画像ファイルを指定する
    * res/drawable/button.xml
```
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_pressed="false"
        android:drawable="@drawable/button_normal">
    </item>
    <item android:state_pressed="true"
        android:drawable="@drawable/button_tapped">
    </item>
</selector>
```

* 他の属性
    * android:state_pressed（タップ)
    * android:state_checked(CheckBoxやRadioButton)
    * android:state_enabled(有効/無効)

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)