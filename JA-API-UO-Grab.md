[Українська](API-UO-Grab) · [Русский](RU-API-UO-Grab) · [English](EN-API-UO-Grab) · [Deutsch](DE-API-UO-Grab) · [Français](FR-API-UO-Grab) · [Italiano](IT-API-UO-Grab) · [Español](ES-API-UO-Grab) · [繁體中文](ZH-TW-API-UO-Grab) · [日本語](JA-API-UO-Grab) · [한국어](KO-API-UO-Grab)

# UO.Grab

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

## 引数

- `id` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `item` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `ObjID` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `amount` - フォーム内 2..4 - 最初の引数として数量、次に品目。 0 は、ルール MoveItem に従ったスタック全体を意味します。 Grab(item) フォームで順序を変更しないでください。
- `Count` - フォーム内 2..4 - 最初の引数として数量、次に品目。 0 は、ルール MoveItem に従ったスタック全体を意味します。 Grab(item) フォームで順序を変更しないでください。
- `container` - フォーム 3/4 のみ: 明示的な割り当て。それがない場合 - 状態。ReceivingContainer、>0、それ以外の場合はbackpack。目的地の行 self/my/backpack はバックパックを意味します。 ground - 地面。
- `timeout` - 4 form only, milliseconds. CompactMoveItem に送信され、確認を待っています。座標 ground は self、コンテナ - 0xFFFF/0xFFFF/0 から取得されます。

## 戻り値

数値フラグ int: 1 — インタラクティブな選択が受け入れられたか、選択されたフォームに従って転送が受け入れ/確認されました。 0 - 失敗/適切なアイテムがありません。引数のない結果は、項目がすでに転送されたことを意味するものではありません。

## 動作

- CompactGrab は、歴史的な形式 Grab(アイテム)=1 ユニットを保持します。タイムアウトのないフォームは、確認待機を強制せずに CompactMoveItem を使用します。タイムアウトのあるフォームでは、UO.Wait=true が指定されます。
- シリアル 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、スタック量、および現在のコンテナーが結果に影響します。 3 つまたは 4 つの引数はドロップ座標ではありません。
- amount<=0 はスタック全体を要求します。タイムアウトのあるフォームでは、負の一時停止は 0 になりますが、少なくとも 1 つのローカル チェックが実行されます。チェック UO.Wait(10) の間。部分的な転送は初期数量の減少によって確認され、完全な転送は割り当ておよびground X/Y/Z によって確認されます。これは世界の状況を観察したものであり、ID リクエストからの新しいプロトコル応答ではありません。すでに適切な状態であれば、すぐに 1 を与えることができます。リクエストがすでに送信されている場合でも、タイムアウトにより 0 が返されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- CompactGrab は、歴史的な形式 Grab(アイテム)=1 ユニットを保持します。タイムアウトのないフォームは、確認待機を強制せずに CompactMoveItem を使用します。タイムアウトのあるフォームでは、UO.Wait=true が指定されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- シリアル 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、スタック量、および現在のコンテナーが結果に影響します。 3 つまたは 4 つの引数はドロップ座標ではありません。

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
