[Українська](API-UO-FindCount) · [Русский](RU-API-UO-FindCount) · [English](EN-API-UO-FindCount) · [Deutsch](DE-API-UO-FindCount) · [Français](FR-API-UO-FindCount) · [Italiano](IT-API-UO-FindCount) · [Español](ES-API-UO-FindCount) · [繁體中文](ZH-TW-API-UO-FindCount) · [日本語](JA-API-UO-FindCount) · [한국어](KO-API-UO-FindCount)

# UO.FindCount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

ID が渡された場合、指定されたスタック内の 1 の数を読み取ります。引数のない形式は、最後の検索のオブジェクトの数という別の意味を保持します。

## 引数

- `id` — 特定のオブジェクトのシリアル/ID: int、10 進数/16 進数の文字列、またはセットエイリアス self、backpack、lasttarget、lastobject または名前 AddObject。これはgraphic/typeではありません。オプションの引数。 ID が渡されると、この特定のアイテムの現在の金額が読み取られます。 finditem エイリアスは、最初の検索結果を明示的に選択します。引数を指定しないと、見つかったオブジェクトの数が返されます。

## 戻り値

int: FindCount(id) — 指定されたスタック内のユニットの数 (Amount);通常の単一アイテムの場合は 1、不明または削除されたアイテム、誤ったエイリアス、またはモバイルの場合は 0 となります。 ID のない FindCount() は、最後の検索でのオブジェクトの数です。Amount に関係なく、1 つのスタックが 1 つのオブジェクトとみなされます。たとえば、20、50、100 の 3 つのスタック: FindCount()=3、FindCount(2 番目のスタックのID)=50、FindFullQuantity()=170。

## 動作

- FindCount(id) は GetQuantity(id) の読み取りと同等で、検索はトリガーされず、FindItem/FindCount()/FindFullQuantity/GetFoundItems は変更されません。
- ID は、type ではなく、特定のアイテムの serial を意味します。数量の変更は、次回 FindCount(id) が呼び出されたときに反映されます。削除されたアイテムの数量は 0 です。別のスタックは自動的に検索されません。
- 引数なしの元の互換性は維持されます。 FindCount() はオブジェクトをカウントします。 FindQuantity() は見つかった 1 つのスタックを読み取り、FindFullQuantity() は最後の検索からのユニットを合計します。
- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 ID による特定のスタック内の数量 - 直接スクリプト

**引数と実行の流れ：**

- id=0x40001234 は、serial スタックの例です。アイテムの ID をあなたのものに置き換えてください。
- 50 ユニットのスタックは 50 を返します。単品 - 1;不明 ID - 0。

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

### 2。アイテムを検索して数量を読み取る - スクリプト関数

**引数と実行の流れ：**

- FindType は、type ゴールド 0x0EED、任意の hue=-1、エリア backpack を受け取り、serial を返します。
- 返された serial 項目は FindCount に渡されます。 type 0x0EED自体はここでは転送できません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。最後のターゲットと保存された名前の数量はシナリオ クラスです。

**引数と実行の流れ：**

- lasttarget はオブジェクトを示す必要があります。 AddObject は、この serial を selected_stack という名前で保存します。
- FindCount は名前を ID に解決し、金額を読み取ります。文字ターゲットが選択されている場合は、0 が返されます。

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。ゴールド検索結果の測定 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED – ゴールド; color=-1 — 任意の hue; backpack - この形式のバックパックの直接の内容のみ FindType。
- int — 見つかった項目/文字の数、0 は一致しませんでした。 1000 ユニットの 1 つのスタックは 1 つのオブジェクトとしてカウントされます。これは単位の合計ではありません。 FindFullQuantity が必要です。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

### 5。項目と単位の比較 - スクリプト機能

**引数と実行の流れ：**

- 間に別の検索が呼び出されるまで、4 つの読み取りすべてが 1 つの検索に属します。
- たとえば、50 の 2 つのスタック: アイテム=2、最初のスタック=50、すべてのユニット=100;最初の ID には、1 つのスタックの一意の ID が含まれます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 6。次の検索まで結果を保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の type は金で、2 番目の 0x0F7A は別のタイプの試薬です。新しいチームは全体的なショットを変更します。
- 保存された番号は最初の検索の番号のままです。 2 番目の読み取り値は、一致しない場合でも試薬に適用されます。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```
