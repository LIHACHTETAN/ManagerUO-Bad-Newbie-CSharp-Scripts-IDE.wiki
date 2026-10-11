[Українська](API-UO-ReqVirtuesGump) · [Русский](RU-API-UO-ReqVirtuesGump) · [English](EN-API-UO-ReqVirtuesGump) · [Deutsch](DE-API-UO-ReqVirtuesGump) · [Français](FR-API-UO-ReqVirtuesGump) · [Italiano](IT-API-UO-ReqVirtuesGump) · [Español](ES-API-UO-ReqVirtuesGump) · [繁體中文](ZH-TW-API-UO-ReqVirtuesGump) · [日本語](JA-API-UO-ReqVirtuesGump) · [한국어](KO-API-UO-ReqVirtuesGump)

# UO.ReqVirtuesGump

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ReqVirtuesGump();
```

キャラクターの美徳ウィンドウを要求します。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- RequestVirtuesGump は、プレイヤーがいる場合、gumpID=0x1CD、ボタン=1、serial の文字でReplyGump を呼び出します。 Player がなければリクエストはありません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクターの美徳ウィンドウを要求します。

```csharp
UO.ReqVirtuesGump();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- RequestVirtuesGump は、プレイヤーがいる場合、gumpID=0x1CD、ボタン=1、serial の文字でReplyGump を呼び出します。 Player がなければリクエストはありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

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
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```
