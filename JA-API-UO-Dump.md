[Українська](API-UO-Dump) · [Русский](RU-API-UO-Dump) · [English](EN-API-UO-Dump) · [Deutsch](DE-API-UO-Dump) · [Français](FR-API-UO-Dump) · [Italiano](IT-API-UO-Dump) · [Español](ES-API-UO-Dump) · [繁體中文](ZH-TW-API-UO-Dump) · [日本語](JA-API-UO-Dump) · [한국어](KO-API-UO-Dump)

# UO.Dump

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

クライアントが認識しているオブジェクトの診断スナップショットを印刷します。

## 引数

- `object` - オプションのserial/リンク。引数なしでは、bridge.LastTarget が使用されます。

## 戻り値

void - 戻り値はありません。

## 動作

- メッセージには、0xXXXXXXXX としての serial、名前、graphic/type、hue、X/Y/Z が含まれます。フィールドはローカル モデルから読み取られます。オブジェクトが見つからない場合、名前は空になり、フィールドは null になります。このコマンドは、最新のサーバー プロパティを要求しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最後のターゲットのスナップショット - 直接スクリプト

**引数と実行の流れ：**

- 引数が欠落している場合は、LastTarget を意味します。

```csharp
UO.Dump();
```

### 2。自分撮り - スクリプト機能

**引数と実行の流れ：**

- すべてのフィールドは自分のキャラクターに固有です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

### 3。検査されたオブジェクトのスナップショット - スクリプト クラス

**引数と実行の流れ：**

- Exists チェックは、欠落しているモデルを null フィールドを持つオブジェクトから分離します。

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
