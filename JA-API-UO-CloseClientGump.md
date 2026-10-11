[Українська](API-UO-CloseClientGump) · [Русский](RU-API-UO-CloseClientGump) · [English](EN-API-UO-CloseClientGump) · [Deutsch](DE-API-UO-CloseClientGump) · [Français](FR-API-UO-CloseClientGump) · [Italiano](IT-API-UO-CloseClientGump) · [Español](ES-API-UO-CloseClientGump) · [繁體中文](ZH-TW-API-UO-CloseClientGump) · [日本語](JA-API-UO-CloseClientGump) · [한국어](KO-API-UO-CloseClientGump)

# UO.CloseClientGump

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.CloseClientGump(object? arg0);
```

ServerSerial が渡された ID と一致するローカルサーバーのガンプを削除します。

## 引数

- `ID` - int/数値 ID は ServerSerial と比較して大きくなります。これはリスト インデックスでも、ローカル serial でもありません。

## 戻り値

void - 戻り値はありません。

## 動作

- ServerGumpsUnsafe を繰り返し、すべての一致のスナップショットを作成し、Dispose を呼び出します。 0 ボタンまたはフォームの結果をサーバーに送信しません。一致しない場合は何も変わりません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 ID - 直接スクリプトで最初のガンプを閉じる

**引数と実行の流れ：**

- GetGumpID はサーバー ID を提供します。 CloseClientGump は、一致するローカル ウィンドウを削除します。

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。変数からのID - スクリプト関数

**引数と実行の流れ：**

- 目的のサーバーガンプのIDを指定します。一致しないものは受け入れられません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

### 3。再クローズ - スクリプトクラス

**引数と実行の流れ：**

- 通常、最初の Dispose の後、2 回目に閉じるとウィンドウは見つかりません。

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
