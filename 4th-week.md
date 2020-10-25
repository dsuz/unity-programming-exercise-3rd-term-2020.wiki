# 今回のテーマ

今回のテーマは以下になります。

- 非同期処理 (**async**hronous operation)

待たせたり、間隔を空けて処理をさせたりできます。

# 教材をセットアップする

以下の手順で学習用の教材を準備します。

1. [4th_week_asynchronous.unitypackage](https://github.com/dsuz/unity-programming-exercise-3rd-term-2020/raw/master/Unitypackages/4th_week_asynchronous.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
2. インポートしたシーン Async を開いて実行し、画面上のボタンを適当にクリックして動作確認する

# ポイント

通常の処理は「同期的 (synchronous)」な処理です。これは「書いてある命令の実行が完了してから、次の行の処理に取り掛かる」ということです。

一方、非同期 (**async**hronous) 処理は「命令を実行するが、完了を待たずに次の行を実行する」ということです。

今回の教材では、CreateCubes.CreateCubeSync(), CreateCubes.CreateCubeBadExample() が同期的な処理です。

同期的な処理のみでは、「時間のかかる処理」をする時に問題が起きます。Unity でのゲーム開発においては、同期的に時間のかかる処理を実行すると、画面の更新が止まります。これを防ぐために、処理の実行開始を命令し、その処理の完了を待たずに次の（行の）処理をします。これを非同期処理と言います。

同期的なプログラミングで「待つ」処理を書くために、これまでは float 型のタイマーとなる変数を宣言し、Time.deltaTime を積算して経過時間を測ったりしましたが、こういった処理も非同期処理により記述できます。

Unity/C# で使える主な非同期処理には以下のものがあります。

- Destroy 関数: 非同期的に時間を遅らせてオブジェクトを破棄する → 教材を参照
- Invoke 関数: 非同期的に時間を遅らせて関数を呼び出す → 教材を参照
- コルーチン: 関数の中で非同期的に処理を待たせる（ウェイトを入れる）ことができる → 教材を参照
- async/await: これは Unity に限らない C# の仕組みで非同期処理を実現できる（参照: 『独習 C#』11.1.4 async 修飾子と await 演算子 ~ 11.1.6 非同期メソッドの利用例）
- UniRx - フリーの Unity 用ライブラリ
- UniTask - フリーの Unity 用ライブラリ
- その他、DOTween の処理も非同期処理です

# 参照

コルーチンは使いこなすのに知識と練習が必要だが、書籍でこれを扱っているものは少なく、情報源は主にインターネット上になる。

- [Object.Destroy](https://docs.unity3d.com/ja/current/ScriptReference/Object.Destroy.html)
- Invoke
  - [MonoBehaviour.Invoke](https://docs.unity3d.com/ja/current/ScriptReference/MonoBehaviour.Invoke.html)
  - [MonoBehaviour.InvokeRepeating](https://docs.unity3d.com/ja/current/ScriptReference/MonoBehaviour.InvokeRepeating.html)
- コルーチン
  - [UnityのCoroutine（コルーチン）でできる事のメモ](http://tsubakit1.hateblo.jp/entry/2015/04/06/060608)
  - [Unity ユーザーマニュアル - コルーチン](https://docs.unity3d.com/ja/2019.4/Manual/Coroutines.html)
  - [qiita.com 内のコルーチンについての記事](https://qiita.com/search?sort=&q=unity+%E3%82%B3%E3%83%AB%E3%83%BC%E3%83%81%E3%83%B3)
- async/await: 『独習 C#』"11.1.4 async 修飾子と await 演算子" ~ "11.1.6 非同期メソッドの利用例"

# 課題

「コルーチンを使って」「一定期間おきに」「無限に」Console にログを出す処理を書き、実行せよ。また、そのコルーチンを停止する処理を書け。コルーチンの開始・停止はシーン実行時ではなく、何らかの操作をした時にコルーチンを開始・停止すること。「何らかの操作」は「画面上のボタンを操作した時」が望ましいが、それが難しければ別の方法でも構わない。