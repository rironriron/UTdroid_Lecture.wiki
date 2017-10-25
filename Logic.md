# ロジックの基礎

### Javaの基礎的な記法

##### コメントの書き方
```
    // の後は行末までコメント
```
```
    /* 挟まれた区間だけコメント */
```
```
    /*
      こちらは複数行にまたがるコメントも書ける
    */
```

##### メソッドと引数
* メソッド：{と}で一括りにした処理命令の集まり
* 引数：メソッドに渡すパラメータ
```
// 最大公約数を求めるメソッド（ユークリッドの互除法）
private void getGCD(int x, int y) {
    int temp;
    if (x < y) {
        temp = x;
        x = y;
        y = temp;
    }
    while (y > 0) {
        temp = x % y;
        x = y;
        y = temp;
    }
    return x;
}
```

##### エントリーポイント
* プログラムの実行開始時に、真っ先に実行される場所
    * Androidアプリの場合は、当該画面に対応するActivityクラスのonCreateメソッド
```
public class MainActivity extends AppCompatActivity {
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        /* ここ */
    }
}
```

##### イベントドリブン
* 一般的なプログラムは、エントリーポイントから順に命令が実行される
    * メソッドの呼び出しがあれば、その内容が実行される
* ユーザとのインタラクションがあるスマートフォンアプリでは、各種イベントの発生時にコールバック関数（メソッド）が呼ばれる
    * アプリが起動した時
    * ボタンが押下された時
    * センサ値が更新された時
    * アプリが終了した時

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