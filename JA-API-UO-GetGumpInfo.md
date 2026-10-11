[Українська](API-UO-GetGumpInfo) · [Русский](RU-API-UO-GetGumpInfo) · [English](EN-API-UO-GetGumpInfo) · [Deutsch](DE-API-UO-GetGumpInfo) · [Français](FR-API-UO-GetGumpInfo) · [Italiano](IT-API-UO-GetGumpInfo) · [Español](ES-API-UO-GetGumpInfo) · [繁體中文](ZH-TW-API-UO-GetGumpInfo) · [日本語](JA-API-UO-GetGumpInfo) · [한국어](KO-API-UO-GetGumpInfo)

# UO.GetGumpInfo

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

単一サーバーガンプの識別子と要素の一貫したスナップショットを返します。

## 引数

- `GumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

## 戻り値

配列 - 正確に 5 つの要素: [0] int serial; [1] int ガンプID; [2] 空ではないテキストの配列<string>。 [3] 配列<string> 通常のボタンの説明。 [4] 配列<string> は、ネストされた要素を含む、すべての生きている要素の説明です。このスクリプトによる無効なガンプ、閉じられたガンプ、または無視されたガンプは、空の配列 [] を生成します。最上位ビットのIDは負のintで表されます。空のテキスト配列自体はウィンドウがないことを意味しません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- スナップショット全体が 1 つのゲーム スレッド リクエストでコピーされます。戻った後にウィンドウを変更したり閉じたりしても、保存された配列は変更されません。
- コントロールの説明には、タイプ、ページ、ID、X/Y、寸法が示されます。ボタンにはさらに、ButtonID、アクション、toPage、graphic が含まれます。スイッチ - ID、チェック済み、非アクティブ/アクティブ。テキストにはスペースと =; を含めることができます。文字列はスペースによって無条件に解析できません。
- AddGumpIgnoreByID/AddGumpIgnoreBySerial 現在のスクリプトでこの読み取りのみの結果を非表示にします。 ClearGumpsIgnore はこれらのフィルターを削除します。 GetGumpsCountが減りません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。両方の ID を読み取ります - 直接スクリプト

**引数と実行の流れ：**

- GumpIndex=0 — 最初のサーバーガンプ。長さチェックにより、欠落しているウィンドウ フィールドへのアクセスが保護されます。
- info[0] — serial、info[1] — GumpID;両方とも同じ録音に属します。

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。実際の ButtonID をリストする - スクリプト関数

**引数と実行の流れ：**

- info[3] — ボタンの説明の配列。行の ButtonID フィールドは、応答に ID を指定します。 i は単なる行インデックスであり、ButtonID ではありません。
- ラジオ ボタンはラジオ ボタンであり、通常のボタンのリストではなく、info[4] に表示されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。閉じるまでテキストを保存 - スクリプト クラス

**引数と実行の流れ：**

- info[2] - テキストのコピー。閉じることは、禁止されていないウィンドウ NoClose に対してのみ許可されます。
- 閉じても保存されたテキストは消去されません。既存のウィンドウでは空のテキスト配列も使用できます。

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
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
