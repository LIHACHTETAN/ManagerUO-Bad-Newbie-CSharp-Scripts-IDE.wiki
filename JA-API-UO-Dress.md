[Українська](API-UO-Dress) · [Русский](RU-API-UO-Dress) · [English](EN-API-UO-Dress) · [Deutsch](DE-API-UO-Dress) · [Français](FR-API-UO-Dress) · [Italiano](IT-API-UO-Dress) · [Español](ES-API-UO-Dress) · [繁體中文](ZH-TW-API-UO-Dress) · [日本語](JA-API-UO-Dress) · [한국어](KO-API-UO-Dress)

# UO.Dress

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Dress(object? arg0);
```

以前に保存した名前付き衣類セットを復元します。

## 引数

- `name` — 「travel」や「battle」などのセットの文字列名。名前では大文字と小文字が区別されません。衣服と武器のセットは別々に保存されます。両方に同じ名前を使用できます。これは ID のものやファイル名ではありません。 SetDress のみが名前の不在を許可します。その場合、DressSavedSet/EquipDressSet に対して別のセットが記録されます。

## 戻り値

void - 値なし。別の回線で電話してください。結果を割り当てたり、true と比較したりしないでください。保存および削除すると、機器ではなくエントリが変更されます。

## 動作

- 服装: レイヤー3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器: 1 と 2 のみ。髪、ひげ、バックパック、動物、銀行はこれらのセットには含まれません。
- すでにロードされている特定のserial は独自のレイヤーに記録されます。同じ名前を再度保存すると、エントリが置き換えられます。空のレイヤーも意味があります。復元すると、対応する占有レイヤーが独自のバックパックに解放されます。したがって、完全に空のセットを保存すると、そのレイヤーからオブジェクトが削除されます。
- セットは実行時の状態で保存されます。呼び出し自体はファイルを作成せず、セットが別のプロファイルまたは新しいランタイムに転送されることを保証しません。まず、目的のセットを使用済みの状態で保存します。クライアントの一般的な状態のロード/保存は別のメカニズムです。
- 現在と保存されたものとの完全一致 ID 繰り返し使用/育成することなくスキップされました。不足している商品を類似商品と交換することはできません type。 1 つの操作が失敗しても、成功した操作がキャンセルされることはなく、他の操作の試みが妨げられることもありません。自動ロールバックはありません。接続とロードされたものが必要です。取り外すと本物のバックパックになります。
- UO.Set("equipfordress", 0) はアイテムの使用要求を選択します (初期モード)。ゼロ以外の値 - ピックアップ/装備。目的のウェアラブル レイヤーは両方のモードでチェックされます。すでに着用しているアイテムを繰り返し使用しても切り替えることはできません。 DressSpeed はリクエストが受け入れられた後に有効となり、撤回はさらに DropDelay を考慮します。
- Dress と Arm は失敗しても void を返します。リクエストが受け入れられたというメッセージは、サーバーによる確認を意味するものではありません。継続が着用に依存する場合は、限定的な期待を持って実際のレイヤーを確認してください。
- [UO.SetDress](JA-API-UO-SetDress) · [UO.Dress](JA-API-UO-Dress) · [UO.DressSavedSet](JA-API-UO-DressSavedSet) · [UO.SetArm](JA-API-UO-SetArm) · [UO.Arm](JA-API-UO-Arm) · [UO.DressSpeed](JA-API-UO-DressSpeed)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接使用 - 直接スクリプト

**引数と実行の流れ：**

- 必要なセットは、同じ実行時状態で以前に保存する必要があります。各復元の直前に SetDress/SetArm を呼び出さないでください。これにより、ターゲットが現在の項目で上書きされます。

```csharp
UO.Dress("travel");
```

### 2。名前とクエリモード - スクリプト関数

**引数と実行の流れ：**

- ゼロ以外の equipfordress はピックアップ/装備を選択します。 350 — ミリ秒 DressSpeed。これらの設定は、例の後も実行時に残ります。脱着と着用はサーバーによって決定されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

### 3。完全なヘルパー スクリプト - スクリプト クラス

**引数と実行の流れ：**

- lasttarget — ID 以前に保存されたセットに含める必要があるもの。コントロール層 3 は靴、1 は右手を意味します。 AwaitSlot は、100 ミリ秒の一時停止で20 までのチェックを行い、コマンドを繰り返しません。これにより、セット全体ではなく、選択した項目のみが確認されます。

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
