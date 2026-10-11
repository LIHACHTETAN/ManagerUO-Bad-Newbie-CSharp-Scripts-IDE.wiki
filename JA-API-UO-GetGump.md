[Українська](API-UO-GetGump) · [Русский](RU-API-UO-GetGump) · [English](EN-API-UO-GetGump) · [Deutsch](DE-API-UO-GetGump) · [Français](FR-API-UO-GetGump) · [Italiano](IT-API-UO-GetGump) · [Español](ES-API-UO-GetGump) · [繁體中文](ZH-TW-API-UO-GetGump) · [日本語](JA-API-UO-GetGump) · [한국어](KO-API-UO-GetGump)

# UO.GetGump

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetGump(object? arg0);
dynamic UO.GetGump(object? arg0, object? arg1);
dynamic UO.GetGump(object? arg0, object? arg1, object? arg2);
```

選択したサーバーガンプの 1 つのフィールドを読み取ります。ウィンドウ セレクターを明示的に設定できます。

## 引数

- `gumpId` - (gumpId,識別子) および (gumpId,識別子,キー) 形式の最初の int はオプションです。 int または数値文字列: 最初に正確に一致する GumpID/serial を検索し、次に 0 のインデックスを検索します。 -1 は、このスクリプトによって選択されたガンプであり、存在しない場合は、現在のリストの最後のガンプです。その他の負の int は 32 ビット ID を保持します。これは、NumGump* の厳密な GumpIndex とは対照的に、セレクターです。
- `identifier` - string 大文字と小文字は区別されません。サポートされているすべての値と結果の型は「戻り値」セクションにリストされています。不明な名前は空の文字列を返します。
- `key` - オプションの int、デフォルト - 1。ボタン/テキスト/object/コマンドの場合は 0 でインデックス付けします。これはID コントロールではありません。負のインデックスと範囲外の場合、ボタンの場合は 0 、テキスト フィールドの場合は空の文字列になります。他の識別子はキーを使用しません。

## 戻り値

結果のタイプは識別子によって異なります。 int: buttonlen — 通常のボタンの数。 button — インデックスキーによる ButtonID。 textlen — 使用可能なテキスト要素の数。 injid — 現在のウィンドウ インデックス。返信済み — 0 (回答履歴は保存されません); inclient — 見つかったライブ ウィンドウの場合は 1、存在しない場合は 0。 objectcount — ネストされたコントロールを含むライブ コントロールの数。 string: serial および Gumpid - 16 進文字列 0xXXXXXXXX; text — インデックスキーの要素テキスト。 object — コントロールのタイプ名。コマンド — コントロールの説明 (タイプ、ページ、ID、座標、寸法、サポートされるフィールド)。ウィンドウがない場合、数値識別子は 0 を与え、文字列識別子は空の文字列を与えます。 injid=0 も有効な最初のインデックスです。0 自体はウィンドウが存在しないことを証明しません。これは Array や Pascal TGumpInfo ではありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- SelectGump/InfoGump は、現在のランタイムでのみ選択されたウィンドウを指定します。選択したウィンドウが閉じている場合は、現在のリストの最後の項目が使用されますが、これは必ずしも最新の項目であるとは限りません。
- textlen/text は、サーバー パッケージの元の文字列プールではなく、使用可能なテキスト コントロールを参照します。 object/command は、ライブ コントロールのツリー全体を指します。異なるリストのインデックスを混合することはできません。
- 各呼び出しは現在の状態を個別に読み取ります。一致する serial、GumpID、およびリストの場合は、GetGumpInfo を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。選択したウィンドウのIDを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Gumpid と serial は、すでに 16 進数でフォーマットされた文字列を返します。追加のヘックスは必要ありません。空行は、読み取り時にウィンドウがないことを意味します。

```csharp
var id = UO.GetGump("gumpid");
var serial = UO.GetGump("serial");
UO.Print(id + " / " + serial);
```

### 2。 ButtonID の列挙 - スクリプト関数

**引数と実行の流れ：**

- buttonlen — ボタンの数。 i は、0 から count-1 までの行のインデックスです。ボタン - ID は、グラフィックスやインデックスではなく、回答用です。ウィンドウを変更するときは、リストを再読み込みしてください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.GetGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選択後のテキストの読み取り - スクリプト クラス

**引数と実行の流れ：**

- 0x12345678 は GumpID/serial の例です。ID を目的の形式に置き換えてください。 key=0 の text は、最初に使用可能なテキスト コントロールを読み取ります。これはボタンとは異なるリストです。
- SelectGump は、指定されたウィンドウが存在しないことを報告しますが、その後の読み取りはブロックしません。必要に応じて、返された Gumpid を個別に確認してください。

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.GetGump("inclient")))
        {
            var count = UO.GetGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.GetGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
