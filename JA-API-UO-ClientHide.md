[Українська](API-UO-ClientHide) · [Русский](RU-API-UO-ClientHide) · [English](EN-API-UO-ClientHide) · [Deutsch](DE-API-UO-ClientHide) · [Français](FR-API-UO-ClientHide) · [Italiano](IT-API-UO-ClientHide) · [Español](ES-API-UO-ClientHide) · [繁體中文](ZH-TW-API-UO-ClientHide) · [日本語](JA-API-UO-ClientHide) · [한국어](KO-API-UO-ClientHide)

# UO.ClientHide

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.ClientHide(object? arg0);
```

serial のロード済みアイテムまたはその他のキャラクター (コンテナ、ペーパードール、装備アイテムなど) を ClassicUO 表示のみで非表示にします。

## 引数

- `ObjID` — ロードされた特定のオブジェクトのシリアル: int または 16 進数/10 進数の文字列。これはgraphic/typeではありません。保存名にはGetSerial(名前)を使用します。パラメータは必須です。光景は現れない。

## 戻り値

ブリッジコマンド送信後、int 1。履歴結果はオブジェクトの存在を確認しません。不明な serial または self であってもブリッジは失敗を出力し、ランタイムは 1 を返します。この値を、非表示が成功するかどうかのテストとして使用しないでください。互換性メタデータには object? が表示されます。

## 動作

- 引数は 1 つだけ必要です。マウスで選択するには、UO.Hide() を使用します。
- Hide(serial) ​​は、読み込まれた既知のオブジェクトに対して即座に動作します。 graphic/type ではなく、特定のスタック/アイテムの serial を渡します。選択したスタックは、量に関係なく完全に非表示になります。
- アイテムはコンテナ内に残ります。数量、所有者、内容、サーバーの状態は変わりません。 FindType/GetContent はまだ見つけることができます。非表示は、検索フィルター、引き継ぎ、削除、非表示スキル、またはサーバー側の非表示ではありません。
- 通常のコンテナ、取引ウィンドウ、および戦利品グリッドは、非表示のアイテムを描画せず、そのアイテムのクリック/ドラッグを受け入れません。このフラグは、ロードされた同じオブジェクトの使用中にウィンドウが再構築されて再度開かれた場合にも保持されます。
- 装備したアイテムはペーパードール、小さなスロット、キャラクター画像から消えます。装備されたままになります。サーバー上のレイヤー、アーマー、状態は変わりません。隠されたローブが下着と重ならなくなりました。マネージャー内のキャラクター画像は同じフラグを使用して更新されます。実際の機器のリストは引き続き利用可能です。
- Hide は自分のキャラクター、土地、スタティックを隠しません。存在しないserialがメッセージを発します。バッグ自体を非表示にしても、すでに開いている内容ウィンドウは閉じられません。また、含まれている各アイテムが自動的に非表示になることもありません。
- 現在の API には個別の再表示コマンドはありません。非表示は、ロードされたオブジェクト インスタンスに属します。クライアント ワールドからオブジェクト インスタンスを削除し、再ロードすると (たとえば、再接続するとき)、フラグがリセットされます。チェストを閉じたり開いたりするだけでは、アイテムの返品が保証されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。既知の ID - 直接スクリプトによる項目の非表示

**引数と実行の流れ：**

- ObjID は特定のアイテムであり、その type ではありません。ディスプレイから消え、コンテナ内に残ります。

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。見つかったスタックを非表示にする - スクリプト関数

**引数と実行の流れ：**

- FindType は、backpack 内の任意の色の graphic 0x0EED を検索します。返された serial は ClientHide に送信されます。スタック全体が完全に非表示になります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。名前付きオブジェクトの使用 - スクリプト クラス

**引数と実行の流れ：**

- GetSerial は、以前に保存された装飾名を解決します。アイテムは、コンテナを開けるなど、最初にロードする必要があります。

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
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
