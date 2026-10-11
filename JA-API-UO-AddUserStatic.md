[Українська](API-UO-AddUserStatic) · [Русский](RU-API-UO-AddUserStatic) · [English](EN-API-UO-AddUserStatic) · [Deutsch](DE-API-UO-AddUserStatic) · [Français](FR-API-UO-AddUserStatic) · [Italiano](IT-API-UO-AddUserStatic) · [Español](ES-API-UO-AddUserStatic) · [繁體中文](ZH-TW-API-UO-AddUserStatic) · [日本語](JA-API-UO-AddUserStatic) · [한국어](KO-API-UO-AddUserStatic)

# UO.AddUserStatic

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、パスファインダーによるローカル障害物チェックに使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、従来の値が保持され、パスファインダーに静的値が追加されません。

## 引数

- `StaticItem` — 数値 graphic または従来のテキスト値。
- `WorldNum` - 記録またはローカル静的カードのインデックス。
- `graphic` — ID `0` から `65535` までの静的。
- `z` — 高さ。パスファインダーに追加される場合、値は符号付きの byte の範囲に制限されます。
- `hue` - hue;追加する場合は`0`～`65535`の範囲に限定されます。
- `map` — マップインデックス。マネージャー処理の場合、範囲は`0`–`255`に制限されます。
- `x` — 世界のX ユーザー統計。 int。マネージャーは、現在ロードされているマップ内の座標を受け入れます。
- `y` — 世界のY ユーザー統計。 int。マネージャーは、現在ロードされているマップ内の座標を受け入れます。

## 戻り値

作成したエントリのポジティブ ID。 6 パラメーター形式の場合、負の `graphic`、`x`、`y`、または `map`、および `65535` 上の `graphic` は、`-1` になります。 ID は、`UO.UserStaticExists`、`UO.RemoveUserStatic` に渡すことも、レガシー レコードの確認/削除に使用することもできます。返された ID 自体は、静的がサーバー上で表示または適用されることを確認するものではありません。

## 動作

- - `UO.AddUserStatic('tree', 0)` - `tree` は数値ではないため、元の値のペアを実行時状態のレガシー レコードとして保存します。パスファインダーは使用しません。
- 数値 graphic を使用した 2 つのパラメーター呼び出しは、その graphic のスタティックを、キャラクターの `z` と hue `0` を使用してキャラクターの現在の座標に追加します。
- 6 つのパラメーターの呼び出しでは、指定された graphic、座標、高度、hue、および地図を使用して静的データが追加されます。パスファインディングでは、アクティブなマップ上で、クライアント タイルデータの graphic フラグに従ってのみ考慮されます。

これらのエントリはスクリプト クライアントに対してローカルです。ゲーム オブジェクトの作成、ネットワーク リクエストの作成、シャード データの変更は行いません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ペアをレガシー データとして保存します。テキスト StaticItem はパスファインダーの障害物にはなりません。 - 直接スクリプト

**引数と実行の流れ：**

- ペアをレガシー データとして保存します。テキスト StaticItem はパスファインダーの障害物にはなりません。

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

### 2。現在のマップ上のキャラクターの位置に数値 graphic が追加されます。 - スクリプト機能

**引数と実行の流れ：**

- 現在のマップ上のキャラクターの位置に数値 graphic が追加されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

### 3。ローカル静的 graphic を指定された位置と指定されたマップに明示的に追加します。 - スクリプトクラス

**引数と実行の流れ：**

- ローカル静的 graphic を指定された位置と指定されたマップに明示的に追加します。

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```
