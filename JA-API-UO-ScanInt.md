[Українська](API-UO-ScanInt) · [Русский](RU-API-UO-ScanInt) · [English](EN-API-UO-ScanInt) · [Deutsch](DE-API-UO-ScanInt) · [Français](FR-API-UO-ScanInt) · [Italiano](IT-API-UO-ScanInt) · [Español](ES-API-UO-ScanInt) · [繁體中文](ZH-TW-API-UO-ScanInt) · [日本語](JA-API-UO-ScanInt) · [한국어](KO-API-UO-ScanInt)

# UO.ScanInt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.ScanInt(object? arg0, object? arg1);
```

位置から始まる文字列内の最初の符号付き double/16 進数を検索します。

## 引数

- `textValue` — ToString 経由でテキストメッセージを送信します。正規表現 [-+]?(?:0[xX][0-9A-Fa-f]+|\d+) の最初に一致するものを検索します。
- `startValue` — int、ゼロ位置 UTF-16。 0..text.Length に制限されます。 1 のインデックスではありません。

## 戻り値

int は、認識される最初の 32 ビット番号です。一致するものがないか、番号が適合しません - 0;実数ゼロも 0 になります。

## 動作

- Regex.Match は Substring(start) に適用されます。最初の一致が TryStr2Int の変換に失敗した場合、次の番号は検索されません。 .5 などの小数部は数値トークンには含まれません。
- 負の開始は 0 になり、行末を超える開始は text.Length になり、結果は 0 になります。元の行は変わりません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 位置から始まる文字列内の最初の符号付き double/16 進数を検索します。

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Regex.Match は Substring(start) に適用されます。最初の一致が TryStr2Int の変換に失敗した場合、次の番号は検索されません。 .5 などの小数部は数値トークンには含まれません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 負の開始は 0 になり、行末を超える開始は text.Length になり、結果は 0 になります。元の行は変わりません。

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```
