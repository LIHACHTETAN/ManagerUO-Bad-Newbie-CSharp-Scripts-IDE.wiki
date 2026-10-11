[Українська](API-UO-WearItem) · [Русский](RU-API-UO-WearItem) · [English](EN-API-UO-WearItem) · [Deutsch](DE-API-UO-WearItem) · [Français](FR-API-UO-WearItem) · [Italiano](IT-API-UO-WearItem) · [Español](ES-API-UO-WearItem) · [繁體中文](ZH-TW-API-UO-WearItem) · [日本語](JA-API-UO-WearItem) · [한국어](KO-API-UO-WearItem)

# UO.WearItem

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.WearItem(object? arg0, object? arg1);
```

選択したアイテムをキャラクターのナンバーレイヤーに装備します。

## 引数

- `layer` - レイヤー番号。たとえば、1 - 右手、2 - 左手。 Equip と Unequip は、「Rhand」などのレイヤー名も受け入れます。 WearItem はナンバーレイヤーを使用します。レイヤーはアイテムのウェアラブルレイヤーと一致する必要があります。 graphic でも ID でもありません。
- `Layer` - レイヤー番号。たとえば、1 - 右手、2 - 左手。 Equip と Unequip は、「Rhand」などのレイヤー名も受け入れます。 WearItem はナンバーレイヤーを使用します。レイヤーはアイテムのウェアラブルレイヤーと一致する必要があります。 graphic でも ID でもありません。
- ロードされた特定のものの `id` - ID: 整数、16 進文字列、「lasttarget」または名前 AddObject。これはtypeではありません。 0x0F5Eが最初にgraphicの剣を探し、IDがそれを入手する例。
- ロードされた特定のものの `ObjID` - ID: 整数、16 進文字列、「lasttarget」または名前 AddObject。これはtypeではありません。 0x0F5Eが最初にgraphicの剣を探し、IDがそれを入手する例。

## 戻り値

数値フラグ int: 1 (条件が満たされた) - ローカル操作が受け入れられ、0 (条件が満たされていない) - 拒否。これはサーバーの確認、ID、数量ではありません。後でサーバーに障害が発生する可能性があります。回答後、実機を確認してください。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- アイテムをロードし、フリーハンドでドラッグする必要があります。取り外す場合は、実際のバックパック self が必要です。スペアの GrabBag は使用されません。不明なもの、壊れたもの、不適切なものは拒否されます。他の人のアイテムは、UnequipItems から削除することはできません。セットはアトミックなトランザクションではありません。
- EquipItems/UnequipItems は、受け入れられた操作の後、次の要素の前に DressSpeed を適用します。 Disarm/Undress - 各占有レイヤー後。キャリーが受け入れられた場合、引き出しはさらに DropDelay を尊重します。他のランタイムの同じ設定は変更されません。高速化はサーバーの制限をオーバーライドしません。
- 不正な呼び出し形式、不明なレイヤー名、または数値に変換できない値により、0 ではなくスクリプト エラーが発生する可能性があります。機器のスナップショットには、すでにロードされているデータのみが含まれます。アシスタントでは、ChangeAndConfirm レイヤー=1 が右手です。別のこととして、実際のレイヤーを渡します。
- [UO.EquipItems](JA-API-UO-EquipItems) · [UO.UnequipItems](JA-API-UO-UnequipItems) · [UO.DressSpeed](JA-API-UO-DressSpeed) · [UO.DropDelay](JA-API-UO-DropDelay) · [UO.ObjAtLayerEx](JA-API-UO-ObjAtLayerEx)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 WearItem - 選択された 1 つのアイテムまたはレイヤー - 直接スクリプト

**引数と実行の流れ：**

- まず、ゲーム内で適切なアイテムを選択します: lasttarget - その ID。 Equip/WearItem の例では、1 レイヤーにはオフハンド武器が必要です。 Unequip(1) は右手を削除します。 Disarm/Undress は独自の固定レイヤーで動作します。拒否後の自動再実行はありません。

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.WearItem(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 WearItem - 2 つの項目と保存済み ID - スクリプト関数

**引数と実行の流れ：**

- 装備方法は、0x0F5Eは剣の例、0x1B76は盾の例です。 FindType はバックパックに積まれているアイテムの中からそれらを探し、ASC は返されたヘックスをID に変換します。削除の場合、自身の現在のレイヤーが読み取られます。必要な項目が利用できない場合、スクリプトは終了します。アレイには 2 つの ID が格納されます。各項目は完全に転送されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.WearItem(1, first);
    var secondOk = UO.WearItem(2, second);
    return firstOk != 0 && secondOk != 0;
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 WearItem - 待ち時間を制限した全機能 - スクリプト クラス

**引数と実行の流れ：**

- ChangeAndConfirm はコマンドを 1 回実行します。次に、100 ミリ秒の一時停止を挟んで、実際の状態を最大 20 回チェックします。 1 - チェックは予期した状態を確認しました。 0 - 失敗または待機期限が切れました。これはヘルパーの結果であり、新しい組み込みコマンドではありません。オペレーション自体の呼び出しにも時間がかかる場合があります。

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.WearItem(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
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
