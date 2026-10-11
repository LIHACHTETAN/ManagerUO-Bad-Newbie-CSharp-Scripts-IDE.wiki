[Українська](API-UO-CloseClientUIWindow) · [Русский](RU-API-UO-CloseClientUIWindow) · [English](EN-API-UO-CloseClientUIWindow) · [Deutsch](DE-API-UO-CloseClientUIWindow) · [Français](FR-API-UO-CloseClientUIWindow) · [Italiano](IT-API-UO-CloseClientUIWindow) · [Español](ES-API-UO-CloseClientUIWindow) · [繁體中文](ZH-TW-API-UO-CloseClientUIWindow) · [日本語](JA-API-UO-CloseClientUIWindow) · [한국어](KO-API-UO-CloseClientUIWindow)

# UO.CloseClientUIWindow

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

特定のオブジェクトの指定されたタイプのローカル クライアント ウィンドウを閉じます。たとえば、キャラクターの紙人形、ステータス、バックパックのウィンドウを削除できます。このコマンドはゲーム クライアントを閉じず、サーバーのガンプ ボタンにも応答しません。

## 引数

- `UIWindowType` — 必須の数値ウィンドウ コード: 0 — ペーパードール (装備)、1 — キャラクターのステータス、2 — プロフィール、3 — コンテナ。これは 4 つのコードの別個のリストであり、graphic/type 本体や ID サーバーガンプではありません。他の番号ではウィンドウが見つかりません。
- `ID` — ウィンドウが属するオブジェクトのシリアル: 0..2 タイプの場合は self/serial 文字、3 タイプの場合は backpack/serial コンテナ。数値、16 進文字列、または解決可能なオブジェクト エイリアスを受け入れます。これはリスト InfoGumps のウィンドウ番号ではありません。不明なオブジェクトのエイリアスは 0 に変換されます。

## 戻り値

void - 値なし。呼び出しは、var result = および if UO.CloseClientUIWindow(...) なしで、別の行に書き込まれます。適切な開いているウィンドウがない場合は、何も起こりません。コマンドは true/false を返しません。

## 動作

- 両方のパラメータが必要です。ウィンドウクラスとLocalSerialの両方が比較されます。 (3、self) ​​で呼び出すことはバックパックを意味しません。バックパックには backpack が必要です。
- バイパスは、このタイプの開いている、まだ破棄されていないウィンドウに影響します/serial;ゲーム スレッド上で一致するすべてのウィンドウが閉じられます。残りのウィンドウは開いたままになります。
- インターフェイスが閉じても、アイテムはコンテナから削除されず、キャラクターも世界から消えません。繰り返しても問題ありません。ウィンドウがすでに閉じている場合、一致するものはありません。
- サーバー側のダイアログについては、[UO.CloseSimpleGump](JA-API-UO-CloseSimpleGump) と [UO.NumGumpButton](JA-API-UO-NumGumpButton) ​​を学習してください。このコマンドのコード 0..3 はそこには適用されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。紙人形を取り除く - 直接スクリプト

**引数と実行の流れ：**

- キャラクターの装備のウィンドウのみが閉じます。彼のステータス、プロフィール、バックパックは別のウィンドウのままです。

```csharp
UO.CloseClientUIWindow(0, "self");
```

### 2。作業後にバックパックウィンドウを閉じる - スクリプト機能

**引数と実行の流れ：**

- バックパックを開けていない場合、アクションは何も変わりません。このコマンドは項目を移動せず、結果を返しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選択したキャラクターのステータスとプロフィールを削除 - シナリオクラス

**引数と実行の流れ：**

- 1 - ステータス、2 - プロフィール。 ID は選択した mobile の serial です。ここで、ASC(text,0) は、文字列 serial を予備の 0 を含む数値に解析します。ユーザー プロシージャはウィンドウの存在について何も保証しません。どちらの呼び出しにも Unit があります。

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
