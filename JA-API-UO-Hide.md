[Українська](API-UO-Hide) · [Русский](RU-API-UO-Hide) · [English](EN-API-UO-Hide) · [Deutsch](DE-API-UO-Hide) · [Français](FR-API-UO-Hide) · [Italiano](IT-API-UO-Hide) · [Español](ES-API-UO-Hide) · [繁體中文](ZH-TW-API-UO-Hide) · [日本語](JA-API-UO-Hide) · [한국어](KO-API-UO-Hide)

# UO.Hide

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Hide();
void UO.Hide(object? arg0);
```

ロードされたアイテムまたは他の文字を ClassicUO 画面から削除します。干渉する物体の除去に役立ちます。コンテナ内のアイテムを操作して取引し、紙人形やその小さな機器スロットに装備されたアイテムを操作します。

## 引数

- `serial` — 数値 serial またはその 16 進数/10 進数の文字列。ここはtypeではありません。名前付きオブジェクトの場合は、まず GetSerial(name) を介して数値文字列を取得します。引数を指定しないと、ローカル ターゲットが表示されます。

## 戻り値

void - 戻り値はありません。結果を serial、graphic/type、数量、または true/false として割り当てることはできません。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

## 動作

- Hide() はローカル十字線を開き、すぐに制御をスクリプトに返します。ペーパードール上のアイテム、開いたコンテナ内のアイテム、またはワールド内のオブジェクトをクリックします。エスケープすると選択がキャンセルされます。
- Hide(serial) ​​は、読み込まれた既知のオブジェクトに対して即座に動作します。 graphic/type ではなく、特定のスタック/アイテムの serial を渡します。選択したスタックは、量に関係なく完全に非表示になります。
- アイテムはコンテナ内に残ります。数量、所有者、内容、サーバーの状態は変わりません。 FindType/GetContent はまだ見つけることができます。非表示は、検索フィルター、引き継ぎ、削除、非表示スキル、またはサーバー側の非表示ではありません。
- 通常のコンテナ、取引ウィンドウ、および戦利品グリッドは、非表示のアイテムを描画せず、そのアイテムのクリック/ドラッグを受け入れません。このフラグは、ロードされた同じオブジェクトの使用中にウィンドウが再構築されて再度開かれた場合にも保持されます。
- 装備したアイテムはペーパードール、小さなスロット、キャラクター画像から消えます。装備されたままになります。サーバー上のレイヤー、アーマー、状態は変わりません。隠されたローブが下着と重ならなくなりました。マネージャー内のキャラクター画像は同じフラグを使用して更新されます。実際の機器のリストは引き続き利用可能です。
- Hide は自分のキャラクター、土地、スタティックを隠しません。存在しないserialがメッセージを発します。バッグ自体を非表示にしても、すでに開いている内容ウィンドウは閉じられません。また、含まれている各アイテムが自動的に非表示になることもありません。
- 現在の API には個別の再表示コマンドはありません。非表示は、ロードされたオブジェクト インスタンスに属します。クライアント ワールドからオブジェクト インスタンスを削除し、再ロードすると (たとえば、再接続するとき)、フラグがリセットされます。チェストを閉じたり開いたりするだけでは、アイテムの返品が保証されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。開いたチェストにアイテムを隠す - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。クリックすると、選択した項目のみが消えます。サーバー上のチェストの内容は変わりません。

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

### 2。見つかったスタックをバックパックに隠す - スクリプト関数

**引数と実行の流れ：**

- Hide は、検索結果の 0x0EED ではなく、ID を取得します。結果がない場合、呼び出しは実行されません。 Hide からのユニットは true/false で比較できません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。保存されたオブジェクトから特定の項目を非表示にする - スクリプト クラス

**引数と実行の流れ：**

- 名前付きオブジェクトは、最初に GetSerial によって解決されます。 Exists チェックは、メモリ内に存在することを意味しますが、非表示に成功したり、移行が可能ではないことを意味します。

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。画像からローブを削除し、着用したままにします - 直接スクリプト

**引数と実行の流れ：**

- 22 はレイヤー番号であり、serial や type ではありません。まず、ObjAtLayer が serial を受け取り、次に Hide がその特定のものの画像を非表示にします。商品の撤去や譲渡は行っておりません。ペーパードールを再度開いても再表示されません。

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
