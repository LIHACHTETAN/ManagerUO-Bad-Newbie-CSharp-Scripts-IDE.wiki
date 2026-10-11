[Українська](API-UO-Target) · [Русский](RU-API-UO-Target) · [English](EN-API-UO-Target) · [Deutsch](DE-API-UO-Target) · [Français](FR-API-UO-Target) · [Italiano](IT-API-UO-Target) · [Español](ES-API-UO-Target) · [繁體中文](ZH-TW-API-UO-Target) · [日本語](JA-API-UO-Target) · [한국어](KO-API-UO-Target)

# UO.Target

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

予想されるターゲットをキャンセル/設定するか、明示的なターゲット パケットを送信します。

## 引数

- `object` — 1 つの引数: serial/alias が WaitTargetObject を介して配置されます。引数なし - CancelTarget。
- `targetKey` — ID ターゲット クエリの int 引数の 2/7 形式で、通常は UO.TargetID() です。これはパッケージに直接渡され、キー押下ではありません。
- `target` — フォーム 2: serial/エイリアスまたは「lasttile」。形状 7: serial オブジェクト; 「ground」はserial=0を残します。
- `targetType` - 7 フォームのみ: プロトコル タイプ ターゲット、通常は 0 オブジェクト、1 タイル。 byte に還元可能。
- `type` - 7 形状のみ: graphic およびタイル/未知のオブジェクトの世界座標。 graphic/X/Yはushort、Zはsbyteに減少します。既知のエンティティ ブリッジの場合は、実際のエンティティ フィールドに置き換えます。
- `x` - 7 形状のみ: graphic およびタイル/未知のオブジェクトの世界座標。 graphic/X/Yはushort、Zはsbyteに減少します。既知のエンティティ ブリッジの場合は、実際のエンティティ フィールドに置き換えます。
- `y` - 7 形状のみ: graphic およびタイル/未知のオブジェクトの世界座標。 graphic/X/Yはushort、Zはsbyteに減少します。既知のエンティティ ブリッジの場合は、実際のエンティティ フィールドに置き換えます。
- `z` - 7 形状のみ: graphic およびタイル/未知のオブジェクトの世界座標。 graphic/X/Yはushort、Zはsbyteに減少します。既知のエンティティ ブリッジの場合は、実際のエンティティ フィールドに置き換えます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 引数がないか、引数が 1 つもないフォームは ExecuteLegacyManualAlias に沿って進み、キューを制御します。フォーム 2/7 は、次のターゲットのキューではなく、Target を直接呼び出し、Send_TargetObject を送信します。
- 2 の形式では、「lasttile」は、保存されているターゲット タイルの graphic/X/Y/Z を取得します。存在しない場合はメッセージが表示されます。不明なオブジェクト エイリアスもメッセージを表示します。 targetType=0 を含むフォーム 7 は、serial を解決しようとします。他のタイプは serial=0 のままです。
- Bridge.Target はアクティブなカーソル/一致 targetKey をチェックしません。電流IDを通過させます。前回のリクエストの古いキーは使用しないでください。呼び出しはサーバーによる受け入れを待ちません。
- 2/7 引数の明示的な形式は、パケットを直接送信します。負の serial は 0 になり、targetKey は uint に減らされます。このブランチはローカル カーソル/キューをクリアしたり、TicksTarget を更新したりしません。 TargetToObject/TargetToTile は、クライアントのアクティブな目的のために異なるパスを使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 予想されるターゲットをキャンセル/設定するか、明示的なターゲット パケットを送信します。

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 引数がないか、引数が 1 つもないフォームは ExecuteLegacyManualAlias に沿って進み、キューを制御します。フォーム 2/7 は、次のターゲットのキューではなく、Target を直接呼び出し、Send_TargetObject を送信します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge.Target はアクティブなカーソル/一致 targetKey をチェックしません。電流IDを通過させます。前回のリクエストの古いキーは使用しないでください。呼び出しはサーバーによる受け入れを待ちません。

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
