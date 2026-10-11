[Українська](API-UO-AutoBuy) · [Русский](RU-API-UO-AutoBuy) · [English](EN-API-UO-AutoBuy) · [Deutsch](DE-API-UO-AutoBuy) · [Français](FR-API-UO-AutoBuy) · [Italiano](IT-API-UO-AutoBuy) · [Español](ES-API-UO-AutoBuy) · [繁體中文](ZH-TW-API-UO-AutoBuy) · [日本語](JA-API-UO-AutoBuy) · [한국어](KO-API-UO-AutoBuy)

# UO.AutoBuy

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AutoBuy(object? arg0, object? arg1, object? arg2);
```

現在の Bad Newbie プロファイルのメインのデフォルト リストで自動購入ルールを作成、更新、または削除します。このコマンドは、NPC 販売者のオファーの今後の処理を構成します。売買を指示せず、店舗を開設せず、取引を確認しません。完全な手順: [ストアの掲載情報](JA-Shop-Lists)。

## 引数

- `ItemType` - グラフィック製品 0..65535: 例: 0x0F7A - ブラックパール、0x0F51 - ダガー。これはベンダー/アイテムの serial ではなく、キャラクターの body でもありません。負の数値または 65535 より大きい数値は拒否されます。ここでの0xFFFFは特定のgraphicであり、すべての商品のマスクではありません。
- `ItemColor` — 製品の色相: 負の数または 0xFFFF — 任意。 0 - 未塗装品のみ。正確な hue には、0..65534 を使用します。この範囲外の色は使用しないでください。正の値は ushort に変換されます。必須。
- `Quantity` — 受け取った 1 店舗あたりの商品の単位数。スタックの数やバックパック内の望ましいバランスではありません。ポジは65535に限ります。 0/negative は、一致ルール type+color をデフォルトから削除します。それは「全量」ではありません。必須。

## 戻り値

void - 値なし。 var result = および if を使用せずに、別の回線で呼び出します。呼び出しの終了は、トランザクションの成功ではなく、セットアップの終了を意味します。プロファイルがない場合、または無効な graphic の場合、ルールは作成されません。誤差の数値結果はありません。実際のトランザクションをバックパックの中身、ゴールド、サーバーの応答で確認します。

## 動作

- すべての 3 引数は必須です。これはルール設定であり、待機機能ではありません。
- デフォルトでは、ルールキーはgraphic、マスクはhueです。繰り返し呼び出すと、このルールの数量およびその他のフィールドが置き換えられます。前の制限に加えて別の制限が追加されることはありません。価格/名前を指定しないと、これらのフィールドに対する以前の制限が削除されます。
- 新しい/更新された Enabled=true ルール。一般的な売買スイッチはルールの存在に基づいて設定され、プロファイルが保存されます。無効になっているデフォルト リスト自体は自動的に有効になりません。一般モードとリストの両方を設定で有効にする必要があります。他の名前付きリストは変更されません。
- 商品リストが到着すると処理が始まります。この制限は、1 つのルールに一致する行の合計で消費されます。各位置について、最初に一致する有効なルールが使用されます。ルールが有効な間、ストアを再開すると、新しいオファーと新しい制限が提供されます。
- Bad Newbie で完全に動作します。クラシックでは、この自動化は無効になっています。パラメータ内の名前 NPC または保存されたリストの名前を置き換えないでください。 [AutoBuyEx](JA-API-UO-AutoBuyEx) は購入時に価格/名前フィルターを追加します。 [ClearShopList](JA-API-UO-ClearShopList) ​​は両方のオートメーションを完全にリセットします。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 1 ユニットの試薬の購入を準備する - 直接スクリプト

**引数と実行の流れ：**

- 0x0F7A - graphic 試薬、ID NPC ではありません。数量 - 1;色 - 任意。このフォームでは価格の上限は指定されていません。スクリプト自体は何も言わず、ストアを開きません。このルールは、変更または無効にするまで、後続の文に適用され続けます。

```csharp
UO.AutoBuy(0x0F7A, -1, 1);
```

### 2。 1 つのストア オファーの試薬供給をセットアップする - スクリプト機能

**引数と実行の流れ：**

- 20 - 最大 1 つの店舗応答であり、「数量を 20 に持ってくる」ではありません。 AutoBuy には価格と名前の引数がありません。必要な場合は、AutoBuyEx を使用します。完全な例は以下のリンクから入手できます。物品、資金、サーバーのルールの不足が結果を左右します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoBuy(0x0F7A, 0, 20);
    return null;
}
```

### 3。他のリストをリセットせずに選択したルールを削除します - スクリプト クラス

**引数と実行の流れ：**

- アシスタントは graphic を受け入れます。 AnyHue を持つデフォルト ルールのみが削除されます。個々のルール hue=0 は保持されます。これによって、サーバーに送信済みの取引はキャンセルされません。正確な色を削除するには、ルールの作成に使用したものと同じ hue を渡します。

## Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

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
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuy(itemType, -1, 0);
    }
}
```
