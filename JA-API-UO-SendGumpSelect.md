[Українська](API-UO-SendGumpSelect) · [Русский](RU-API-UO-SendGumpSelect) · [English](EN-API-UO-SendGumpSelect) · [Deutsch](DE-API-UO-SendGumpSelect) · [Français](FR-API-UO-SendGumpSelect) · [Italiano](IT-API-UO-SendGumpSelect) · [Español](ES-API-UO-SendGumpSelect) · [繁體中文](ZH-TW-API-UO-SendGumpSelect) · [日本語](JA-API-UO-SendGumpSelect) · [한국어](KO-API-UO-SendGumpSelect)

# UO.SendGumpSelect

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.SendGumpSelect(object? arg0);
int UO.SendGumpSelect(object? arg0, object? arg1);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2, object? arg3);
```

選択したサーバー ガンプの ButtonID を送信します。

## 引数

- `triggerId` - int または数値文字列 - サーバーの ButtonID。 0 は通常、クローズ/失敗を意味しますが、正確なアクションはサーバーによって決定されます。ツリー内に表示される ButtonID は必要ありません。
- `gumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。 2 つの引数形式 (gumpIndex、triggerId) でのみ使用されます。
- `serial` — 3/4 引数形式では、数値 32 ビット serial。 0 または -1 はフィルター serial を無効にします。最上位ビットを持つ負の数値を含む残りの数値は正確に比較されます。
- `gumpId` — 3/4 引数形式では、数値の 32 ビット GumpID。 0 または -1 は、GumpID フィルターを無効にします。 16 進文字列が許可されます。名前 AddObject はここでは許可されません。
- `timeout` — オプションの 4 番目の引数。一致する ID ペアを待機する int ミリ秒。デフォルトでは、0 は即時試行 1 回です。マイナスは0に限定されます。再チェック間隔 20 ミリ秒。

## 戻り値

int — 1、ライブサーバーガンプが見つかり、応答が呼び出された場合。タイムアウトが経過する前にウィンドウが見つからなかった場合は、0。選択された ID を返さず、サーバーによる結果の確認を待ちません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- 1 つの引数は、このスクリプトによって以前に選択されたガンプを選択します。閉じられている/選択されていない場合 - 現在のリストの最後の要素。 2 つの引数は厳密なインデックスを指定します。 3/4 - フィルター付きの ID のペア。
- 応答の選択と呼び出しは、1 つのゲーム スレッド リクエストで発生します。待機はプロシージャを停止することでキャンセルされます。サーバーの直接応答とページ変更を混同しないでください。SwitchPage ボタンには NumGumpButton が必要です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。選択したウィンドウに返信 - 直接スクリプト

**引数と実行の流れ：**

- SelectGump はタイプを選択します/serial 0x12345678 または不在を報告します。 100 - ボタンID。
- 選択したウィンドウがなくなった場合、1 引数のフォームは最後に使用可能なウィンドウを使用します。厳密な識別を行うには、2 つの ID を含むフォームを使用してください。

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

### 2。最初のリスト項目に返信 - スクリプト関数

**引数と実行の流れ：**

- 0 はインデックス、100 は ButtonID です。 serial=0 ではありませんし、GumpID=100 でもありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。スナップショットからウィンドウに具体的に応答する - スクリプト クラス

**引数と実行の流れ：**

- info[0] - serial、info[1] - GumpID、100 - ButtonID。インデックスを変更しても、応答は別のタイプ/所有者にリダイレクトされません。
- シリアル/GumpID 値0/-1 は制約のないフィルターです。同一のペアは、再オープンされたインスタンスを区別しません。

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。特定のタイプ - 直接スクリプトが必要です

**引数と実行の流れ：**

- 0 はフィルタ serial を無効にします。 0x87654321 — 最上位ビットを含む正確な ID。 100 — ボタン; 2000 — 最大待機時間 (ミリ秒)。無条件のワイルドカードとしては使用されません。

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```
