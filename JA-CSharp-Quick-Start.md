[Українська](CSharp-Quick-Start) · [Русский](RU-CSharp-Quick-Start) · [English](EN-CSharp-Quick-Start) · [Deutsch](DE-CSharp-Quick-Start) · [Français](FR-CSharp-Quick-Start) · [Italiano](IT-CSharp-Quick-Start) · [Español](ES-CSharp-Quick-Start) · [繁體中文](ZH-TW-CSharp-Quick-Start) · [日本語](JA-CSharp-Quick-Start) · [한국어](KO-CSharp-Quick-Start)

# 最初の C#-スクリプト

1. フルエディションまたは選択したマネージャーセッションでC# Scripts IDEを開きます。
2. ファイルを作成し、拡張子 `.csx` を付けて保存します。
3. Validate でファイルを確認し、Run で実行します。

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

コードは上から下に実行されます。クラス `Program` やメソッド `Main` を作成する必要はありません。マネージャー リスト内の名前 `Main` は、ファイルの起動ポイントを示します。

`UO` は現在のセッションのキャラクターを指します。 `WaitAsync` はキャンセル可能な待機を実行します。 `Args` には起動引数が含まれています。 `Cancellation` – ストップトークン。

一時停止すると進行状況が保持されます。停止すると、制御された実行ポイントでスクリプトが終了します。エディターを閉じることとスクリプトを停止することは別のアクションです。

[例](JA-Examples-and-Recipes) · [AutoLoad](JA-AutoLoad-and-Macros)
