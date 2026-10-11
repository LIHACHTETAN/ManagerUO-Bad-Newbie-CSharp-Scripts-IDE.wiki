[Українська](API-UO-IsGumpCanBeClosed) · [Русский](RU-API-UO-IsGumpCanBeClosed) · [English](EN-API-UO-IsGumpCanBeClosed) · [Deutsch](DE-API-UO-IsGumpCanBeClosed) · [Français](FR-API-UO-IsGumpCanBeClosed) · [Italiano](IT-API-UO-IsGumpCanBeClosed) · [Español](ES-API-UO-IsGumpCanBeClosed) · [繁體中文](ZH-TW-API-UO-IsGumpCanBeClosed) · [日本語](JA-API-UO-IsGumpCanBeClosed) · [한국어](KO-API-UO-IsGumpCanBeClosed)

# UO.IsGumpCanBeClosed

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.IsGumpCanBeClosed(object? arg0);
```

サーバーガンプをローカルで右クリックして閉じることが許可されているかどうかを確認します。

## 引数

- `GumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

## 戻り値

int — 1、ウィンドウが存在し、CanCloseWithRightClick が有効な場合。それ以外の場合は、0。これは、閉じたり [キャンセル] ボタンが存在したりした結果ではありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- NoClose は CloseSimpleGump を禁止します。 ButtonID をサーバーに送信する機能は別のアクションです。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。条件付きクローズ - 直接スクリプト

**引数と実行の流れ：**

- 0 — ウィンドウインデックス。検証と閉鎖は別の課題です。インデックスはそれらの間で変わる可能性があります。

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。表示 閉じる 無効 - スクリプト関数

**引数と実行の流れ：**

- 既存のウィンドウの closeable=0 は、ウィンドウが存在しないことを意味するのではなく、ウィンドウを閉じることができないことを意味します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。無効なインデックス - スクリプト クラス

**引数と実行の流れ：**

- -1 はこのインデックス コマンドには無効であり、0 が返されます。これは最後のウィンドウ選択ではありません。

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```
