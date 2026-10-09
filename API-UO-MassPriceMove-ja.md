# UO.MassPriceMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ベンダーの在庫で自動価格設定を使用して、1 つの TYPE からアイテムを一括転送できます。ソースは最初の手動転送によって決定されます。各スタックは全体として転送され、1 つの item とみなされます。価格要求の後、クライアントは応答し、それから初めてキューを続行します。

## 正確な構文

```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## パラメーター

- `delay` — 最初のパラメータは転送リクエスト間の遅延 (ミリ秒単位) で、0 から 2147483647 までの整数です。 350 は、0、35 秒を意味します。 0 では、ゲーム フレームごとに次の転送が 1 つだけ送信されます。 GrabDelay には遅延は追加されません。負の値を指定するとモードが無効になり、キューがクリアされます。シャットダウンの場合は、明確な表記 UO.MassPriceMove() が推奨されます。
- `quantity` — 2 番目のパラメータは、最初の手動転送を含む、個々のオブジェクト項目の合計制限 (items) です。中の数量に関係なく、1 つのスタックは 1 つの item としてカウントされます。 50 は、最大 50 のスタック全体または 50 の単一アイテムを意味します。スタックはこの制限では分割されません。 0 - すべての適切な items。負の値は許可されません。
- `type` — 3 番目のパラメーターはアイテム タイプ コード (Graphic/Type)、整数 0..65535 (たとえば、金の場合は 0x0EED または文字列 "0x0EED") です。これは serial/ID ではなく、AddObject という名前でもありません。 0 は最初の手動転送でタイプを決定します。明示的なタイプの場合、別のタイプをドラッグしてもキューはアクティブになりません。このモードは適切なアイテムを待ち続けます。
- `price` — 4 番目の必須パラメータは、完全に公開された各 item/スタックの全体価格 0..2147483647 です。 0 は、無料、シャットダウンなしを意味します。マイナス価格は拒否されます。
- `destination` — 5 番目のオプションのパラメーターは、serial、またはベンダーの在庫に保存されているコンテナーの名前です。存在しない場合は、手動リセットから取得されます。普通のバックパック、地面にあるチェスト、そして destination=0 はここから逸脱しています。地上で価格を設定することは不可能です。
- `x` — 6 番目のパラメーターは、ベンダー コンテナー内の X です。自動配置の場合は -1 または 65535、それ以外の場合は 0..65535 です。 Y、Zと組み合わせてのみ示します。
- `y` — 7 番目のパラメータはベンダー コンテナ内の Y です。自動配置の場合は -1/65535、それ以外の場合は 0..65535 です。 X、Zと組み合わせてのみ示します。
- `z` — 8 番目のパラメーターは高さ -128..127 で、通常はコンテナー内の 0 です。明示的な X/Y/Z がない場合、指定された destination では、-1、-1、0 が使用されます。手動で割り当てる場合、リセットされた場所が取得されます。

## 戻り値

Unit: 値がありません。 Activate MassPriceMove には、手動サンプルの待機が含まれます。転送メッセージと価格メッセージは、送信されたリクエストを示すものであり、サーバーの受け入れを保証するものではありません。

## 動作

- 0、4、5、または 8 引数を含むフォーム。正確な順序: delay、quantity、type、price、destination、x、y、z。部分的な座標トリプルはサポートされていません。
- まずコマンドを呼び出し、次に適切な項目全体を選択してドラッグします。 0 と入力すると、TYPE と記憶されます。明示的なタイプは、他のタイプの手動ラップをスキップします。ソースは常に最初の適切な項目から取得されます。
- 数量には最初のマニュアル item が含まれます。 50 は、スタックの 50 ユニットではなく、100 の 50 フルスタックを意味します。 0 - すべての適切な直線オブジェクト。カラーはフィルターされず、ネストされたコンテナーは展開されません。
- ASCII/Unicode および 10 秒の待機を含む、AllPrice 価格リクエスト認識ルールが適用されます。一時停止 delay - 最小間隔: サーバーが遅い場合は、価格を混乱させないように間隔を長くします。
- 一般モード AllPrice を有効にする必要はありません。この操作の価格は AllPrice より優先されます。キュー中に AllPrice の価格を変更したり、追加のアイテムを手動で転送したりすることはお勧めできません。不明な応答やサーバー障害によりキューが中断されます。
- MassPriceMove() は現在の転送キューをオフにし、保留中の価格応答をキャンセルします。一般的な AllPrice が個別に有効になっている場合は、保持されます。 TerminateAll() は両方のモードをオフにします。これは MassMove と同じキューです。新しいアクティベーションが古いアクティベーションを置き換えます。
- 価格リクエストが認識されない場合、コマンドは手動入力用のダイアログを終了し、それ以上の送金を停止します。サーバーの障害、死亡、マップの変更、使用できないアイテムやコンテナも機能を停止します。
- モードがまだ最初のマウスドラッグを待機している間に、同じコマンドを繰り返し正しく呼び出すと、待機がオフになります。 Deactivate MassMove/MassPriceMove がゲーム ウィンドウに直接表示されます。次の呼び出しでは、モードが再びオンになります。最初の転送後、引数なしの形式を使用して残りのキューを停止します。すでに送信されたリクエストはロールバックされません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

ベンダーの在庫で自動価格設定を使用して、1 つの TYPE からアイテムを一括転送できます。ソースは最初の手動転送によって決定されます。各スタックは全体として転送され、1 つの item とみなされます。価格要求の後、クライアントは応答し、それから初めてキューを続行します。

登録フォーム:
```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

0、4、5、または 8 引数を含むフォーム。正確な順序: delay、quantity、type、price、destination、x、y、z。部分的な座標トリプルはサポートされていません。

検証済みフラグメント C#:
```csharp
case "masspricemove":
                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);
                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),
                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),
                        NumberConversions.ToInt(arguments[3]),
                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,
                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. MassPriceMove

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

まずコマンドを呼び出し、次に適切な項目全体を選択してドラッグします。 0 と入力すると、TYPE と記憶されます。明示的なタイプは、他のタイプの手動ラップをスキップします。ソースは常に最初の適切な項目から取得されます。

テストされたフラグメント C#:
```csharp
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)
            => Invoke(() =>
            {
                _manager.CancelVendorPrices();
                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);
            });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `MassPriceMove`.

Unit: 値がありません。 Activate MassPriceMove には、手動サンプルの待機が含まれます。転送メッセージと価格メッセージは、送信されたリクエストを示すものであり、サーバーの受け入れを保証するものではありません。


## 使用例

### 50スタックを価格とともに移動し、マウスでタイプを決定します

```vb
# 50スタックを価格とともに移動し、マウスでタイプを決定します
#
# 在庫内の自動価格設定により、1 つの TYPE のアイテムの一括転送が可能になります
# あなたのベンダー。ソースは最初の手動転送によって決定されます。各スタックは完全に転送されます
# 1 つの item とみなされます。価格を尋ねた後、クライアントは応答して初めて続行します
# 行列。
#
# Unit: 値がありません。 Activate MassPriceMove には、手動サンプルの待機が含まれます。に関するメッセージ
# transfer とprice は送信されたリクエストを意味し、サーバーによる受け入れの保証ではありません。

# delay=350 ミリ秒; quantity=50 個々の items (最初のマニュアルを含む)。 type=0 は TYPE を覚えています
# サンプル;各 item 全体の price=125。
# destination と座標がありません。サンプルをベンダーの在庫に直接ドラッグしてください。
# 元のスタックが 100 の場合、最大 50 のフルスタックが転送されます。それぞれの価格は 125 になります。
# サーバーリクエストの後。

SUB StockVendor()
    UO.MassPriceMove(350, 50, 0, 125)
    UO.Print('Drag one complete stack into your vendor bag')
END SUB
```

**パラメーターと実行の説明:**

- delay=350 ミリ秒; quantity=50 個々の items (最初のマニュアルを含む)。 type=0 は TYPE サンプルを記憶します。すべての item 全体に対して price=125。
- destination と座標がありません。サンプルをベンダーの在庫に直接ドラッグしてください。
- 元のスタックが 100 の場合、最大 50 のフルスタックが転送されます。サーバーリクエスト後に、それぞれが 125 の価格を受け取ります。

### 既知のタイプのすべての品目を選択したベンダー バッグに入れる

```vb
# 既知のタイプのすべての品目を選択したベンダー バッグに入れる
#
# 在庫内の自動価格設定により、1 つの TYPE のアイテムの一括転送が可能になります
# あなたのベンダー。ソースは最初の手動転送によって決定されます。各スタックは完全に転送されます
# 1 つの item とみなされます。価格を尋ねた後、クライアントは応答して初めて続行します
# 行列。
#
# Unit: 値がありません。 Activate MassPriceMove には、手動サンプルの待機が含まれます。に関するメッセージ
# transfer とprice は送信されたリクエストを意味し、サーバーによる受け入れの保証ではありません。

# AddObject では、ベンダー バッグを選択するよう求められ、それを vendor_bag として保存します。これは ID の宛先です。
# type はコード 0x0F7A のままです。
# delay=500、quantity=0制限なし、type=0x0F7A、price=250、destination=vendor_bag。
# X/Y/Z がありません: -1、-1、0。キューを開始するには、項目を 1 つ手動でドラッグします
# 適切なタイプ。そこからオリジナルのバッグが決まります。

SUB StockKnownType()
    UO.AddObject('vendor_bag')
    UO.MassPriceMove(500, 0, '0x0F7A', 250, 'vendor_bag')
    UO.Print('Now drag one matching item from the source')
END SUB
```

**パラメーターと実行の説明:**

- AddObject では、ベンダー バッグを選択するよう求められ、それを vendor_bag として保存します。これは ID の宛先です。 type はコード 0x0F7A のままです。
- delay=500、quantity=0制限なし、type=0x0F7A、price=250、destination=vendor_bag。
- X/Y/Z がありません: -1、-1、0。キューを開始するには、適切なタイプの項目を 1 つ手動でドラッグします。そこからオリジナルのバッグが決まります。

### 8 つのパラメータをすべて指定してバッグの中に入れます

```vb
# 8 つのパラメータをすべて指定してバッグの中に入れます
#
# 在庫内の自動価格設定により、1 つの TYPE のアイテムの一括転送が可能になります
# あなたのベンダー。ソースは最初の手動転送によって決定されます。各スタックは完全に転送されます
# 1 つの item とみなされます。価格を尋ねた後、クライアントは応答して初めて続行します
# 行列。
#
# Unit: 値がありません。 Activate MassPriceMove には、手動サンプルの待機が含まれます。に関するメッセージ
# transfer とprice は送信されたリクエストを意味し、サーバーによる受け入れの保証ではありません。

# delay=350 ミリ秒; quantity=10 フル items; type=itemType=0x0EED;フルごとに price=1000
# スタック
# destination=vendorBag - ベンダーからの本物の ID バッグ。例を置き換えます。これは 5 番目のパラメータです
# 4番目ではありません。
# x=60、y=70 - このバッグ内のスペース、z=0。これらはマップ上のキャラクターの座標ではありません。
# 呼び出されたら、ソースから適切なサンプルを手動でドラッグ アンド ドロップします。サーバーが拒否した場合
# 配置されると、それ以上のリクエストは終了します。

SUB StockAtPosition()
    VAR itemType = '0x0EED'
    VAR vendorBag = '0x40005678'
    UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0)
END SUB
```

**パラメーターと実行の説明:**

- delay=350 ミリ秒; quantity=10 フル items; type=itemType=0x0EED;フルスタックごとに price=1000。
- destination=vendorBag - ベンダーからの本物の ID バッグ。例を置き換えます。これは 4 番目のパラメーターではなく、5 番目のパラメーターです。
- x=60、y=70 - このバッグ内のスペース、z=0。これらはマップ上のキャラクターの座標ではありません。
- 呼び出されたら、ソースから適切なサンプルを手動でドラッグ アンド ドロップします。サーバーが配置を拒否した場合、それ以降のリクエストは停止されます。

### キューと保留中の価格応答をキャンセルします

```vb
# キューと保留中の価格応答をキャンセルします
#
# 在庫内の自動価格設定により、1 つの TYPE のアイテムの一括転送が可能になります
# あなたのベンダー。ソースは最初の手動転送によって決定されます。各スタックは完全に転送されます
# 1 つの item とみなされます。価格を尋ねた後、クライアントは応答して初めて続行します
# 行列。
#
# Unit: 値がありません。 Activate MassPriceMove には、手動サンプルの待機が含まれます。に関するメッセージ
# transfer とprice は送信されたリクエストを意味し、サーバーによる受け入れの保証ではありません。

# 引数を指定しないと、このコマンドは共有一括転送キューをオフにし、その保留キューをクリアします。
# 価格反応。
# サーバーによってすでに受け入れられた価格と送金はロールバックされません。他の手続きを中止したり、
# 別途付属のAllPriceはUO.TerminateAll()を使用します。

SUB StopVendorTransfer()
    UO.MassPriceMove()
END SUB
```

**パラメーターと実行の説明:**

- 引数を指定しないと、このコマンドは一般的な一括転送キューをオフにし、保留中の価格応答をクリアします。
- サーバーによってすでに受け入れられた価格と送金はロールバックされません。他のプロシージャと個別に有効化された AllPrice を停止するには、UO.TerminateAll() を使用します。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-MassPriceMove) · [en](API-UO-MassPriceMove-en) · [uk](API-UO-MassPriceMove-uk) · [de](API-UO-MassPriceMove-de) · [fr](API-UO-MassPriceMove-fr) · [it](API-UO-MassPriceMove-it) · [es](API-UO-MassPriceMove-es) · [zh-tw](API-UO-MassPriceMove-zh-tw) · [ja](API-UO-MassPriceMove-ja) · [ko](API-UO-MassPriceMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
