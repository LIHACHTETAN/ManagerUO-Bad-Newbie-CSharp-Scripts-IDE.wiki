[Українська](API-UO-GumpObject) · [Русский](RU-API-UO-GumpObject) · [English](EN-API-UO-GumpObject) · [Deutsch](DE-API-UO-GumpObject) · [Français](FR-API-UO-GumpObject) · [Italiano](IT-API-UO-GumpObject) · [Español](ES-API-UO-GumpObject) · [繁體中文](ZH-TW-API-UO-GumpObject) · [日本語](JA-API-UO-GumpObject) · [한국어](KO-API-UO-GumpObject)

# UO.GumpObject

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.GumpObject(object? arg0);
```

後続の呼び出しのために既存のサーバー ガンプを選択します。

## 引数

- `id` - int: 最初に LocalSerial または ServerSerial に一致し、次に現在のガンプス リストのインデックス 0 に一致します。これらはIDボタンではありません。
- `gumpId` - int: 最初に LocalSerial または ServerSerial に一致し、次に現在のガンプス リストのインデックス 0 に一致します。これらはIDボタンではありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.SelectGump は _selectedServerGump を保存します。 serial が一致しない場合は、インデックス 0..count-1 を取得します。見つかりません - 選択されたガンプは null になり、メッセージが表示されます。
- Gump が開かず、サーバーに応答が送信されません。インデックスはウィンドウの開閉時に変更されます。安定した選択を行うには、現在の serial/id を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 後続の呼び出しのために既存のサーバー ガンプを選択します。

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.SelectGump は _selectedServerGump を保存します。 serial が一致しない場合は、インデックス 0..count-1 を取得します。見つかりません - 選択されたガンプは null になり、メッセージが表示されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Gump が開かず、サーバーに応答が送信されません。インデックスはウィンドウの開閉時に変更されます。安定した選択を行うには、現在の serial/id を使用します。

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
