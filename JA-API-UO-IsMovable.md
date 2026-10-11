[Українська](API-UO-IsMovable) · [Русский](RU-API-UO-IsMovable) · [English](EN-API-UO-IsMovable) · [Deutsch](DE-API-UO-IsMovable) · [Français](FR-API-UO-IsMovable) · [Italiano](IT-API-UO-IsMovable) · [Español](ES-API-UO-IsMovable) · [繁體中文](ZH-TW-API-UO-IsMovable) · [日本語](JA-API-UO-IsMovable) · [한국어](KO-API-UO-IsMovable)

# UO.IsMovable

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.IsMovable(object? arg0);
```

クラシック UO 選択ルールを使用して、既知のアイテムの移植性のローカルな兆候をチェックします。

## 引数

- `ObjID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。

## 戻り値

int 1 - アイテムは削除されず、マルチでも、地面上のアイテムのローカル重量/移動可能ルールによってブロックされません。 int 0 - mobile、複数の不明/削除されたオブジェクト、または地上にブロックされたオブジェクト。 1 は、Drag/MoveItem の成功を保証しません。範囲、アクセス、カーソル状態、および最終的なサーバーの決定は個別にチェックされます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- 地上では、タイルデータ エントリの重みが 90 より大きく、Movable サーバー フラグが欠落している場合、アイテムはロックされているとみなされます。 90 以下の重量にはこのフラグは必要ありません。
- コンテナ内では、地面にあるアイテムをブロックするというルールは適用されません。ここでのタイルデータの重みはサービス属性であり、GetQuantity やキャラクターの現在の重みではありません。
- 他の顧客向けドキュメントには、異なる重量の説明が記載されている場合があります。これは、このクライアントの実際のルール GameActions.PickUp を説明します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。移動せずに最後の項目を確認する - 直接スクリプト

**引数と実行の流れ：**

- item — 最後に使用したアイテムの serial。可動の数はその量ではない。
- この例では何も取得せず、サーバーに何も送信しません。

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

### 2。符号と距離を個別に推定 - スクリプト関数

**引数と実行の流れ：**

- 地上のアイテムの場合、GetDistance はクライアントの既知の範囲を示します。
- 可動=1でもアイテムが遠すぎる可能性があります。肯定的な結果は、サーバーからの転送の許可を示しているわけではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。見つかったスタック全体を確認する - スクリプト クラス

**引数と実行の流れ：**

- FindType は、バックパック内の任意の色の serial ゴールドを 1 つ選択します。
- IsMovable はアイテム全体をチェックします。 GetQuantity はユニット数を個別に読み取ります。結果 IsMovable はこのカウンターを置き換えません。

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
