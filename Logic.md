# ロジックの基礎

### Javaの基礎的な記法

##### メソッドと引数

##### コメントの書き方

##### エントリーポイント

##### イベントドリブン


### Activityとライフサイクル

* Activityとは、ざっくり言うとアプリの1つの画面に対応するロジックが記載されたもの
* 通常はActivityクラスを継承（extends）して用いる
    * 継承とは、事前に定義されたテンプレートの内容を引き継ぎつつ、部分的に変更して使うこと

```
public class MainActivity extends Activity {
```

* ユーザとアプリの接点として機能すべく、さまざまなイベントやメソッドが定義されている
    * onCreate：Activityの開始時に呼ばれるメソッド
    * onKeyDown：物理ボタンが押下された時に呼ばれるメソッド
    * setContentView：画面レイアウトを指定して読み込むメソッド

* Activityが開始して終了するまでの流れは、以下のような状態機械で定義されている
    * 各状態に遷移した時にイベントを受け取ることができる
<img src="https://raw.github.com/wiki/rironriron/UTdroid_Lecture/logic-lifecycle.png" width="662px">

##### 起動時
* onCreate
    * Activityのインスタンスが生成されたタイミング
    * 初期化の処理をここに記述する
* onStart
    * 当該画面が見える状態になったタイミング
* onResume
    * Activityがユーザからの入力を受け付け始める直前のタイミング

##### 終了時
* onPause
    * 当該画面が一部でも見えなくなったタイミング（通知バーを開くなど）
* onStop
    * 当該画面が完全に見えなくなったタイミング（電話の着信画面に遷移した時など）
    * このイベントは受け取れない場合があるので注意
* onDestory
    * Activityがメモリ上で破棄される直前のタイミング
    * このイベントは受け取れない場合があるので注意

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)