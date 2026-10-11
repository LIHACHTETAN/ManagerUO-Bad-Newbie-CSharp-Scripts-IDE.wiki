[Українська](API-UO-Drag) · [Русский](RU-API-UO-Drag) · [English](EN-API-UO-Drag) · [Deutsch](DE-API-UO-Drag) · [Français](FR-API-UO-Drag) · [Italiano](IT-API-UO-Drag) · [Español](ES-API-UO-Drag) · [繁體中文](ZH-TW-API-UO-Drag) · [日本語](JA-API-UO-Drag) · [한국어](KO-API-UO-Drag)

# UO.Drag

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

特定の項目をカーソルに移動します。別の 4 つの引数フォームを使用して、Windows ウィンドウ内でマウスをドラッグします。

## 引数

- `id` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `amount` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。存在しない場合は、0 に相当します。
- `timeout` - オプションの 3 番目の引数: 指定されたミリ秒数まで監視可能な Picking を待ちます。デフォルトは 0 です。負の値は 0 に相当します。
- `fromX` — 4 つの int 形式のみ: クライアント ウィンドウのピクセル単位のマウスの最初の X。
- `fromY` — クライアント ウィンドウ ピクセルの初期マウス Y。
- `toX` — マウスの末尾の X をピクセル単位で表します。
- `toY` — マウスの末尾の Y をピクセル単位で表します。

## 戻り値

1..3 int 引数の場合: 1 — リフト要求はクライアントによって受け入れられました (タイムアウト > 0 では、ビジー カーソルも観察されました)。 0 — リフトが拒否されたか、タイムアウトが経過しました。 4 つの引数が null の場合、戻り値はありません。これはID のアイテムではありません。

## 動作

- ゲーム転送の場合、推奨される形式は id[,amount[,timeout]] の後に DropItem または 1 つの MoveItem が続く形式です。
- fromX/fromY/toX/toY フォームは、Windows のマウス イベント (移動、押し、移動、解放) を使用します。サーバーの確認はなく、ウィンドウの実際のコンテンツ/フォーカスに依存します。
- カーソルがビジー状態であっても、宛先への転送が成功したことにはなりません。キャプチャとリリースは別のアクションです。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。スタック全体を取り出してバックパックに入れます - 直接スクリプト

**引数と実行の流れ：**

- 戦利品 - serial から AddObject。 amount=0 はスタック全体を意味します。 -1/-1 はガンプ内の自動配置を設定します。
- DropItem は同じランタイムのキャプチャを終了します。 1 つは、サーバーの確認ではなく、リクエストが送信されたことを意味します。

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。待機を制限してスタックの一部を取得 - スクリプト関数

**引数と実行の流れ：**

- amount=10 — 1 つのスタックで最大 10 ユニットまで。タイムアウト=500ミリ秒。
- 44/55 - 地図ではなく、バックパック内の座標。アイテムを取得できない場合、DropItem は呼び出されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。握る前に忙しい手をチェックする - スクリプトクラス

**引数と実行の流れ：**

- 1 つの引数 Drag はスタック全体とタイムアウト = 0 を意味します。
- Picking はクライアントの共有カーソルをチェックします。 2 つの独立した移行を同時に実行しないでください。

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。 4 つのマウス座標 - 直接スクリプト

**引数と実行の流れ：**

- これらはウィンドウ ピクセルです: 開始 (100,120)、終了 (260,180)。 serial、量、タイムアウトはありません。
- 必要な要素がこれらの場所にある場合にのみ使用してください。オブジェクトの場合は、serial によるアドレス指定の方が信頼性が高くなります。

```csharp
UO.Drag(100, 120, 260, 180);
```
