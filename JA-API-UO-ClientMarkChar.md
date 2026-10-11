[Українська](API-UO-ClientMarkChar) · [Русский](RU-API-UO-ClientMarkChar) · [English](EN-API-UO-ClientMarkChar) · [Deutsch](DE-API-UO-ClientMarkChar) · [Français](FR-API-UO-ClientMarkChar) · [Italiano](IT-API-UO-ClientMarkChar) · [Español](ES-API-UO-ClientMarkChar) · [繁體中文](ZH-TW-API-UO-ClientMarkChar) · [日本語](JA-API-UO-ClientMarkChar) · [한국어](KO-API-UO-ClientMarkChar)

# UO.ClientMarkChar

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClientMarkChar(object? arg0, object? arg1);
```

クライアントラベル LastTarget および/または LastAttack を更新します。

## 引数

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 - 両方。他の値ではエラーが出力されます。
- `id` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

## 戻り値

void - 戻り値はありません。

## 動作

- ClientMarkChar は、攻撃を送信したりサーバーターゲットに応答したりせずに、保存されたターゲットを変更します。後続のコマンドでは、新しいラベルを使用できます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 LastTarget を更新 - 直接スクリプト

**引数と実行の流れ：**

- 保存した対象が自分のキャラクターとなります。

```csharp
UO.ClientMarkChar(1,"self");
```

### 2。両方のラベルを更新 - スクリプト関数

**引数と実行の流れ：**

- 後者のターゲットは両方のクライアント タグに使用されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。不正なアクション - スクリプト クラス

**引数と実行の流れ：**

- ゼロはアクション セットの一部ではないため、エラー メッセージが表示されます。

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```
