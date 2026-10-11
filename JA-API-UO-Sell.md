[Українська](API-UO-Sell) · [Русский](RU-API-UO-Sell) · [English](EN-API-UO-Sell) · [Deutsch](DE-API-UO-Sell) · [Français](FR-API-UO-Sell) · [Italiano](IT-API-UO-Sell) · [Español](ES-API-UO-Sell) · [繁體中文](ZH-TW-API-UO-Sell) · [日本語](JA-API-UO-Sell) · [한국어](KO-API-UO-Sell)

# UO.Sell

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Sell(object? arg0);
void UO.Sell(object? arg0, object? arg1);
void UO.Sell(object? arg0, object? arg1, object? arg2);
```

現在の Bad Newbie プロファイルのメインのデフォルト リストで自動販売ルールを作成、更新、または削除します。このコマンドは、NPC 販売者のオファーの今後の処理を構成します。売買を指示せず、店舗を開設せず、取引を確認しません。完全な手順: [ストアの掲載情報](JA-Shop-Lists)。

## 引数

- `type` - グラフィック製品 0..65535: 例: 0x0F7A - ブラックパール、0x0F51 - ダガー。これはベンダー/アイテムの serial ではなく、キャラクターの body でもありません。負の数値または 65535 より大きい数値は拒否されます。ここでの0xFFFFは特定のgraphicであり、すべての商品のマスクではありません。
- `color` — 製品の色相: 負の数または 0xFFFF — 任意。 0 - 未塗装品のみ。正確な hue には、0..65534 を使用します。この範囲外の色は使用しないでください。正の値は ushort に変換されます。デフォルトは1です。
- `quantity` — 受け取った 1 店舗あたりの商品の単位数。スタックの数やバックパック内の望ましいバランスではありません。ポジは65535に限ります。 0/negative は、一致ルール type+color をデフォルトから削除します。それは「全量」ではありません。デフォルトは1です。

## 戻り値

void - 値なし。 var result = および if を使用せずに、別の回線で呼び出します。呼び出しの終了は、トランザクションの成功ではなく、セットアップの終了を意味します。プロファイルがない場合、または無効な graphic の場合、ルールは作成されません。誤差の数値結果はありません。実際のトランザクションをバックパックの中身、ゴールド、サーバーの応答で確認します。

## 動作

- Sell は 1 から 3 までの引数を受け入れます。右側の色=-1、数量=1が欠品しています。
- デフォルトでは、ルールキーはgraphic、マスクはhueです。繰り返し呼び出すと、このルールの数量およびその他のフィールドが置き換えられます。前の制限に加えて別の制限が追加されることはありません。価格/名前を指定しないと、これらのフィールドに対する以前の制限が削除されます。
- 新しい/更新された Enabled=true ルール。一般的な売買スイッチはルールの存在に基づいて設定され、プロファイルが保存されます。無効になっているデフォルト リスト自体は自動的に有効になりません。一般モードとリストの両方を設定で有効にする必要があります。他の名前付きリストは変更されません。
- 商品リストが到着すると処理が始まります。この制限は、1 つのルールに一致する行の合計で消費されます。各位置について、最初に一致する有効なルールが使用されます。ルールが有効な間、ストアを再開すると、新しいオファーと新しい制限が提供されます。
- Bad Newbie で完全に動作します。クラシックでは、この自動化は無効になっています。パラメータ内の名前 NPC または保存されたリストの名前を置き換えないでください。 [AutoBuyEx](JA-API-UO-AutoBuyEx) は購入時に価格/名前フィルターを追加します。 [ClearShopList](JA-API-UO-ClearShopList) ​​は両方のオートメーションを完全にリセットします。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ダガー 1 個の販売を許可 - 直接スクリプト

**引数と実行の流れ：**

- 0x0F51 - graphic ダガー、任意の hue、1 - 文ごとに 1 つ。チームは特定の serial を選択せず​​、アイテムの有用性や価値をテストしません。アイテムの正確な type/色を選択してください。

```csharp
UO.Sell(0x0F51);
```

### 2。特定の色のローブのみを販売するのはスクリプトの機能です

**引数と実行の流れ：**

- 0x1F03 は標準の graphic ローブの例であり、0x0044 は hue の例です。両方を製品と交換してください。 5 — 価格ではなく単位。最低価格と名前パラメーター Sell/AutoSell は受け入れられません。サーバーは販売オファーに商品を含める必要があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Sell(0x1F03, 0x0044, 5);
    return null;
}
```

### 3。 NPC - スクリプトクラスに進む前に 2 種類の販売を無効にします

**引数と実行の流れ：**

- プロシージャ名は任意です。 itemType と hue はそのパラメータです。他のルール、購入、およびカスタムの名前付きリストは保持されます。別の有効なリストでもこれらのアイテムを販売している場合は、設定を通じてそのリスト内の対応するルールを無効にします。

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
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.Sell(itemType, hue, 0);
    }
}
```
