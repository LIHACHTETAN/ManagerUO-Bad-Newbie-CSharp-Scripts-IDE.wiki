[Українська](API-UO-NumGumpRadiobutton) · [Русский](RU-API-UO-NumGumpRadiobutton) · [English](EN-API-UO-NumGumpRadiobutton) · [Deutsch](DE-API-UO-NumGumpRadiobutton) · [Français](FR-API-UO-NumGumpRadiobutton) · [Italiano](IT-API-UO-NumGumpRadiobutton) · [Español](ES-API-UO-NumGumpRadiobutton) · [繁體中文](ZH-TW-API-UO-NumGumpRadiobutton) · [日本語](JA-API-UO-NumGumpRadiobutton) · [한국어](KO-API-UO-NumGumpRadiobutton)

# UO.NumGumpRadiobutton

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.NumGumpRadiobutton(object? arg0, object? arg1, object? arg2);
```

サーバーガンプのラジオボタンの状態をインデックスによって設定します。

## 引数

- `GumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。
- `RadiobuttonID` - int - ガンプの説明の正確な ID 要素。これは要素のシリアル番号ではありません。欠落している ID はインデックスに置き換えられません。
- `Value` — int — 1 有効/選択、0 無効。ゼロ以外の数値、true およびチェックされた値も認識されます。 0 と 1 が推奨されます。

## 戻り値

int (bool) — 1、必要な要素が見つかり、その最終値が指定された値と一致する場合。 0 インデックスが無効であるか、ID/要素タイプが欠落しているか、フィールドが正確な値を取得していない場合。すでに設定されている値を再設定することも成功します。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- ローカル状態を変更します。フィールドとチェックされたラジオ ボタンが送信され、その後ボタンの応答が送信されます。
- ラジオ ボタンを選択すると、同じグループの隣接するラジオ ボタンの選択が解除されます。通常のチェックボックスは独立しています。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。値を設定して結果を確認する - 直接スクリプト

**引数と実行の流れ：**

- 0 — ウィンドウインデックス。 33 — 正確な RadiobuttonID。 1 - 新しい値。ガンプの 33 を ID に置き換えます。

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。値のクリア - スクリプト関数

**引数と実行の流れ：**

- 0 はフィールドをクリアするか、チェックを外します。フィールドの新しい値ではなく、変更が成功したことが返されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

### 3。返信前に入力 - スクリプト クラス

**引数と実行の流れ：**

- 100 - サーバー ButtonID 確認の例;ウィンドウの ID を交換する必要があります。 0 ～ SendGumpSelect(0,100) はウィンドウインデックスです。
- 答えによってガンプが閉じられ、インデックスが変更される可能性があります。 send はローカル送信を意味し、サーバーによって確認されていない操作の結果を意味します。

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
