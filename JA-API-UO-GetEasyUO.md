[Українська](API-UO-GetEasyUO) · [Русский](RU-API-UO-GetEasyUO) · [English](EN-API-UO-GetEasyUO) · [Deutsch](DE-API-UO-GetEasyUO) · [Français](FR-API-UO-GetEasyUO) · [Italiano](IT-API-UO-GetEasyUO) · [Español](ES-API-UO-GetEasyUO) · [繁體中文](ZH-TW-API-UO-GetEasyUO) · [日本語](JA-API-UO-GetEasyUO) · [한국어](KO-API-UO-GetEasyUO)

# UO.GetEasyUO

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.GetEasyUO(object? arg0);
```

ユーザーの Windows レジストリ EasyUO から文字列を読み取ります。

## 引数

- `number` は、NumberConversions.ToInt によって変換される int/value です。 10 進数の名前レジストリ値を形成します。

## 戻り値

string — 値 HKCU\Software\EasyUO\<数値>;存在しない場合は、名前 *<number> がチェックされます。キー/値が見つからない場合、または Windows の外部にある場合は、空の文字列が返されます。

## 動作

- 読んでもキーが作成されたり、ゲーム世界にアクセスされたりすることはありません。従来のレジストリ インターフェイスは GetGlobal とは異なります。システム レジストリ アクセス エラーが広がる可能性があります。ブリッジには別個のキャッチはありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。エントリ 1 の読み取り - 直接スクリプト

**引数と実行の流れ：**

- 名前は最初に 1、次に *1 と読み取られます。

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

### 2。空の結果をチェックする - スクリプト関数

**引数と実行の流れ：**

- 空の文字列には値がないことも、空のテキストを格納することもできます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。保存された番号 - スクリプト クラス

**引数と実行の流れ：**

- この番号は、オブジェクトの serial ではなく、レジストリ値を定義します。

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```
