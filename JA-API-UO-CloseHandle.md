[Українська](API-UO-CloseHandle) · [Русский](RU-API-UO-CloseHandle) · [English](EN-API-UO-CloseHandle) · [Deutsch](DE-API-UO-CloseHandle) · [Français](FR-API-UO-CloseHandle) · [Italiano](IT-API-UO-CloseHandle) · [Español](ES-API-UO-CloseHandle) · [繁體中文](ZH-TW-API-UO-CloseHandle) · [日本語](JA-API-UO-CloseHandle) · [한국어](KO-API-UO-CloseHandle)

# UO.CloseHandle

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.CloseHandle();
```

Client.Game.Exit を介して現在のクライアント アプリケーションを終了するように要求します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- CloseUO は同じブリッジに送信されます。CloseHandle。終了はゲーム スレッドで実行されます。 Client.Game がない場合、アクションはありません。このコマンドは、別のガンプをシャットダウンするものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。クライアントの終了 - 直接スクリプト

**引数と実行の流れ：**

- この呼び出しは、クライアント アプリケーションの終了を要求します。

```csharp
UO.CloseHandle();
```

### 2。明示的な終了条件 - スクリプト関数

**引数と実行の流れ：**

- この例は制御された状態を示しています。値 0 はクライアントを開いたままにします。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完了手順 - スクリプトクラス

**引数と実行の流れ：**

- 完全に宣言されたヘルパーにより、明示的な終了の有効化が可能になります。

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
