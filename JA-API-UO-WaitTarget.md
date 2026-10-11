[Українська](API-UO-WaitTarget) · [Русский](RU-API-UO-WaitTarget) · [English](EN-API-UO-WaitTarget) · [Deutsch](DE-API-UO-WaitTarget) · [Français](FR-API-UO-WaitTarget) · [Italiano](IT-API-UO-WaitTarget) · [Español](ES-API-UO-WaitTarget) · [繁體中文](ZH-TW-API-UO-WaitTarget) · [日本語](JA-API-UO-WaitTarget) · [한국어](KO-API-UO-WaitTarget)

# UO.WaitTarget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitTarget(object? arg0);
void UO.WaitTarget(object? arg0, object? arg1);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

serial を次のターゲット要求のキューに入れるか、フィルターを使用してターゲットを選択します。

## 引数

- `target` — 正の値が許可されます serial/alias は直接設定され、他のパラメータは無視されます。 0 または -1 は検索を有効にします。別の数値センチネルは次のターゲットをキャンセルします。
- `type` - オプションの graphic/type またはタイプマスク。 -1 制限なし。名前付きタイプは、ResolveType/ParseTypeMask によって解決されます。
- `color` - オプションの hue: -1 または 0xFFFF (制限なし)。
- `distance` — セル内のオプションの最大距離。デフォルトは GetFindDistance です。 ResolveCompactDistance を解析すると、検索設定に従って特別な値が許可されます。
- `notoriety` - オプションの番号/マスクの悪名。空でないマスクはモバイル候補を制限します。それがなければ、携帯電話とworld アイテムが考慮されます。
- `nearest` - オプションの bool、デフォルトの true: 距離で並べ替え、次に serial です。
- `maxZ` — オプションの最大絶対値(Z-selfZ)、デフォルトはGetFindVertical。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 検索時には、self、serial=0、通常の無視リスト、および選択された名前付きtype フィルターが除外されます。重複は削除されます。直接ポジティブ serial はこれらのフィルターを通過しません。
- 検索では、ロードされたオブジェクトのみが読み取られます。一致しない/無効なセンチネル - メッセージと CancelNextTarget。選択が成功すると、WaitTargetObject が呼び出され、TicksTarget が更新されます。 WaitTarget 自体はアイテムを使用せず、ターゲットをオープンせず、サーバーがそれを処理するのを待ちません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- serial を次のターゲット要求のキューに入れるか、フィルターを使用してターゲットを選択します。

```csharp
UO.WaitTarget("self");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 検索時には、self、serial=0、通常の無視リスト、および選択された名前付きtype フィルターが除外されます。重複は削除されます。直接ポジティブ serial はこれらのフィルターを通過しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 検索では、ロードされたオブジェクトのみが読み取られます。一致しない/無効なセンチネル - メッセージと CancelNextTarget。選択が成功すると、WaitTargetObject が呼び出され、TicksTarget が更新されます。 WaitTarget 自体はアイテムを使用せず、ターゲットをオープンせず、サーバーがそれを処理するのを待ちません。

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
