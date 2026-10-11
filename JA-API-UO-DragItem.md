[Українська](API-UO-DragItem) · [Русский](RU-API-UO-DragItem) · [English](EN-API-UO-DragItem) · [Deutsch](DE-API-UO-DragItem) · [Français](FR-API-UO-DragItem) · [Italiano](IT-API-UO-DragItem) · [Español](ES-API-UO-DragItem) · [繁體中文](ZH-TW-API-UO-DragItem) · [日本語](JA-API-UO-DragItem) · [한국어](KO-API-UO-DragItem)

# UO.DragItem

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.DragItem(object? arg0, object? arg1);
```

特定のアイテムを選択し、それをこのランタイム DropItem のために記憶します。

## 引数

- `ObjID` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `Count` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。

## 戻り値

int 1 — クライアントは上昇を受け入れました。 0 - アイテムが見つからないか、PickUp が拒否されました。互換性メタデータ object?任意の結果タイプを意味するものではありません。ここはserialではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- 両方の引数が必要です。確認を待つ組み込み機能はありません。形式 Drag(id,amount,timeout) は、ローカル Picking の待機を追加します。
- キャプチャが成功したら、アクション DropItem を完了します。マウスで手動で選択した項目は、このランタイムの DragItem メモリを設定しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。スタック全体を引き上げる - 直接スクリプト

**引数と実行の流れ：**

- ObjID=loot via AddObject、Count=0 はスタック全体です。
- 2番目のチームは同じ拾ったアイテムをドロップします。

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 5つのユニットを上げる - スクリプト機能

**引数と実行の流れ：**

- ObjID を serial に置き換えます。 Count=5 は、同じスタックのユニットを指します。
- 場所44/55はバックパックガンプ内にあります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。失敗したキャプチャを表示 - スクリプト クラス

**引数と実行の流れ：**

- picked — int 1/0.
- キャプチャが失敗した後は DropItem を呼び出さないでください。カーソルは別のアクティビティに属している可能性があります。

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
