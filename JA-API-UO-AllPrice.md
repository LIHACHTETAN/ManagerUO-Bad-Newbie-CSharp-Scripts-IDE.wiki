[Українська](API-UO-AllPrice) · [Русский](RU-API-UO-AllPrice) · [English](EN-API-UO-AllPrice) · [Deutsch](DE-API-UO-AllPrice) · [Français](FR-API-UO-AllPrice) · [Italiano](IT-API-UO-AllPrice) · [Español](ES-API-UO-AllPrice) · [繁體中文](ZH-TW-API-UO-AllPrice) · [日本語](JA-API-UO-AllPrice) · [한국어](KO-API-UO-AllPrice)

# UO.AllPrice

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AllPrice();
void UO.AllPrice(object? arg0);
void UO.AllPrice(object? arg0, object? arg1);
```

仕入先の在庫に品目を置いた後、自動価格入力を有効にします。チーム自体がアイテムを運ぶわけではありません。まずモードをオンにしてから、項目をドラッグします。価格は、対応するサーバーリクエストの後にのみ送信されます。 2 番目のパラメーターは、項目の TYPE をフィルターします。

## 引数

- `price` — 最初のパラメータは、0 から 2147483647 までの公開アイテム/スタック全体の価格です。 125 は価格 125 を意味します。 0 - 明らかにゼロ価格 (サーバーで許可されていれば無料)、シャットダウンなし。負の値を指定するとモードがオフになります。引数なしのUO.AllPrice() を推奨します。
- `type` — 2 番目のオプションのパラメーターは、TYPE/0 から 65535 までのグラフィック、数値または 16 進文字列 (0x0EED など) です。 0 または不在 - あらゆるタイプ。アイテムのシリアル番号とオブジェクト名が適切ではありません。カラーはフィルタリングされていません。

## 戻り値

void: 値がありません。 Activate AllPrice はアクティブ化を報告します。送信された価格の行は、サーバーによって確認された価格の受け入れではなく、応答が送信されたことを示します。

## 動作

- このモードは、オフになるまで後続の転送に適用されます。包含/転送前にすでに保留されていた価格リクエストは、自動的には入力されません。ベンダー/ストアの名前変更リクエストには応答しません。
- コンテナがクライアントに知られている別の文字/NPC に属している必要があります。ベンダーを管理する権利と価格の妥当性はサーバーによってチェックされます。キャラクターの通常のバックパック、地面にあるチェスト、および土地には自動価格が適用されません。
- 標準ベンダーの場合、cliloc 1043303 価格リクエストはクライアントの言語に関係なく認識されます。 「価格を入力してください」、「価格を入力してください」、「価格を入力してください」、「価格を入力してください」、または「価格を入力してください」で始まるシステム テキスト プロンプトもサポートされています。不明な招待状は手動で応答するために残されます。
- ASCII および Unicode サーバー クエリがサポートされています。招待状が 10 秒以内に届かない場合、遅延返信はキャンセルされます。一括転送中はキューも停止します。すでに送信された返信は取り消されません。
- 他の TYPE アイテムには価格が付けられません。 MassMove が有効な場合、次の送信は価格リクエストが処理されるまで待機します。不明なリクエストまたは不適切なリクエストは、アイテムの混同を避けるためにキューを停止します。
- AllPrice() は保留中の価格をクリアし、モードをオフにします。 TerminateAll()、終了、死亡、またはカードの変更も自動価格をリセットします。このコマンドは、すでにリストされている製品の価格を変更しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。任意のタイプの後続アイテムに対する単一の価格 - 直接スクリプト

**引数と実行の流れ：**

- Price=125 — 各アイテムの合計価格。 type なし: すべてのタイプが適しています。
- 発売後、ベンダーの在庫に手動でアイテムを追加します。顧客は価格リクエストに 125 で応答します。後続の各アイテムには、スイッチがオフになるまで同じ価格が適用されます。
- Print はアクションが似ているだけです。この手順自体は何も転送しません。

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### 2。指定されたタイプのみの自動価格 - スクリプト関数

**引数と実行の流れ：**

- salePrice は価格=250 として送信されます。 itemType は、別製品の serial ではなく、type=0x0F7A として送信されます。
- 価格 250 は、表示されているスタック全体を指します。このコマンドは、価格にその中のユニット数を乗算しません。
- 他のタイプは自動応答なしのままです。これらの場合は、価格を手動で入力するか、別のフィルターで AllPrice を含めます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

### 3。アイテムを無料で明示的に公開する - スクリプト クラス

**引数と実行の流れ：**

- Price=0 — 文字列 0 を価格としてサーバーに送信します。これはダイアログをキャンセルしたりシャットダウンしたりするものではありません。
- type=0x0F7A は、無料価格をこのタイプに制限します。無料セールの動作はサーバーのルールによって異なります。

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

### 4。自動価格設定を無効にする - 直接スクリプト

**引数と実行の流れ：**

- 引数なし: モードはオフになり、保留中の応答は削除されます。
- サーバーによってすでに設定されている価格は変更されません。ユーザーは次の価格リクエストを自分で入力します。

## Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

```csharp
UO.AllPrice();
```
