[Українська](API-UO-DressSavedSet) · [Русский](RU-API-UO-DressSavedSet) · [English](EN-API-UO-DressSavedSet) · [Deutsch](DE-API-UO-DressSavedSet) · [Français](FR-API-UO-DressSavedSet) · [Italiano](IT-API-UO-DressSavedSet) · [Español](ES-API-UO-DressSavedSet) · [繁體中文](ZH-TW-API-UO-DressSavedSet) · [日本語](JA-API-UO-DressSavedSet) · [한국어](KO-API-UO-DressSavedSet)

# UO.DressSavedSet

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.DressSavedSet();
```

名前なしで UO.SetDress() を呼び出して保存した服のセットを復元します。

## 引数

パラメータはありません。

## 戻り値

実際、数値フラグ int: 1 (条件が満たされた) - 必要なリクエストがすべてローカルで受け入れられるか、必要なレイヤーがすでに一致しています。 0 (条件が満たされていない) - ダイヤルなし、接続なし、または少なくとも 1 つの要求が拒否されました。登録object?これは int を許可します。 ID、着用アイテム数、サーバー確認ではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- 服装: レイヤー3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器: 1 と 2 のみ。髪、ひげ、バックパック、動物、銀行はこれらのセットには含まれません。
- すでにロードされている特定のserial は独自のレイヤーに記録されます。同じ名前を再度保存すると、エントリが置き換えられます。空のレイヤーも意味があります。復元すると、対応する占有レイヤーが独自のバックパックに解放されます。したがって、完全に空のセットを保存すると、そのレイヤーからオブジェクトが削除されます。
- セットは実行時の状態で保存されます。呼び出し自体はファイルを作成せず、セットが別のプロファイルまたは新しいランタイムに転送されることを保証しません。まず、目的のセットを使用済みの状態で保存します。クライアントの一般的な状態のロード/保存は別のメカニズムです。
- 現在と保存されたものとの完全一致 ID 繰り返し使用/育成することなくスキップされました。不足している商品を類似商品と交換することはできません type。 1 つの操作が失敗しても、成功した操作がキャンセルされることはなく、他の操作の試みが妨げられることもありません。自動ロールバックはありません。接続とロードされたものが必要です。取り外すと本物のバックパックになります。
- UO.Set("equipfordress", 0) はアイテムの使用要求を選択します (初期モード)。ゼロ以外の値 - ピックアップ/装備。目的のウェアラブル レイヤーは両方のモードでチェックされます。すでに着用しているアイテムを繰り返し使用しても切り替えることはできません。 DressSpeed はリクエストが受け入れられた後に有効となり、撤回はさらに DropDelay を考慮します。
- Dress と Arm は失敗しても null を返します。リクエストが受け入れられたというメッセージは、サーバーによる確認を意味するものではありません。継続が着用に依存する場合は、限定的な期待を持って実際のレイヤーを確認してください。
- [UO.SetDress](JA-API-UO-SetDress) · [UO.Dress](JA-API-UO-Dress) · [UO.DressSavedSet](JA-API-UO-DressSavedSet) · [UO.SetArm](JA-API-UO-SetArm) · [UO.Arm](JA-API-UO-Arm) · [UO.DressSpeed](JA-API-UO-DressSpeed)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接使用 - 直接スクリプト

**引数と実行の流れ：**

- 必要なセットは、同じ実行時状態で以前に保存する必要があります。各復元の直前に SetDress/SetArm を呼び出さないでください。これにより、ターゲットが現在の項目で上書きされます。

```csharp
return UO.DressSavedSet();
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
    return UO.DressSavedSet();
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

        if (!(Truth(UO.DressSavedSet())))
        {
            return 0;
        }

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
