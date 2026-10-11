[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

引数を指定しないと、アクティブなサーバーガンプのリストが開きます。引数付き - 選択されたガンプの詳細なインスペクター。

## 引数

- `gump` - オプションのウィンドウセレクター。 int または数値文字列: 最初に正確に一致する GumpID/serial を検索し、次に 0 のインデックスを検索します。 -1 は、このスクリプトによって選択されたガンプであり、存在しない場合は、現在のリストの最後のガンプです。その他の負の int は、32 ビット ID を保持します。これは、NumGump* の厳密な GumpIndex とは対照的に、セレクターです。

## 戻り値

void - 何も返しません。結果はサーバーまたはboolの確認として解釈されるべきではありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- インスペクタには、serial/GumpID、位置、寸法、ページ、ボタンとその ButtonID、スイッチ、入力フィールド、コントロール ツリーが表示されます。テキストを選択してコピーすることができます。
- 引数なしのInfoGumpは、選択された/最後のウィンドウを使用します。引数なしの InfoGumps は、すべてのウィンドウのインデックスと ID のテーブルを表示します。両方のコマンドの引数により、1 つのウィンドウの詳細なインスペクターが開きます。
- 詳細インスペクタを開くと、検査対象のガンプがSendGumpSelect(buttonId)に選択されます。ウィンドウがない場合は、メッセージが表示されます。これは bool を返しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。インスペクターを開く - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。 InfoGump は選択された/最後のウィンドウを表示し、 InfoGumps はウィンドウのリストを表示します。

```csharp
UO.InfoGumps();
```

### 2。特定の ID - スクリプト関数を調べる

**引数と実行の流れ：**

- 0x87654321 は、最上位ビットを持つ ID の例です。正確に比較され、最後のウィンドウに置き換えられることはありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

### 3。リストを表示してから、特定のウィンドウ - スクリプト クラスを表示します。

**引数と実行の流れ：**

- 最初の呼び出しではリストが表示されます。次に、最初のウィンドウの GumpID が読み取られ、詳細インスペクターが開きます。 ID が同じ場合、最初に一致したものが選択されます。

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
