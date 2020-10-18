# 今回のテーマ

今回のテーマは以下になります。

- ジェネリック メソッド

型が不定な関数を作ることができます。

追加で以下を扱います。

- ポリモーフィズム（多態性）の実例

# 教材をセットアップする

以下の手順で学習用の教材を準備します。

1. [3rd_week_exercise.zip](https://github.com/dsuz/unity-programming-exercise-3rd-term-2020/raw/master/Visual%20Studio%20Projects/3rd_week_exercise.zip) をダウンロードして展開し、Visual Studio で開き、コードを実行する。

# ポイント

- オーバーライドのパターンでは、受け取りたい型の数だけ関数を実装する必要があり、また同じ処理を何度も書かなければならない
- ジェネリックのパターンでは、条件を満たす型ならなんでも処理できる
- このような関数は GetComponent で既に使っている

# 課題

オーバーライド と ジェネリック メソッド の両方のパターンで「２つの引数を受け取り、小さい方を返す」Min 関数を実装し、呼び出せ。オーバーライドのパターンでは引数の型は int と char とする。

# 参考資料

- 独習 C# - 9.5.5 ジェネリック メソッド

# 教材をセットアップする

1. [3rd_week_extra polymorphism_example.unitypackage](https://github.com/dsuz/unity-programming-exercise-3rd-term-2020/raw/master/Unitypackages/3rd_week_extra%20polymorphism_example.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
2. Unity の Input Manager を使って "Use" を e キーに割り当てる
3. アイテム（ライフ回復・鍵）を取り、Use キーを使ってアイテムを使う

# ポイント

Key クラス（コンポーネント）と HealthPack クラス（コンポーネント）はどちらも ItemBase クラス（コンポーネント）を継承している。

Player コンポーネントは「現在、持っているアイテム（一つしか持てない）」として ItemBase 型の変数にアイテムを格納している。

Use ボタンを押すと、ItemBase 型の変数の Use() メソッドを呼ぶ。

ItemBase 型の変数に Key 型の値が入っている時は、Key.Use() が呼ばれる。

ItemBase 型の変数に HealthPack 型の値が入っている時は、HealthPack.Use() が呼ばれる。

つまり、ItemBase 型の変数に入っている値によって、同じように Use() メソッドを呼んでいるのに異なる処理が実行される。

これをポリモーフィズム（多態性）という。

# 課題

多態性を利用して、ItemBase を継承したアイテムをもう一つ作れ。Use() メソッドをオーバーライドし、何らかの機能を実装すること。
もしくは、別途自分が作っているものに多態性を利用した何かを実装してもよい。

# 参考資料

- 独習 C# - 8.3 ポリモーフィズム
