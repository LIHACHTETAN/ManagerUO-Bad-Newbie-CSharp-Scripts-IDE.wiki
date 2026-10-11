[Українська](API-UO-Int2Hex) · [Русский](RU-API-UO-Int2Hex) · [English](EN-API-UO-Int2Hex) · [Deutsch](DE-API-UO-Int2Hex) · [Français](FR-API-UO-Int2Hex) · [Italiano](IT-API-UO-Int2Hex) · [Español](ES-API-UO-Int2Hex) · [繁體中文](ZH-TW-API-UO-Int2Hex) · [日本語](JA-API-UO-Int2Hex) · [한국어](KO-API-UO-Int2Hex)

# UO.Int2Hex

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.Int2Hex(object? arg0);
```

int を 16 進数の serial 文字列としてフォーマットします。

## 引数

- `value` — int または数値/16 進テキスト。 double はオーバーフロー チェックによってゼロに切り捨てられます。オブジェクトのエイリアスが見つかりません。

## 戻り値

string "0xXXXXXXXX": 8 つの 16 進数、すべての 32 ビット int。負の値は 2 の補数で表されます。

## 動作

- NumberConversions.ToInt が変換を実行し、その後、ToHex が X8 フォーマットを使用します。たとえば、-1 は「0xFFFFFFFF」となります。無効な数値テキストを使用するとエラーが発生します。これはserial の存在をテストするものではありません。
- 数値を表すには変換だけで十分です。オブジェクトの存在はUO.Existsによって個別にチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- int を 16 進数の serial 文字列としてフォーマットします。

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- NumberConversions.ToInt が変換を実行し、その後、ToHex が X8 フォーマットを使用します。たとえば、-1 は「0xFFFFFFFF」となります。無効な数値テキストを使用するとエラーが発生します。これはserial の存在をテストするものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 数値を表すには変換だけで十分です。オブジェクトの存在はUO.Existsによって個別にチェックされます。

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```
