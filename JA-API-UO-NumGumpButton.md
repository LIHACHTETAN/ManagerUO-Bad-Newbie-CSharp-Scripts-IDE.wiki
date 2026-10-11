[Українська](API-UO-NumGumpButton) · [Русский](RU-API-UO-NumGumpButton) · [English](EN-API-UO-NumGumpButton) · [Deutsch](DE-API-UO-NumGumpButton) · [Français](FR-API-UO-NumGumpButton) · [Italiano](IT-API-UO-NumGumpButton) · [Español](ES-API-UO-NumGumpButton) · [繁體中文](ZH-TW-API-UO-NumGumpButton) · [日本語](JA-API-UO-NumGumpButton) · [한국어](KO-API-UO-NumGumpButton)

# UO.NumGumpButton

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.NumGumpButton(object? arg0, object? arg1);
```

厳密なウィンドウ インデックスと正確な ButtonID に基づいて、既存のサーバーのガンプ ボタンをアクティブにします。

## 引数

- `GumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。
- `Value` - int - 通常のボタンの説明からの ButtonID。行番号でも、graphic ボタンでも、GumpID でもありません。

## 戻り値

int (bool) - 1、ウィンドウとボタンが見つかり、ローカルアクションが実行された場合。ウィンドウ/ボタンがない場合は、0。ページを変更すると、1 も返されます。サーバー処理の確認ではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- SwitchPage ボタンはローカルでページを切り替えます。 「アクティブ化」ボタンを押すとガンプ応答が発生します。通常は窓が閉まります。 SendGumpSelect とは異なり、このコマンドにはコントロール ツリー内の既存の ButtonID が必要です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。よく知られているボタンを押す - ダイレクト スクリプト

**引数と実行の流れ：**

- 0 はウィンドウインデックス、77 はインスペクタからの ButtonID の例です。フォームには実際の ID が必要です。

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。最初にウィンドウの種類を確認 - スクリプト関数

**引数と実行の流れ：**

- 0x12345678 は予期される GumpID、100 は ButtonID です。これら 2 つの数字は、異なるスペース ID に属します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。ボタンの前のチェックボックスを変更 - スクリプトクラス

**引数と実行の流れ：**

- 33 - ID チェックボックス、1 - 有効、100 - ID ボタン。チェックボックスの状態は、[アクティブ化] ボタンの応答にのみ含まれます。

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
