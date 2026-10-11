[Українська](API-UO-Inj2EUO) · [Русский](RU-API-UO-Inj2EUO) · [English](EN-API-UO-Inj2EUO) · [Deutsch](DE-API-UO-Inj2EUO) · [Français](FR-API-UO-Inj2EUO) · [Italiano](IT-API-UO-Inj2EUO) · [Español](ES-API-UO-Inj2EUO) · [繁體中文](ZH-TW-API-UO-Inj2EUO) · [日本語](JA-API-UO-Inj2EUO) · [한국어](KO-API-UO-Inj2EUO)

# UO.Inj2EUO

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.Inj2EUO(object? arg0);
```

EasyUO の 32 ビット数値 serial を文字 A..Z でエンコードします。

## 引数

- `serialValue` — NumberConversions.ToInt までの数値、その後ビットが保持された符号なしの uint 。エイリアスの場合は、まず GetSerial/Hex2Int を取得します。

## 戻り値

string は通常の基本数字 26 (A=0..Z=25) です。ゼロは「A」を与えます。これは 16 進数またはオブジェクト名ではありません。

## 動作

- アルゴリズムは、文字 A + 値 % 26 を左側に挿入し、uint を 26 でゼロに除算します。これはプロジェクト独自の変換であり、Excel A1 の列番号ではありません。
- EUO2Inj は 16 進文字列への逆変換を行います。エンコードではオブジェクトが作成されず、クライアントからオブジェクトが要求されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- EasyUO の 32 ビット数値 serial を文字 A..Z でエンコードします。

```csharp
UO.Print(UO.Inj2EUO(0));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- アルゴリズムは、文字 A + 値 % 26 を左側に挿入し、uint を 26 でゼロに除算します。これはプロジェクト独自の変換であり、Excel A1 の列番号ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- EUO2Inj は 16 進文字列への逆変換を行います。エンコードではオブジェクトが作成されず、クライアントからオブジェクトが要求されません。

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```
