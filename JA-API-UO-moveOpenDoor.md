[Українська](API-UO-moveOpenDoor) · [Русский](RU-API-UO-moveOpenDoor) · [English](EN-API-UO-moveOpenDoor) · [Deutsch](DE-API-UO-moveOpenDoor) · [Français](FR-API-UO-moveOpenDoor) · [Italiano](IT-API-UO-moveOpenDoor) · [Español](ES-API-UO-moveOpenDoor) · [繁體中文](ZH-TW-API-UO-moveOpenDoor) · [日本語](JA-API-UO-moveOpenDoor) · [한국어](KO-API-UO-moveOpenDoor)

# UO.moveOpenDoor

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? arg0);
```

進行方向のドアを開けようとします。

## 引数

- `value` — オプションの新しい値。 0 がオフになり、非ゼロは 1 になります。 NewMoveXY/MoveXYZ の明示的な openDoors は、呼び出し中にこのフラグを置き換えます。

## 戻り値

int は現在格納されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

## 動作

- 設定は実行時の状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- デフォルトは0です。 1 では、ドアセルは A* 中に通行可能とみなされます。ステップの前に、隣接する特定のドアを開けようとする試みが行われます。既知のドア オブジェクトがない場合は、OpenDoor クエリが使用されます。
- このフラグはドア自体を閉めるわけではありません。キャラクターによって開かれたドアを閉じることは、別のクライアント設定です。ドアがロックされたり、サーバーが禁止されたりすると、ルートが中断される可能性があります。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

### 2。明示的な値の設定 - スクリプト関数

**引数と実行の流れ：**

- 値=1。 0 がオフになり、非ゼロは 1 になります。 NewMoveXY/MoveXYZ の明示的な openDoors は、呼び出し中にこのフラグを置き換えます。
- apply は、目標の成功の達成ではなく、保存された値を示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3。スクリプトの 1 つのセクション (スクリプト クラス) に適用します。

**引数と実行の流れ：**

- 前には初期設定が保存されます。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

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
        var previous = UO.moveOpenDoor();
        UO.moveOpenDoor(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveOpenDoor(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
