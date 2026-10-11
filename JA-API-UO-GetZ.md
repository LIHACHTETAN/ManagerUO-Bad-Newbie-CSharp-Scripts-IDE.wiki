[Українська](API-UO-GetZ) · [Русский](RU-API-UO-GetZ) · [English](EN-API-UO-GetZ) · [Deutsch](DE-API-UO-GetZ) · [Français](FR-API-UO-GetZ) · [Italiano](IT-API-UO-GetZ) · [Español](ES-API-UO-GetZ) · [繁體中文](ZH-TW-API-UO-GetZ) · [日本語](JA-API-UO-GetZ) · [한국어](KO-API-UO-GetZ)

# UO.GetZ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetZ();
int UO.GetZ(object? arg0);
```

ロードされたオブジェクトまたは現在のキャラクターの Z フィールドを読み取ります。

## 引数

- `id` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。
- `ObjID` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

## 戻り値

int は Z の高さです。未知のオブジェクトの場合は、0 が返されます。ゼロも有効な座標です。高さは負の値にすることもできます。これは機器レイヤーや静的インデックスではありません。

## 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。
- 地面上のキャラクターまたはオブジェクトの場合、これはワールド座標です。コンテナ内のアイテムはガンプ内で X/Y 位置を持ちます。このコマンドは、それらをオーナーのワールド座標に変換しません。
- オブジェクトの現在の座標が読み取られます。保留中のステップは、このコマンドではルート計算に変換されません。

## 例 .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。座標を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 引数のない形式では、現在の文字である self が選択されます。
- 位置には、serial ではなく、Z の高さが含まれます。

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

### 2。選択した文字と比較 - スクリプト関数

**引数と実行の流れ：**

- lasttarget は、地面にロードされたキャラクターまたはアイテムを指す必要があります。
- デルタ — 1 つの軸に沿った差。ルートの長さではありません。値は負の値になる可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。ポイントを覚えて後で比較する - スクリプト クラス

**引数と実行の流れ：**

- id="self" は文字選択の明示的な形式です。 UO.Wait=500 ミリ秒。
- 比較では、Z 軸の変化のみが表示されます。他の軸または回転の変更はここでは考慮されません。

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
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
