[Українська](API-UO-FontColor) · [Русский](RU-API-UO-FontColor) · [English](EN-API-UO-FontColor) · [Deutsch](DE-API-UO-FontColor) · [Français](FR-API-UO-FontColor) · [Italiano](IT-API-UO-FontColor) · [Español](ES-API-UO-FontColor) · [繁體中文](ZH-TW-API-UO-FontColor) · [日本語](JA-API-UO-FontColor) · [한국어](KO-API-UO-FontColor)

# UO.FontColor

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.FontColor(object? arg0);
```

hue をこのスクリプトの後続のローカル UO.UOAMessage に設定します。キャラクターの音声の色、通常のUO.Print、InfoFindList、またはIDEのテーマは変更されません。

## 引数

- `color` — 必須の数値インデックス hue 0..65535 (例: 0x0044)。ここはRGBではありません。 int は内部に格納され、出力がushort に減少すると、 -1はリセットを意味せず、65535になります。新しいランタイムの初期値は 0x03B2 です。引数のない形式は存在しません。

## 戻り値

void: 結果なし、古い色または成功のサイン。後で設定を元に戻すには、選択した hue をスクリプト変数に保存します。

## 動作

- 状態を変更するだけです。FontColor、メッセージの出力やネットワーク パケットの送信は行いません。
- 同じランタイム内の次の FontColor まで有効です。別の独立したスクリプトには独自の状態があります。 UO.Print(text,color) は色を直接設定し、FontColor を読み取りません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ハイライトインベントリアラート - ダイレクトスクリプト

**引数と実行の流れ：**

- 0x0021 — インデックス hue;最終的な色合いは、クライアントの色相ファイルによって異なります。メッセージはローカルで表示されます。それはキャラクターによって話されるものではありません。

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。一般的なカラー通知手順 -​​ スクリプト機能

**引数と実行の流れ：**

- 完全な通知はテキストと hue を受け入れます。最後にインストールされた hue は、このランタイムの次の UOAMessage まで残ります。ここには読み取り用の組み込み FontColor() はありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

### 3。既知のベースカラーに戻す - スクリプトクラス

**引数と実行の流れ：**

- 0x03B2 — 新しいランタイムの初期値 FontColor。最後に、通常の完了/エラー処理に基づいて、選択されたものを正確に返します。不明な以前の値は復元されません。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```
