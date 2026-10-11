[Українська](API-UO-GetSerial) · [Русский](RU-API-UO-GetSerial) · [English](EN-API-UO-GetSerial) · [Deutsch](DE-API-UO-GetSerial) · [Français](FR-API-UO-GetSerial) · [Italiano](IT-API-UO-GetSerial) · [Español](ES-API-UO-GetSerial) · [繁體中文](ZH-TW-API-UO-GetSerial) · [日本語](JA-API-UO-GetSerial) · [한국어](KO-API-UO-GetSerial)

# UO.GetSerial

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

オブジェクト名をその serial に解決し、serial を 16 進文字列としてフォーマットします。

## 引数

- `id` - オプションの文字列: 標準エイリアス、名前 AddObject または数値テキスト (10 進数/16 進数)。引数がない場合、現在のキャラクターの serial が使用されます。

## 戻り値

"0x40001234" 形式の string は、0x の後に 8 桁の 16 進数が付いた一意の serial/ID オブジェクトです。未解決の名前は「0x00000000」になります。これはtypeではありません。数値テキストは、そのようなオブジェクトがロードされていない場合でも書式設定されます。 GetSerial 自体は Exists をチェックしません。

## 動作

- エイリアス名は、現在のスクリプト/クライアントの状態から読み取られます。保存された文字列 serial は、エイリアスがその後別のオブジェクトを指した場合でも、自動的には変更されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。あなたのキャラクターのIDを取得 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはなく、self が選択されています。
- serial — 16 進文字列。値 0x00000000 は、serial 文字がないことを意味します。

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

### 2。選択された姓を安全に使用する - スクリプト機能

**引数と実行の流れ：**

- id="lasttarget" は最後のターゲット serial に解決されます。
- Exists はオブジェクトの存在を確認し、GetName はクライアントが知っているその名前を読み取ります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。数値表現の比較 - スクリプト クラス

**引数と実行の流れ：**

- id は 10 進数の serial 1073746484 の文字列です。
- 結果 0x40001234 はフォーマットを示しています。これは数値の一例であり、オブジェクトを作成するものではなく、その存在を保証するものではありません。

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```
