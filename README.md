# IgbInput – 入力内容をリアルタイムにバインド変数に反映する

Ignite UI for Blazor の `IgbInput` で、入力内容をキー入力のたびにバインド変数へ反映するサンプルです。

`<IgbInput @bind-Value="_value" />` だけでは、change イベントが発生したとき (フォーカスを失ったときなど) にしか、バインド変数へ入力内容が書き込まれません。このサンプルでは、`@bind-Value:event` に出力パラメーター `ValueChanging` を指定して、キー入力のたびにバインド変数へ書き戻されるようにしています。

詳しい解説は、KB 記事「[IgbInput – 入力内容をリアルタイムにバインド変数に反映する](https://kb.jp.infragistics.com/?p=18974)」を参照してください。

[ライブデモ](https://igjp-kb-blazor.github.io/KB18974_IgbInput_RealTimeBinding/)で、動作を試せます。

## ポイント

- [App.razor](App.razor) に `IgbInput` を 2 つ並べ、それぞれの下にバインド変数の現在値を表示しています。
- 上の `IgbInput` は `@bind-Value="_value1"` だけを指定しています。入力中は `_value1` が変わらず、フォーカスを失ったときに反映されます。
- 下の `IgbInput` は `@bind-Value="_value2" @bind-Value:event="ValueChanging"` を指定しています。キー入力のたびに `_value2` が変わります。

## 実行方法

.NET SDK (バージョン 11 以降) をインストールした環境で、次のコマンドを実行します。

```powershell
dotnet run
```
