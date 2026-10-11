[Українська](API-UO-MassPriceMove) · [Русский](RU-API-UO-MassPriceMove) · [English](EN-API-UO-MassPriceMove) · [Deutsch](DE-API-UO-MassPriceMove) · [Français](FR-API-UO-MassPriceMove) · [Italiano](IT-API-UO-MassPriceMove) · [Español](ES-API-UO-MassPriceMove) · [繁體中文](ZH-TW-API-UO-MassPriceMove) · [日本語](JA-API-UO-MassPriceMove) · [한국어](KO-API-UO-MassPriceMove)

# UO.MassPriceMove

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

ベンダーの在庫で自動価格設定を使用して、1 つの TYPE のアイテムを一括転送できます。ソースは最初の手動転送によって決定されます。各スタックは完全に転送され、1 つのアイテムとみなされます。価格要求の後、クライアントは応答し、それから初めてキューを続行します。

## 引数

- `delay` — 最初のパラメータは、転送リクエスト間の遅延 (ミリ秒単位) で、0 から 2147483647 までの整数です。 350 は 0,35 秒を意味します。 0 では、ゲーム フレームごとに次のキャリーが 1 つだけ送信されます。 GrabDelay には遅延は追加されません。負の値を指定するとモードが無効になり、キューがクリアされます。スイッチをオフにする場合は、明確な UO.MassPriceMove() 表記が推奨されます。
- `quantity` - 2 番目のパラメーターは、最初の手動転送を含む、個々の項目 (アイテム) の合計制限です。中の数量に関係なく、1 スタック/スタックで 1 つのアイテムとみなされます。 50 は、最大 50 スタック全体、または 50 単一アイテムを意味します。スタックはこの制限では分割されません。 0 - すべての適切なアイテム。負の値は許可されません。
- `type` - 3 番目のパラメーターは、アイテム タイプ コード (グラフィック/タイプ)、整数 0..65535、たとえば 0x0EED またはゴールドの場合は文字列 "0x0EED" です。これはserial/ID ではなく、AddObject という名前でもありません。 0は最初の手動転送でタイプを決定します。明示的なタイプの場合、別のタイプをドラッグしてもキューはアクティブになりません。このモードは適切なアイテムを待ち続けます。
- `price` — 4 番目の必須パラメーターは、表示されている完全なアイテム/スタックごとの全体価格 0..2147483647 です。 0 は、無料、シャットダウンなしを意味します。マイナス価格は拒否されます。
- `destination` - 5 番目のオプションのパラメータは、serial、またはベンダーの在庫に保存されているコンテナの名前です。存在しない場合は、手動リセットから取得されます。普通のバックパック、地面にあるチェスト、目的地=0 はここでは逸脱しています。地上で価格を設定することは不可能です。
- `x` — 6 番目のパラメータはベンダーコンテナ内の X です。自動配置の場合は -1 または 65535、それ以外の場合は 0..65535 です。 Y および Z と一緒にのみ示されます。
- `y` - 7 番目のパラメータ - ベンダーコンテナ内の Y: 自動配置の場合は -1/65535、それ以外の場合は 0..65535。 X および Z と一緒にのみ示されます。
- `z` — 8 番目のパラメーターは高さ -128..127、コンテナー内の通常は0 です。明示的な X/Y/Z がない場合、指定された宛先では、-1、-1,0 が使用されます。手動で割り当てる場合、リセットされた場所が取得されます。

## 戻り値

void: 値がありません。 MassPriceMove をアクティブにすると、手動サンプル待機が有効になります。転送メッセージと価格メッセージは、送信されたリクエストを示すものであり、サーバーの受け入れを保証するものではありません。

## 動作

- 0、4、5、または8 引数を含むフォーム。正確な順序: 遅延、数量、type、価格、目的地、x、y、z。部分的な座標トリプルはサポートされていません。
- まずコマンドを呼び出し、次に適切な項目全体を選択してドラッグします。 0 と入力すると TYPE が記憶されます。明示的なタイプは、他のタイプの手動ラップをスキップします。ソースは常に最初の適切な項目から取得されます。
- 数量には最初の手動品目が含まれます。 50 は、スタックの 50 ユニットではなく、100 からの 50 のフルスタックを意味します。 0 - すべての適切な直線オブジェクト。カラーはフィルターされず、ネストされたコンテナーは展開されません。
- ASCII/Unicode および 10 秒の待機を含む、AllPrice 価格リクエスト認識ルールが適用されます。一時停止遅延 - 最小間隔: サーバーが遅い場合は、価格を混乱させないように遅延を増やします。
- 一般モード AllPrice を有効にする必要はありません。この操作の価格は AllPrice より優先されます。キュー中に価格 AllPrice を変更したり、追加のアイテムを手動で転送したりすることはお勧めできません。不明な応答やサーバー障害によりキューが中断されます。
- MassPriceMove() は現在の転送キューをオフにし、保留中の価格応答をキャンセルします。一般的な AllPrice が個別に有効になっている場合は、保持されます。 TerminateAll() は両方のモードをオフにします。これは MassMove と共通の 1 つのキューです。新しいアクティベーションが古いアクティベーションを置き換えます。
- 価格リクエストが認識されない場合、コマンドは手動入力用のダイアログを終了し、それ以上の送金を停止します。サーバーの障害、死亡、マップの変更、使用できないアイテムやコンテナも機能を停止します。
- モードがまだ最初のマウスドラッグを待機している間に、同じコマンドを繰り返し正しく呼び出すと、待機がオフになります: Deactivate MassMove/MassPriceMove がゲームウィンドウに直接表示されます。次の呼び出しでは、モードが再びオンになります。最初の転送後、引数なしの形式を使用して残りのキューを停止します。すでに送信されたリクエストはロールバックされません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 50 スタックを価格とともに移動し、マウスでタイプを決定 - 直接スクリプト

**引数と実行の流れ：**

- 遅延=350ミリ秒;個々のアイテムの数量=50 (最初の手動アイテムを含む); type=0 は TYPE サンプルを記憶します。各アイテム全体の価格=125。
- 目的地と座標が欠落しています。サンプルをベンダーの在庫に直接ドラッグしてください。
- 元のスタックが 100 の場合、最大 50 の完全なスタックが転送されます。サーバーがリクエストした後、それぞれが価格 125 を受け取ります。

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

### 2。既知のタイプのすべてのアイテムを選択したベンダー バッグに入れる - スクリプト関数

**引数と実行の流れ：**

- AddObject は、ベンダー バッグを選択するように求め、それをvendor_bag として保存します。ここが ID の目的地です。 type はコード 0x0F7A のままです。
- 遅延=500、数量=0、無制限、type=0x0F7A、価格=250、目的地=vendor_bag。
- X/Y/Z が欠落しています: -1、-1,0。キューを開始するには、適切なタイプの項目を 1 つ手動でドラッグします。そこからオリジナルのバッグが決まります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

### 3。 8 つのパラメータすべてとバッグ内の場所を指定します - シナリオ クラス

**引数と実行の流れ：**

- 遅延=350ミリ秒;数量=10 全商品; type=itemType=0x0EED;フルスタックごとに価格=1000。
- destination=vendorBag はベンダーのバッグの実際の ID です。例を置き換えてください。これは 4 番目のパラメーターではなく、5 番目のパラメーターです。
- x=60、y=70はこのバッグ内の場所、z=0です。これらはマップ上のキャラクターの座標ではありません。
- 呼び出されたら、ソースから適切なサンプルを手動でドラッグ アンド ドロップします。サーバーが配置を拒否した場合、それ以降のリクエストは停止されます。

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
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

### 4。キューと保留中の価格応答をキャンセル - 直接スクリプト

**引数と実行の流れ：**

- 引数を指定しないと、このコマンドは一般的な一括転送キューをオフにし、保留中の価格応答をクリアします。
- サーバーによってすでに受け入れられた価格と送金はロールバックされません。他の手順を停止し、個別に有効化した AllPrice を停止するには、UO.TerminateAll() を使用します。

## Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

```csharp
UO.MassPriceMove();
```
