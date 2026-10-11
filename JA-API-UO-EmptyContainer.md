[Українська](API-UO-EmptyContainer) · [Русский](RU-API-UO-EmptyContainer) · [English](EN-API-UO-EmptyContainer) · [Deutsch](DE-API-UO-EmptyContainer) · [Français](FR-API-UO-EmptyContainer) · [Italiano](IT-API-UO-EmptyContainer) · [Español](ES-API-UO-EmptyContainer) · [繁體中文](ZH-TW-API-UO-EmptyContainer) · [日本語](JA-API-UO-EmptyContainer) · [한국어](KO-API-UO-EmptyContainer)

# UO.EmptyContainer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

チェスト、バッグ、死体の直接の中身をすべて指定されたコンテナに移します。最初のパラメータは常にミリ秒単位の遅延です。ソースが指定されていない場合は、ローカル スコープが表示されます。ソース コンテナを選択します。デフォルトの宛先は現在のキャラクターのバックパックです。

## 引数

- `delay` — 最初に必要なパラメータ: 転送間の遅延 (ミリ秒単位)。たとえば、350 - 0,35 秒です。整数値が使用されます。マイナスのものは 0 に減ります。 GrabDelay はこの遅延に個別に追加されません。最後の一時停止は、次の行が最後のリクエストを追い越さないように保存されます。
- `source` — 2 番目のオプションのパラメータ: ソースコンテナの serial、数値/16 進文字列、または保存されたオブジェクト名。 lastobject、lastcontainer、lasttarget、lastcorpse、backpack/myがサポートされています。パラメータが欠落しているか、0 に等しい場合は、十字線が表示されます。コンテナアイテムまたは死体を選択します。 Esc はアクションをキャンセルします。
- `destination` - 3 番目のオプションのパラメーターは、serial、または宛先コンテナーの保存された名前です。 backpack/self/my キャラクターのバックパックを選択します。 receiving/catchbag インストールされている SetCatchBag コンテナ (インストールされていない場合はバックパック) を選択します。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus は、アクセス可能なコンテナーに解決される場合に有効です。不明なエイリアスまたは未設定のエイリアスではエラーが発生します。パラメータが指定されていない場合は、バックパックが使用されます。 receiving コンテナ設定によってこの選択は変更されません。宛先は存在し、送信元とは異なる必要があります。 Ground/0 は、ここでは有効な宛先コンテナではありません。

## 戻り値

int: ソースが空ではなく、選択された各直接アイテムに対して転送リクエストを送信できる場合は、1。 0 ソースが空、スコープがキャンセルされた、宛先が正しくない、ダウンロード タイムアウト、または部分的/完全な送信失敗の場合。これはクライアントのリクエストの結果であり、サーバーによって空になることが確認されたことを保証するものではありません。

## 動作

- 正確な形式: EmptyContainer(遅延)、EmptyContainer(遅延、ソース)、EmptyContainer(遅延、ソース、宛先)。ゲームチャットでは、標準の接頭辞: ,emptycontainer 350; を使用してチャットします。スクリプトより: UO.EmptyContainer(350)。
- 照準を合わせる場合、コマンドは選択、キャンセル、または緊急停止を待ちます。クライアントはイメージとネットワークを更新し続けます。 Esc はキャリーを送信せず、古いオブジェクトを使用せず、0 を返します。この選択を別のサイトに置き換えた場合も、アクションはキャンセルされます。
- コンテンツがまだダウンロードされていない場合、クライアントはソースを開き、サーバーが応答するまで 3000 ミリ秒まで待機します。クライアントから隠蔽されたコンテンツは、サーバー データを取得しない限り転送できません。チェストにアクセスできない/遠すぎる場合、またはサーバーが禁止されている場合は、別のコンテナを選択するのではなく失敗します。
- データを受信後、直接項目のリストが作成されます。各スタックは、一度に 1 つのキャプチャとリセットのリクエストで全体が移行されます。密閉されたバッグを丸ごと持ち運べます。その内容は個別に検索されません。後で追加された新しい項目は現在のリストには含まれていません。
- 各リクエストの前に、アイテムが元のコンテナ内にまだあるかどうかが再チェックされます。コンテナをそれ自体またはその子の中にネストすることはできません。カーソルが別の項目で占有されている場合、コマンドはユーザーに代わってカーソルをリセットしません。
- 宛先コンテナがなくなってもバックパックでは置き換えられません。 1 という結果は、サーバーがすべてのアクションを受け入れたことを意味するものではありません。必要に応じて、サーバーを更新した後に内容を確認してください。緊急停止により待機が中断されます。すでに送信されたアクションはロールバックされません。
- 不明な保存名または無効な引数形式により、0 が返されるのではなく、API エラーが発生します。これを有効な serial 欠落オブジェクトと区別してください。この場合、操作は 0 を返します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。照準器付きのチェストまたは死体を選択してバックパックに転送 - 直接スクリプト

**引数と実行の流れ：**

- 唯一のパラメータ late=350 は、間隔 350 ミリ秒を指定します。ソースが欠落しているため、十字線が表示されます。
- 宛先も欠落しています。中身はキャラクターのバックパックに移動します。その中にある 1 つのアイテムだけでなく、コンテナ/死体自体を選択してください。
- 送信すると、1 または 0 が受信されます。 0 の意味は、キャンセル、空虚、失敗を組み合わせたものです。詳細は誌面もご覧ください。

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。有名なチェストからスコープなしのバックパックまで - スクリプト機能

**引数と実行の流れ：**

- 遅延=350;ソースはチェストの実際の serial です。おおよその ID をあなたのものに置き換えてください。光景は現れない。
- 3 番目のパラメータは指定されていないため、destination=backpack になります。すべてのタイプの直接アイテムとフルスタックがキャリーオーバーに含まれます。
- Print は、項目数やサーバーの確認ではなく、クライアントの送信結果を印刷します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

### 3。選択した 2 つのコンテナ間 - スクリプト クラス

**引数と実行の流れ：**

- AddObject にパラメータを 1 つ指定すると、オブジェクトを選択するよう求められ、その名前が保存されます。 2 つの選択は順番に行われます。
- U EmptyContainer delay=350;ソース=ソース_バッグ;目的地=目的地_バッグ。 3 番目のパラメーターは、バックパックではなく特定のバッグを指定します。
- 名前は異なるコンテナーを参照する必要があります。キャンセルされた AddObject は、その名前の以前の意味を削除するため、古いバッグが誤って使用されることはありません。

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

### 4。最後に開いたコンテナから特定のチェストまで - 直接スクリプト

**引数と実行の流れ：**

- 遅延=500 — 0.5 秒間隔。 source=lastcontainer - このクライアントのサーバーによって開かれた最後のコンテナ。
- 目的地 - 胸の明示的な ID;例を置き換えます。 lastcontainer と lastobject は異なる意味を持ち、最後に開かれたコンテナと最後に使用されたオブジェクトです。
- 開始する前に、最後に開いたソースが必要なものであることを確認してください。キャリーは、ネストされたバッグを再帰的に開きません。

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

### 5。ソースを視覚的に選択し、宛先を事前に指定 - スクリプト機能

**引数と実行の流れ：**

- 遅延=350; source=0 は、3 番目のパラメーターを渡す機能を保持しながら、スコープを具体的に呼び出します。
- destination=storage は、以前に保存されたチェストを指します。ソースを選択すると、コンテンツがそこに転送されます。
- Esc は、ラップせずに send=0 を返します。ストレージが不明であるか、存在しない場合、別のコンテナは自動的に選択されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```
