[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# ショップとベンダー

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

購入、販売、ストアの掲載、遅延、個人販売者の価格。 AllPrice と MassPriceMove は、オプションで指定されている項目の type を使用します。

## 売買：手順

[完全なカタログとサンプルを開く](JA-Shop-Lists)

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Buy | [UO.Buy](JA-UO-Topic-shops-vendors#uobuy) |
| Sell | [UO.Sell](JA-UO-Topic-shops-vendors#uosell) |
| AutoBuy | [UO.AutoBuy](JA-UO-Topic-shops-vendors#uoautobuy) |
| AutoSell | [UO.AutoSell](JA-UO-Topic-shops-vendors#uoautosell) |
| Shop List | [UO.GetShopList](JA-UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](JA-UO-Topic-shops-vendors#uoclearshoplist) · [UO.Shop](JA-UO-Topic-shops-vendors#uoshop) |
| Prices | [UO.GetPrice](JA-UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](JA-UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](JA-UO-Topic-shops-vendors#uomasspricemove-1) |
| VendorMenu | [UO.VendorMenu](JA-UO-Topic-shops-vendors#uovendormenu) |
| SendShopReply | [UO.SendShopReply](JA-UO-Topic-shops-vendors#uosendshopreply) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 買う/売る

[UO.Buy](JA-UO-Topic-shops-vendors#uobuy) · [UO.Sell](JA-UO-Topic-shops-vendors#uosell) · [UO.AutoBuy](JA-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](JA-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](JA-UO-Topic-shops-vendors#uoautosell) · [UO.Shop](JA-UO-Topic-shops-vendors#uoshop) · [UO.GetShopList](JA-UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](JA-UO-Topic-shops-vendors#uoclearshoplist) · [UO.VendorMenu](JA-UO-Topic-shops-vendors#uovendormenu) · [UO.SendShopReply](JA-UO-Topic-shops-vendors#uosendshopreply)

### 価格

[UO.GetPrice](JA-UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](JA-UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](JA-UO-Topic-shops-vendors#uomasspricemove-1)

### 遅延

[UO.GetAutoBuyDelay](JA-UO-Topic-shops-vendors#uogetautobuydelay) · [UO.GetAutoSellDelay](JA-UO-Topic-shops-vendors#uogetautoselldelay) · [UO.SetAutoBuyDelay](JA-UO-Topic-shops-vendors#uosetautobuydelay) · [UO.SetAutoSellDelay](JA-UO-Topic-shops-vendors#uosetautoselldelay)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.AllPrice

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-shops-vendors#uoallprice-1)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-shops-vendors#uomasspricemove-1)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

## コマンドの完全なリファレンス

---

<a name="uo-allprice"></a>
## UO.AllPrice

[Українська](UO-Topic-shops-vendors#uoallprice-1) · [Русский](RU-UO-Topic-shops-vendors#uoallprice-1) · [English](EN-UO-Topic-shops-vendors#uoallprice-1) · [Deutsch](DE-UO-Topic-shops-vendors#uoallprice-1) · [Français](FR-UO-Topic-shops-vendors#uoallprice-1) · [Italiano](IT-UO-Topic-shops-vendors#uoallprice-1) · [Español](ES-UO-Topic-shops-vendors#uoallprice-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoallprice-1) · [日本語](JA-UO-Topic-shops-vendors#uoallprice-1) · [한국어](KO-UO-Topic-shops-vendors#uoallprice-1)

<a name="uo-allprice-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

仕入先の在庫に品目を置いた後、自動価格入力を有効にします。チーム自体がアイテムを運ぶわけではありません。まずモードをオンにしてから、項目をドラッグします。価格は、対応するサーバーリクエストの後にのみ送信されます。 2 番目のパラメーターは、項目の TYPE をフィルターします。

<a name="uo-allprice-引数"></a>
### 引数

- `price` — 最初のパラメータは、0 から 2147483647 までの公開アイテム/スタック全体の価格です。 125 は価格 125 を意味します。 0 - 明らかにゼロ価格 (サーバーで許可されていれば無料)、シャットダウンなし。負の値を指定するとモードがオフになります。引数なしのUO.AllPrice() を推奨します。
- `type` — 2 番目のオプションのパラメーターは、TYPE/0 から 65535 までのグラフィック、数値または 16 進文字列 (0x0EED など) です。 0 または不在 - あらゆるタイプ。アイテムのシリアル番号とオブジェクト名が適切ではありません。カラーはフィルタリングされていません。

<a name="uo-allprice-戻り値"></a>
### 戻り値

void: 値がありません。 Activate AllPrice はアクティブ化を報告します。送信された価格の行は、サーバーによって確認された価格の受け入れではなく、応答が送信されたことを示します。

<a name="uo-allprice-動作"></a>
### 動作

- このモードは、オフになるまで後続の転送に適用されます。包含/転送前にすでに保留されていた価格リクエストは、自動的には入力されません。ベンダー/ストアの名前変更リクエストには応答しません。
- コンテナがクライアントに知られている別の文字/NPC に属している必要があります。ベンダーを管理する権利と価格の妥当性はサーバーによってチェックされます。キャラクターの通常のバックパック、地面にあるチェスト、および土地には自動価格が適用されません。
- 標準ベンダーの場合、cliloc 1043303 価格リクエストはクライアントの言語に関係なく認識されます。 「価格を入力してください」、「価格を入力してください」、「価格を入力してください」、「価格を入力してください」、または「価格を入力してください」で始まるシステム テキスト プロンプトもサポートされています。不明な招待状は手動で応答するために残されます。
- ASCII および Unicode サーバー クエリがサポートされています。招待状が 10 秒以内に届かない場合、遅延返信はキャンセルされます。一括転送中はキューも停止します。すでに送信された返信は取り消されません。
- 他の TYPE アイテムには価格が付けられません。 MassMove が有効な場合、次の送信は価格リクエストが処理されるまで待機します。不明なリクエストまたは不適切なリクエストは、アイテムの混同を避けるためにキューを停止します。
- AllPrice() は保留中の価格をクリアし、モードをオフにします。 TerminateAll()、終了、死亡、またはカードの変更も自動価格をリセットします。このコマンドは、すでにリストされている製品の価格を変更しません。

<a name="uo-allprice-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-allprice-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="uo-allprice-1任意のタイプの後続アイテムに対する単一の価格---直接スクリプト"></a>
#### 1。任意のタイプの後続アイテムに対する単一の価格 - 直接スクリプト

**引数と実行の流れ：**

- Price=125 — 各アイテムの合計価格。 type なし: すべてのタイプが適しています。
- 発売後、ベンダーの在庫に手動でアイテムを追加します。顧客は価格リクエストに 125 で応答します。後続の各アイテムには、スイッチがオフになるまで同じ価格が適用されます。
- Print はアクションが似ているだけです。この手順自体は何も転送しません。

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="uo-allprice-2指定されたタイプのみの自動価格---スクリプト関数"></a>
#### 2。指定されたタイプのみの自動価格 - スクリプト関数

**引数と実行の流れ：**

- salePrice は価格=250 として送信されます。 itemType は、別製品の serial ではなく、type=0x0F7A として送信されます。
- 価格 250 は、表示されているスタック全体を指します。このコマンドは、価格にその中のユニット数を乗算しません。
- 他のタイプは自動応答なしのままです。これらの場合は、価格を手動で入力するか、別のフィルターで AllPrice を含めます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="uo-allprice-3アイテムを無料で明示的に公開する---スクリプト-クラス"></a>
#### 3。アイテムを無料で明示的に公開する - スクリプト クラス

**引数と実行の流れ：**

- Price=0 — 文字列 0 を価格としてサーバーに送信します。これはダイアログをキャンセルしたりシャットダウンしたりするものではありません。
- type=0x0F7A は、無料価格をこのタイプに制限します。無料セールの動作はサーバーのルールによって異なります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="uo-allprice-4自動価格設定を無効にする---直接スクリプト"></a>
#### 4。自動価格設定を無効にする - 直接スクリプト

**引数と実行の流れ：**

- 引数なし: モードはオフになり、保留中の応答は削除されます。
- サーバーによってすでに設定されている価格は変更されません。ユーザーは次の価格リクエストを自分で入力します。

<a name="uo-allprice-shop-リスト--売買リスト"></a>
### Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-allprice-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**引数:** `price` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**引数:** `price` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuy"></a>
## UO.AutoBuy

[Українська](UO-Topic-shops-vendors#uoautobuy) · [English](EN-UO-Topic-shops-vendors#uoautobuy) · [Русский](RU-UO-Topic-shops-vendors#uoautobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuy) · [Français](FR-UO-Topic-shops-vendors#uoautobuy) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuy) · [Español](ES-UO-Topic-shops-vendors#uoautobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuy) · [日本語](JA-UO-Topic-shops-vendors#uoautobuy) · [한국어](KO-UO-Topic-shops-vendors#uoautobuy)

### C# シグネチャ

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

### 用途

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

### パラメーター

- `type` / `itemType` — 正確なアイテム graphic/type、0…65535。serial ではありません。
- `color` / `itemColor` — -1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。
- `quantity` — 提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。

### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuy 0x0E21 -1 10
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)

---

<a name="uo-autobuyex"></a>
## UO.AutoBuyEx

[Українська](UO-Topic-shops-vendors#uoautobuyex) · [English](EN-UO-Topic-shops-vendors#uoautobuyex) · [Русский](RU-UO-Topic-shops-vendors#uoautobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuyex) · [Français](FR-UO-Topic-shops-vendors#uoautobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuyex) · [Español](ES-UO-Topic-shops-vendors#uoautobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuyex) · [日本語](JA-UO-Topic-shops-vendors#uoautobuyex) · [한국어](KO-UO-Topic-shops-vendors#uoautobuyex)

### C# シグネチャ

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

### 用途

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

### パラメーター

- `type` / `itemType` — 正確なアイテム graphic/type、0…65535。serial ではありません。
- `color` / `itemColor` — -1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。
- `quantity` — 提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。
- `maxPrice` / `price` — 販売リストの最大単価。0 は無制限。戦利品取得では使いません。
- `name` — 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。

### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)

---

<a name="uo-autosell"></a>
## UO.AutoSell

[Українська](UO-Topic-shops-vendors#uoautosell) · [English](EN-UO-Topic-shops-vendors#uoautosell) · [Русский](RU-UO-Topic-shops-vendors#uoautosell) · [Deutsch](DE-UO-Topic-shops-vendors#uoautosell) · [Français](FR-UO-Topic-shops-vendors#uoautosell) · [Italiano](IT-UO-Topic-shops-vendors#uoautosell) · [Español](ES-UO-Topic-shops-vendors#uoautosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautosell) · [日本語](JA-UO-Topic-shops-vendors#uoautosell) · [한국어](KO-UO-Topic-shops-vendors#uoautosell)

### C# シグネチャ

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

### 用途

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

### パラメーター

- `type` / `itemType` — 正確なアイテム graphic/type、0…65535。serial ではありません。
- `color` / `itemColor` — -1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。
- `quantity` — 提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。

### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSell 0x0F51 -1 3
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)

---

<a name="uo-buy"></a>
## UO.Buy

[Українська](UO-Topic-shops-vendors#uobuy) · [English](EN-UO-Topic-shops-vendors#uobuy) · [Русский](RU-UO-Topic-shops-vendors#uobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uobuy) · [Français](FR-UO-Topic-shops-vendors#uobuy) · [Italiano](IT-UO-Topic-shops-vendors#uobuy) · [Español](ES-UO-Topic-shops-vendors#uobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uobuy) · [日本語](JA-UO-Topic-shops-vendors#uobuy) · [한국어](KO-UO-Topic-shops-vendors#uobuy)

### C# シグネチャ

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

### 用途

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

### パラメーター

- `type` / `itemType` — 正確なアイテム graphic/type、0…65535。serial ではありません。
- `color` / `itemColor` — -1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。
- `quantity` — 提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。
- `maxPrice` / `price` — 販売リストの最大単価。0 は無制限。戦利品取得では使いません。
- `name` — 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。

初期値: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,Buy 0x0E21 -1 10 4 ""
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)

---

<a name="uo-clearshoplist"></a>
## UO.ClearShopList

[Українська](UO-Topic-shops-vendors#uoclearshoplist) · [English](EN-UO-Topic-shops-vendors#uoclearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uoclearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uoclearshoplist) · [Français](FR-UO-Topic-shops-vendors#uoclearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uoclearshoplist) · [Español](ES-UO-Topic-shops-vendors#uoclearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoclearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uoclearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uoclearshoplist)

### C# シグネチャ

```csharp
void UO.ClearShopList();
```

### 用途

この所有者の購入／売却ルールを空にして両方の自動処理を無効にします。リスト定義と戦利品ルールは残し、送信済みサーバー要求は取り消しません。

### パラメーター

パラメーターはありません。

### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.BackNewbieAutoBuyEnabled());
UO.Print("Sell enabled: " + UO.BackNewbieAutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,ClearShopList
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)

---

<a name="uo-getautobuydelay"></a>
## UO.GetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uogetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uogetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uogetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uogetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautobuydelay)

### C# シグネチャ

```csharp
dynamic UO.GetAutoBuyDelay();
```

### 用途

自動購入の遅延.

### パラメーター

パラメーターはありません。

### 戻り値

`dynamic` → CLR `int`.

初期値: `3`.

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,GetAutoBuyDelay
```

---

<a name="uo-getautoselldelay"></a>
## UO.GetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uogetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uogetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uogetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uogetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautoselldelay)

### C# シグネチャ

```csharp
dynamic UO.GetAutoSellDelay();
```

### 用途

自動売却の遅延.

### パラメーター

パラメーターはありません。

### 戻り値

`dynamic` → CLR `int`.

初期値: `3`.

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,GetAutoSellDelay
```

---

<a name="uo-getprice"></a>
## UO.GetPrice

[Українська](UO-Topic-shops-vendors#uogetprice) · [Русский](RU-UO-Topic-shops-vendors#uogetprice) · [English](EN-UO-Topic-shops-vendors#uogetprice) · [Deutsch](DE-UO-Topic-shops-vendors#uogetprice) · [Français](FR-UO-Topic-shops-vendors#uogetprice) · [Italiano](IT-UO-Topic-shops-vendors#uogetprice) · [Español](ES-UO-Topic-shops-vendors#uogetprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetprice) · [日本語](JA-UO-Topic-shops-vendors#uogetprice) · [한국어](KO-UO-Topic-shops-vendors#uogetprice)

<a name="uo-getprice-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetPrice(object? objID);
```

クライアントに知られている serial アイテムの Item.Price を読み取ります。

<a name="uo-getprice-引数"></a>
### 引数

- `objID` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

<a name="uo-getprice-戻り値"></a>
### 戻り値

int — uint Item.Price から int へのチェックされていない変換。不足しているアイテムは 0 を与えます。 2147483647 を超える価格はマイナスの int として表示されます。

<a name="uo-getprice-動作"></a>
### 動作

- チームはベンダーの提案を要求しません。値は、クライアントが以前に受信したデータによって異なります。ゼロは、価格が不明/ゼロであるか、アイテムが存在しないことを示します。オブジェクトを確認するには、Exists を使用します。

<a name="uo-getprice-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getprice-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getprice-1選択したアイテムの価格---直接スクリプト"></a>
#### 1。選択したアイテムの価格 - 直接スクリプト

**引数と実行の流れ：**

- 結果はキャッシュされたItem.Priceです。

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprice-2ゼロ-serial--スクリプト関数"></a>
#### 2。ゼロ serial – スクリプト関数

**引数と実行の流れ：**

- 欠品がある場合は 0 が与えられます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="uo-getprice-3価格スナップショット---スクリプトクラス"></a>
#### 3。価格スナップショット - スクリプトクラス

**引数と実行の流れ：**

- 新しい呼び出しのみがモデルを再読み込みします。一時停止自体に料金はかかりません。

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprice-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](JA-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetprice): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getshoplist"></a>
## UO.GetShopList

[Українська](UO-Topic-shops-vendors#uogetshoplist) · [Русский](RU-UO-Topic-shops-vendors#uogetshoplist) · [English](EN-UO-Topic-shops-vendors#uogetshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uogetshoplist) · [Français](FR-UO-Topic-shops-vendors#uogetshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uogetshoplist) · [Español](ES-UO-Topic-shops-vendors#uogetshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetshoplist) · [日本語](JA-UO-Topic-shops-vendors#uogetshoplist) · [한국어](KO-UO-Topic-shops-vendors#uogetshoplist)

<a name="uo-getshoplist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetShopList();
```

NPC 販売者の最後のアクティブなオファーの製品を読み取ります。購入または販売する前に、種類、数量、価格を確認できます。

<a name="uo-getshoplist-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getshoplist-戻り値"></a>
### 戻り値

string の配列 — 文字列の配列、0 からのインデックス。各行: serial|graphic|hue|金額|価格|名前。シリアル - ID 特定の位置、graphic - タイプ、hue - 色。最初の 3 つのフィールドは 0x 形式で書き込まれます。金額 — 利用可能な単位からウィンドウ内のドラフトを引いたもの、価格 — 1 単位の価格、名前 — 名前。これは、serial リストでも、bool リストでもありません。オファーがない場合、配列は空になります。名前には | を含めることができます。最初の 5 つの区切り文字はフィールドを定義し、残りは名前です。

<a name="uo-getshoplist-動作"></a>
### 動作

- まず、通常のゲームアクションとして、目的の NPC から売買を開始し、サーバーがオファーするのを待ちます。これらのチーム自体は売り手を探したり、取引を開いたり、個人ベンダーの価格を設定したり、チェスト間でアイテムを転送したりすることはありません。販売者のID はパラメータとして渡されません。複数のオファーの場合、最後のオファーが使用されます。
- マネージャーでは、オファーはゲーム セッションに保存されます。グラフィカル クライアントを閉じると提案とドラフトが保存され、開くとウィンドウが復元されます。ストア自体を閉じる、応答する、サーバーを閉じる、または接続を切断すると、オファーは削除されます。自動購入/自動販売 Bad Newbie はスクリプトの前に処理できます。
- 読み取りではサーバーにリクエストは送信されません。これはすでに受け取った供給のスナップショットであり、NPC の現在の在庫を保証するものではありません。数量フィールドには、行/スタックの数ではなく、単位が反映されます。 ArrayLength(行) は位置をカウントします。ここでの価格は GetShopList となります。 SendShopReplyは価格を受け入れません。
- 明示的なリストはドラフトを置き換えるものであり、ドラフトには追加されません。 1 つの serial を繰り返すと数量が加算されます。合計は、オファー内の商品の合計数量によって制限されます。不明な serial、数量が正しくないか、正ではない場合、送信する前に応答全体が拒否され、オファーが保存されます。文がない場合、SendShopReply はエラーを報告します。 「0」行は元に戻すコマンドではありません。使用 ""。

<a name="uo-getshoplist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getshoplist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getshoplist-1最初の位置を解析---直接スクリプト"></a>
#### 1。最初の位置を解析 - 直接スクリプト

**引数と実行の流れ：**

- GetWord は、0 のインデックスを使用します: 0 - serial、1 - graphic、2 - hue、3 - 数量、4 - 価格。 rows[0] の前に配列の長さがチェックされます。

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-getshoplist-2制限価格で最大-10-個の包帯を購入---スクリプト機能"></a>
#### 2。制限価格で最大 10 個の包帯を購入 - スクリプト機能

**引数と実行の流れ：**

- プレオープン購入オファーのみ。 0x0E21 — 包帯、5 — 最大単価、10 — 必要な数量。最初の適切な位置が取られます。文から正確な serial が読み取られます。コード自体は購入を開始しません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-getshoplist-3選択したタイプの利用可能な在庫を計算します---シナリオ-クラス"></a>
#### 3。選択したタイプの利用可能な在庫を計算します - シナリオ クラス

**引数と実行の流れ：**

- 補助関数は完全に指定されており、指定されたタイプのすべての位置の量フィールドを合計します。句が空の場合は、0 を返します。これは利用可能なユニットの数であり、キャラクターの動物やアイテムの数ではありません。

<a name="uo-getshoplist-shop-リスト--売買リスト"></a>
### Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getshoplist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuogetshoplist).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-masspricemove"></a>
## UO.MassPriceMove

[Українська](UO-Topic-shops-vendors#uomasspricemove-1) · [Русский](RU-UO-Topic-shops-vendors#uomasspricemove-1) · [English](EN-UO-Topic-shops-vendors#uomasspricemove-1) · [Deutsch](DE-UO-Topic-shops-vendors#uomasspricemove-1) · [Français](FR-UO-Topic-shops-vendors#uomasspricemove-1) · [Italiano](IT-UO-Topic-shops-vendors#uomasspricemove-1) · [Español](ES-UO-Topic-shops-vendors#uomasspricemove-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uomasspricemove-1) · [日本語](JA-UO-Topic-shops-vendors#uomasspricemove-1) · [한국어](KO-UO-Topic-shops-vendors#uomasspricemove-1)

<a name="uo-masspricemove-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

ベンダーの在庫で自動価格設定を使用して、1 つの TYPE のアイテムを一括転送できます。ソースは最初の手動転送によって決定されます。各スタックは完全に転送され、1 つのアイテムとみなされます。価格要求の後、クライアントは応答し、それから初めてキューを続行します。

<a name="uo-masspricemove-引数"></a>
### 引数

- `delay` — 最初のパラメータは、転送リクエスト間の遅延 (ミリ秒単位) で、0 から 2147483647 までの整数です。 350 は 0,35 秒を意味します。 0 では、ゲーム フレームごとに次のキャリーが 1 つだけ送信されます。 GrabDelay には遅延は追加されません。負の値を指定するとモードが無効になり、キューがクリアされます。スイッチをオフにする場合は、明確な UO.MassPriceMove() 表記が推奨されます。
- `quantity` - 2 番目のパラメーターは、最初の手動転送を含む、個々の項目 (アイテム) の合計制限です。中の数量に関係なく、1 スタック/スタックで 1 つのアイテムとみなされます。 50 は、最大 50 スタック全体、または 50 単一アイテムを意味します。スタックはこの制限では分割されません。 0 - すべての適切なアイテム。負の値は許可されません。
- `type` - 3 番目のパラメーターは、アイテム タイプ コード (グラフィック/タイプ)、整数 0..65535、たとえば 0x0EED またはゴールドの場合は文字列 "0x0EED" です。これはserial/ID ではなく、AddObject という名前でもありません。 0は最初の手動転送でタイプを決定します。明示的なタイプの場合、別のタイプをドラッグしてもキューはアクティブになりません。このモードは適切なアイテムを待ち続けます。
- `price` — 4 番目の必須パラメーターは、表示されている完全なアイテム/スタックごとの全体価格 0..2147483647 です。 0 は、無料、シャットダウンなしを意味します。マイナス価格は拒否されます。
- `destination` - 5 番目のオプションのパラメータは、serial、またはベンダーの在庫に保存されているコンテナの名前です。存在しない場合は、手動リセットから取得されます。普通のバックパック、地面にあるチェスト、目的地=0 はここでは逸脱しています。地上で価格を設定することは不可能です。
- `x` — 6 番目のパラメータはベンダーコンテナ内の X です。自動配置の場合は -1 または 65535、それ以外の場合は 0..65535 です。 Y および Z と一緒にのみ示されます。
- `y` - 7 番目のパラメータ - ベンダーコンテナ内の Y: 自動配置の場合は -1/65535、それ以外の場合は 0..65535。 X および Z と一緒にのみ示されます。
- `z` — 8 番目のパラメーターは高さ -128..127、コンテナー内の通常は0 です。明示的な X/Y/Z がない場合、指定された宛先では、-1、-1,0 が使用されます。手動で割り当てる場合、リセットされた場所が取得されます。

<a name="uo-masspricemove-戻り値"></a>
### 戻り値

void: 値がありません。 MassPriceMove をアクティブにすると、手動サンプル待機が有効になります。転送メッセージと価格メッセージは、送信されたリクエストを示すものであり、サーバーの受け入れを保証するものではありません。

<a name="uo-masspricemove-動作"></a>
### 動作

- 0、4、5、または8 引数を含むフォーム。正確な順序: 遅延、数量、type、価格、目的地、x、y、z。部分的な座標トリプルはサポートされていません。
- まずコマンドを呼び出し、次に適切な項目全体を選択してドラッグします。 0 と入力すると TYPE が記憶されます。明示的なタイプは、他のタイプの手動ラップをスキップします。ソースは常に最初の適切な項目から取得されます。
- 数量には最初の手動品目が含まれます。 50 は、スタックの 50 ユニットではなく、100 からの 50 のフルスタックを意味します。 0 - すべての適切な直線オブジェクト。カラーはフィルターされず、ネストされたコンテナーは展開されません。
- ASCII/Unicode および 10 秒の待機を含む、AllPrice 価格リクエスト認識ルールが適用されます。一時停止遅延 - 最小間隔: サーバーが遅い場合は、価格を混乱させないように遅延を増やします。
- 一般モード AllPrice を有効にする必要はありません。この操作の価格は AllPrice より優先されます。キュー中に価格 AllPrice を変更したり、追加のアイテムを手動で転送したりすることはお勧めできません。不明な応答やサーバー障害によりキューが中断されます。
- MassPriceMove() は現在の転送キューをオフにし、保留中の価格応答をキャンセルします。一般的な AllPrice が個別に有効になっている場合は、保持されます。 TerminateAll() は両方のモードをオフにします。これは MassMove と共通の 1 つのキューです。新しいアクティベーションが古いアクティベーションを置き換えます。
- 価格リクエストが認識されない場合、コマンドは手動入力用のダイアログを終了し、それ以上の送金を停止します。サーバーの障害、死亡、マップの変更、使用できないアイテムやコンテナも機能を停止します。
- モードがまだ最初のマウスドラッグを待機している間に、同じコマンドを繰り返し正しく呼び出すと、待機がオフになります: Deactivate MassMove/MassPriceMove がゲームウィンドウに直接表示されます。次の呼び出しでは、モードが再びオンになります。最初の転送後、引数なしの形式を使用して残りのキューを停止します。すでに送信されたリクエストはロールバックされません。

<a name="uo-masspricemove-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-masspricemove-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="uo-masspricemove-1-50-スタックを価格とともに移動しマウスでタイプを決定---直接スクリプト"></a>
#### 1。 50 スタックを価格とともに移動し、マウスでタイプを決定 - 直接スクリプト

**引数と実行の流れ：**

- 遅延=350ミリ秒;個々のアイテムの数量=50 (最初の手動アイテムを含む); type=0 は TYPE サンプルを記憶します。各アイテム全体の価格=125。
- 目的地と座標が欠落しています。サンプルをベンダーの在庫に直接ドラッグしてください。
- 元のスタックが 100 の場合、最大 50 の完全なスタックが転送されます。サーバーがリクエストした後、それぞれが価格 125 を受け取ります。

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="uo-masspricemove-2既知のタイプのすべてのアイテムを選択したベンダー-バッグに入れる---スクリプト関数"></a>
#### 2。既知のタイプのすべてのアイテムを選択したベンダー バッグに入れる - スクリプト関数

**引数と実行の流れ：**

- AddObject は、ベンダー バッグを選択するように求め、それをvendor_bag として保存します。ここが ID の目的地です。 type はコード 0x0F7A のままです。
- 遅延=500、数量=0、無制限、type=0x0F7A、価格=250、目的地=vendor_bag。
- X/Y/Z が欠落しています: -1、-1,0。キューを開始するには、適切なタイプの項目を 1 つ手動でドラッグします。そこからオリジナルのバッグが決まります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="uo-masspricemove-3-8-つのパラメータすべてとバッグ内の場所を指定します---シナリオ-クラス"></a>
#### 3。 8 つのパラメータすべてとバッグ内の場所を指定します - シナリオ クラス

**引数と実行の流れ：**

- 遅延=350ミリ秒;数量=10 全商品; type=itemType=0x0EED;フルスタックごとに価格=1000。
- destination=vendorBag はベンダーのバッグの実際の ID です。例を置き換えてください。これは 4 番目のパラメーターではなく、5 番目のパラメーターです。
- x=60、y=70はこのバッグ内の場所、z=0です。これらはマップ上のキャラクターの座標ではありません。
- 呼び出されたら、ソースから適切なサンプルを手動でドラッグ アンド ドロップします。サーバーが配置を拒否した場合、それ以降のリクエストは停止されます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="uo-masspricemove-4キューと保留中の価格応答をキャンセル---直接スクリプト"></a>
#### 4。キューと保留中の価格応答をキャンセル - 直接スクリプト

**引数と実行の流れ：**

- 引数を指定しないと、このコマンドは一般的な一括転送キューをオフにし、保留中の価格応答をクリアします。
- サーバーによってすでに受け入れられた価格と送金はロールバックされません。他の手順を停止し、個別に有効化した AllPrice を停止するには、UO.TerminateAll() を使用します。

<a name="uo-masspricemove-shop-リスト--売買リスト"></a>
### Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-masspricemove-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](JA-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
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

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](JA-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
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

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](JA-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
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

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](JA-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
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

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sell"></a>
## UO.Sell

[Українська](UO-Topic-shops-vendors#uosell) · [English](EN-UO-Topic-shops-vendors#uosell) · [Русский](RU-UO-Topic-shops-vendors#uosell) · [Deutsch](DE-UO-Topic-shops-vendors#uosell) · [Français](FR-UO-Topic-shops-vendors#uosell) · [Italiano](IT-UO-Topic-shops-vendors#uosell) · [Español](ES-UO-Topic-shops-vendors#uosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosell) · [日本語](JA-UO-Topic-shops-vendors#uosell) · [한국어](KO-UO-Topic-shops-vendors#uosell)

### C# シグネチャ

```csharp
void UO.Sell(object? type);
void UO.Sell(object? type, object? color);
void UO.Sell(object? type, object? color, object? quantity);
```

### 用途

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

### パラメーター

- `type` / `itemType` — 正確なアイテム graphic/type、0…65535。serial ではありません。
- `color` / `itemColor` — -1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。
- `quantity` — 提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。

初期値: `color=-1`, `quantity=1`.

### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.Sell(0x0F51);
UO.Wait(5000);
```

```csharp
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
UO.Sell(0x0F51, -1, 0);
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,Sell 0x0F51 -1 3
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)

---

<a name="uo-sendshopreply"></a>
## UO.SendShopReply

[Українська](UO-Topic-shops-vendors#uosendshopreply) · [Русский](RU-UO-Topic-shops-vendors#uosendshopreply) · [English](EN-UO-Topic-shops-vendors#uosendshopreply) · [Deutsch](DE-UO-Topic-shops-vendors#uosendshopreply) · [Français](FR-UO-Topic-shops-vendors#uosendshopreply) · [Italiano](IT-UO-Topic-shops-vendors#uosendshopreply) · [Español](ES-UO-Topic-shops-vendors#uosendshopreply) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosendshopreply) · [日本語](JA-UO-Topic-shops-vendors#uosendshopreply) · [한국어](KO-UO-Topic-shops-vendors#uosendshopreply)

<a name="uo-sendshopreply-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SendShopReply(object? reply);
```

NPC 販売者の最後のアクティブなオファーに製品選択を送信します。取引の方向性はオファーによって決まります。NPC から買うか、彼に売るかです。

<a name="uo-sendshopreply-引数"></a>
### 引数

- `reply` — 文字列: "serial:数量";複数の位置は |, ; で区切られます。またはカンマ。 : の代わりに = と言いましょう。シリアル - GetShopList からの ID の位置、10 進数または 0x、graphic および ID セラーではありません。数量は、スタックの数ではなく、1 の正の整数です。それがなければ、1 が取られます。 「accept」は大文字と小文字を区別しません。「1」は下書きウィンドウを確認します。空の行を指定すると、空の応答でトランザクションがキャンセルされます。

<a name="uo-sendshopreply-戻り値"></a>
### 戻り値

void - 戻り値はありません。true/false、金額、購入確認のいずれもありません。サーバーはトランザクションが有効かどうかを判断します。送信後、更新されたアイテム、ゴールド、またはサーバー メッセージを確認してください。

<a name="uo-sendshopreply-動作"></a>
### 動作

- まず、通常のゲームアクションとして、目的の NPC から売買を開始し、サーバーがオファーするのを待ちます。これらのチーム自体は売り手を探したり、取引を開いたり、個人ベンダーの価格を設定したり、チェスト間でアイテムを転送したりすることはありません。販売者のID はパラメータとして渡されません。複数のオファーの場合、最後のオファーが使用されます。
- マネージャーでは、オファーはゲーム セッションに保存されます。グラフィカル クライアントを閉じると提案とドラフトが保存され、開くとウィンドウが復元されます。ストア自体を閉じる、応答する、サーバーを閉じる、または接続を切断すると、オファーは削除されます。自動購入/自動販売 Bad Newbie はスクリプトの前に処理できます。
- 読み取りではサーバーにリクエストは送信されません。これはすでに受け取った供給のスナップショットであり、NPC の現在の在庫を保証するものではありません。数量フィールドには、行/スタックの数ではなく、単位が反映されます。 ArrayLength(行) は位置をカウントします。ここでの価格は GetShopList となります。 SendShopReplyは価格を受け入れません。
- 明示的なリストはドラフトを置き換えるものであり、ドラフトには追加されません。 1 つの serial を繰り返すと数量が加算されます。合計は、オファー内の商品の合計数量によって制限されます。不明な serial、数量が正しくないか、正ではない場合、送信する前に応答全体が拒否され、オファーが保存されます。文がない場合、SendShopReply はエラーを報告します。 「0」行は元に戻すコマンドではありません。使用 ""。

<a name="uo-sendshopreply-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-sendshopreply-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="uo-sendshopreply-1最初の位置のユニットを-3-つまで選択---直接スクリプト"></a>
#### 1。最初の位置のユニットを 3 つまで選択 - 直接スクリプト

**引数と実行の流れ：**

- 最大 3 の最初の位置のユニットが選択されます。 serialは皮膚が硬いわけではありません。購入オファーの場合は購入、販売オファーの場合は販売です。どのオファーを開いているかを確認してください。

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-sendshopreply-2予算内で一度に-1-つの項目を選択---スクリプト機能"></a>
#### 2。予算内で一度に 1 つの項目を選択 - スクリプト機能

**引数と実行の流れ：**

- 購入オファーのみ: 予算 30、タイプ 0x0E21。価格がプラスで残りの予算内にある場合、対象となる各アイテムから 1 つのユニットが選択されます。文字列は |; を使用して連結されます。 1 つの SendShopReply は選択範囲全体を送信します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-sendshopreply-3ウィンドウドラフトの確認---スクリプトクラス"></a>
#### 3。ウィンドウドラフトの確認 - スクリプトクラス

**引数と実行の流れ：**

- ストアウィンドウで数量を事前に選択します。 「accept」はまさにこのドラフトを送信します。ゲームウィンドウを閉じると保存されます。何も選択されていない場合は、空の応答が送信されます。 「1」は確認の同義語であり、serial の件名ではありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="uo-sendshopreply-4オファーをキャンセル---直接スクリプト"></a>
#### 4。オファーをキャンセル - 直接スクリプト

**引数と実行の流れ：**

- 空の行は空の応答を送信し、アクティブなオファーを閉じます。 GetShopList チェックは、商品がない場合に呼び出されるのを回避しますが、空の文と不在の文を区別しません。

<a name="uo-sendshopreply-shop-リスト--売買リスト"></a>
### Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendshopreply-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**引数:** `reply` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuosendshopreply).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgesendshopreply): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `reply.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautobuydelay"></a>
## UO.SetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uosetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uosetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uosetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uosetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautobuydelay)

### C# シグネチャ

```csharp
void UO.SetAutoBuyDelay(object? value);
```

### 用途

自動購入の遅延.

### パラメーター

`value` — 自動購入の遅延. ミリ秒. `0…65535`.

### 戻り値

`void`.

初期値: `3`.

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,SetAutoBuyDelay 0
```

---

<a name="uo-setautoselldelay"></a>
## UO.SetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uosetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uosetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uosetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uosetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautoselldelay)

### C# シグネチャ

```csharp
void UO.SetAutoSellDelay(object? value);
```

### 用途

自動売却の遅延.

### パラメーター

`value` — 自動売却の遅延. ミリ秒. `0…65535`.

### 戻り値

`void`.

初期値: `3`.

### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

### 実際の動作

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,SetAutoSellDelay 0
```

---

<a name="uo-shop"></a>
## UO.Shop

[Українська](UO-Topic-shops-vendors#uoshop) · [Русский](RU-UO-Topic-shops-vendors#uoshop) · [English](EN-UO-Topic-shops-vendors#uoshop) · [Deutsch](DE-UO-Topic-shops-vendors#uoshop) · [Français](FR-UO-Topic-shops-vendors#uoshop) · [Italiano](IT-UO-Topic-shops-vendors#uoshop) · [Español](ES-UO-Topic-shops-vendors#uoshop) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoshop) · [日本語](JA-UO-Topic-shops-vendors#uoshop) · [한국어](KO-UO-Topic-shops-vendors#uoshop)

<a name="uo-shop-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Shop();
```

貿易ラインのローカルリストを出力します。

<a name="uo-shop-引数"></a>
### 引数

パラメータはありません。

<a name="uo-shop-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-shop-動作"></a>
### 動作

- ExecuteLegacyManualAlias は、bridge.GetShopList を読み取り、「|」を介して行を連結します。 SystemMessage用。出品者メニューが開かず、売買も行われません。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

<a name="uo-shop-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-shop-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="uo-shop-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 貿易ラインのローカルリストを出力します。

```csharp
UO.Shop();
```

<a name="uo-shop-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は、bridge.GetShopList を読み取り、「|」を介して行を連結します。 SystemMessage用。出品者メニューが開かず、売買も行われません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="uo-shop-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shop-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-vendormenu"></a>
## UO.VendorMenu

[Українська](UO-Topic-shops-vendors#uovendormenu) · [Русский](RU-UO-Topic-shops-vendors#uovendormenu) · [English](EN-UO-Topic-shops-vendors#uovendormenu) · [Deutsch](DE-UO-Topic-shops-vendors#uovendormenu) · [Français](FR-UO-Topic-shops-vendors#uovendormenu) · [Italiano](IT-UO-Topic-shops-vendors#uovendormenu) · [Español](ES-UO-Topic-shops-vendors#uovendormenu) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uovendormenu) · [日本語](JA-UO-Topic-shops-vendors#uovendormenu) · [한국어](KO-UO-Topic-shops-vendors#uovendormenu)

<a name="uo-vendormenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

セラーを使用するか、永続的なメニューフックを登録します。

<a name="uo-vendormenu-引数"></a>
### 引数

- `vendor` — 引数を 1 つ持つフォーム: serial/売り手オブジェクトのエイリアス。
- `menu` — 2 つの引数を持つフォーム: タイトルとメニュー要素 (両方ともテキスト)。これは別の操作です。最初の引数は serial ではありません。
- `choice` — 2 つの引数を持つフォーム: タイトルとメニュー要素 (両方ともテキスト)。これは別の操作です。最初の引数は serial ではありません。

<a name="uo-vendormenu-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-vendormenu-動作"></a>
### 動作

- 1 つの引数は、bridge.UseObject を呼び出します。 2 つの引数は、bridge.AddMenuHook(menu,choice,true) を呼び出します。ここで、true は反復可能なフックを意味します。
- 自動的に売買することはありません。メニューを開いて選択する方法はサーバーによって決定されます。登録されたフックは、キャンセルされるまで、次の一致するメニューで動作します。
- メニュー/選択フォームの場合、マネージャーはタイトルにプロンプ​​トが含​​まれる最初のメニューを選択します (大文字と小文字は区別されません)。 SessionMenu は、名前に選択肢が含まれる最初の項目を選択します。これも大文字と小文字は区別されません。 Blank text is suitable for anyone;数値テキストは名前の一部であり、インデックスではありません。選択が成功すると、応答が送信され、ローカル メニューが閉じます。ワンタイムフックは、選択が成功した後にのみ削除されます。 a permanent hook remains.

<a name="uo-vendormenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-vendormenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="uo-vendormenu-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- セラーを使用するか、永続的なメニューフックを登録します。

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-vendormenu-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 1 つの引数は、bridge.UseObject を呼び出します。 2 つの引数は、bridge.AddMenuHook(menu,choice,true) を呼び出します。ここで、true は反復可能なフックを意味します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

<a name="uo-vendormenu-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 自動的に売買することはありません。メニューを開いて選択する方法はサーバーによって決定されます。登録されたフックは、キャンセルされるまで、次の一致するメニューで動作します。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-vendormenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**引数:** `vendor` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**引数:** `menu` (Any), `choice` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
