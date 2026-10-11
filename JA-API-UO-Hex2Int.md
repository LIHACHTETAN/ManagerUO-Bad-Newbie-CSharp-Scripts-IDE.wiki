[Українська](API-UO-Hex2Int) · [Русский](RU-API-UO-Hex2Int) · [English](EN-API-UO-Hex2Int) · [Deutsch](DE-API-UO-Hex2Int) · [Français](FR-API-UO-Hex2Int) · [Italiano](IT-API-UO-Hex2Int) · [Español](ES-API-UO-Hex2Int) · [繁體中文](ZH-TW-API-UO-Hex2Int) · [日本語](JA-API-UO-Hex2Int) · [한국어](KO-API-UO-Hex2Int)

# UO.Hex2Int

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Hex2Int(object? arg0);
```

数値または数値テキストを int に変換します。

## 引数

- `value` — int、double、double - テキストまたは 0x を含む 16 進テキスト。端と記号の周囲にスペースを入れることは許可されます。ここではエイリアス文字列「self」/「lasttarget」は許可されません。

## 戻り値

32 ビットを含む int; 16 進数 0xFFFFFFFF は -1 を与えます。 double は範囲チェックによってゼロに切り捨てられます。 NumberConversions.ToInt の配列と null は、0 になります。

## 動作

- 名前に反して、10 進数のテキストが受け入れられます。無効なテキストは FormatException を与え、サポートされていないタイプは InvalidCastException を与えます。オーバーフロー double - 変換エラー。
- 逆フォーマットは UO.Int2Hex です。変換はオブジェクトの存在を証明するものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 数値または数値テキストを int に変換します。

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 名前に反して、10 進数のテキストが受け入れられます。無効なテキストは FormatException を与え、サポートされていないタイプは InvalidCastException を与えます。オーバーフロー double - 変換エラー。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 逆フォーマットは UO.Int2Hex です。変換はオブジェクトの存在を証明するものではありません。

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
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```
