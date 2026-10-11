[Українська](API-UO-GetFlags) · [Русский](RU-API-UO-GetFlags) · [English](EN-API-UO-GetFlags) · [Deutsch](DE-API-UO-GetFlags) · [Français](FR-API-UO-GetFlags) · [Italiano](IT-API-UO-GetFlags) · [Español](ES-API-UO-GetFlags) · [繁體中文](ZH-TW-API-UO-GetFlags) · [日本語](JA-API-UO-GetFlags) · [한국어](KO-API-UO-GetFlags)

# UO.GetFlags

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetFlags(object? arg0);
```

ローカルの既知のオブジェクトから Entity.Flags ビットマスクを読み取ります。

## 引数

- `id` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

## 戻り値

int - オリジナルの Entity.Flags。不明または欠落しているエンティティは 0 を返します。これはマスクであり、論理的な結果ではありません。

## 動作

- GetObject がリンクを解決し、bridge.World.Get がゲーム ストリーム上の Entity.Flags を読み取ります。 null 値は、フラグまたはモデルのないオブジェクトを意味する可能性があります。 Exists はこれらのケースを分離します。このコマンドはステータスの更新を要求しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。自分にフラグを立てる - 直接スクリプト

**引数と実行の流れ：**

- 現在のキャラクターのマスクが表示されます。

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

### 2。既知のターゲット フラグ - スクリプト機能

**引数と実行の流れ：**

- Exists チェックは、欠落しているモデルを識別します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 serial - スクリプト クラスが見つかりません

**引数と実行の流れ：**

- null serial は通常、エンティティと一致せず、0 を返します。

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```
