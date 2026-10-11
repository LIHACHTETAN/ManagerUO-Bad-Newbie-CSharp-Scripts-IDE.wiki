[Українська](API-UO-DropItem) · [Русский](RU-API-UO-DropItem) · [English](EN-API-UO-DropItem) · [Deutsch](DE-API-UO-DropItem) · [Français](FR-API-UO-DropItem) · [Italiano](IT-API-UO-DropItem) · [Español](ES-API-UO-DropItem) · [繁體中文](ZH-TW-API-UO-DropItem) · [日本語](JA-API-UO-DropItem) · [한국어](KO-API-UO-DropItem)

# UO.DropItem

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

同じランタイムで Drag/DragItem によって以前に正常に選択されたアイテムをリセットします。

## 引数

- `MoveIntoID` — シリアル宛先、backpack またはセット名 AddObject。 0 という数字は地球を意味します。 self ではなく backpack を使用します: この低レベルの引数は、self をキャラクターの serial に解決します。
- `X` — コンテナの場合 — ガンプ内に置きます (-1/65535 自動的に)。地球のために - 世界X。
- `Y` — コンテナの場合 — ガンプ内に置きます (-1/65535 自動的に)。地球のために - 世界Y。
- `Z` — 高さをリセットします。コンテナ内では通常 0、地上では実際の Z 点です。

## 戻り値

int 1 - リセットが送信され、カーソルはドロップ済みとマークされます。 0 - 成功した DragItem がありません。カーソルが変更されているかアクセスできないか、割り当てが無効です。メタデータ object?互換性によってこの結果は変わりません。量やserialではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- 4 つの引数はすべて必須です。このオプションはアイテムを再取得しません。 Drop と MoveItem は完全なキャリーオーバー serial を実行します。
- 保持しているのがこのランタイムに記憶されている項目であることが確認されます。他人が持って行った物や手で持った物は、誤って落としてはいけません。
- 送信後、キャプチャメモリはクリアされます。 GrabDelay を設定すると、スクリプト フローに一時停止が追加されます。復帰後にサーバー障害が発生する可能性があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。自動バックパックスペース - 直接スクリプト

**引数と実行の流れ：**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- キャプチャが成功したことはリリース前に検証されます。

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。胸部内部の空間 - スクリプト機能

**引数と実行の流れ：**

- チェストは AddObject 経由で指定されます。 X=60/Y=70 — ガンプの座標。
- amount=10 は Drag を参照し、DropItem には独自の数量がありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。キャラクターの下の地面に配置 - シナリオクラス

**引数と実行の流れ：**

- MoveIntoID=0 は明らかに土地を選択します。
- X/Y/Z はワールド ポイントであり、コンテナの座標ではありません。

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
