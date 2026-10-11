[Українська](API-UO-GumpExists) · [Русский](RU-API-UO-GumpExists) · [English](EN-API-UO-GumpExists) · [Deutsch](DE-API-UO-GumpExists) · [Français](FR-API-UO-GumpExists) · [Italiano](IT-API-UO-GumpExists) · [Español](ES-API-UO-GumpExists) · [繁體中文](ZH-TW-API-UO-GumpExists) · [日本語](JA-API-UO-GumpExists) · [한국어](KO-API-UO-GumpExists)

# UO.GumpExists

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

1 つのセレクターまたは正確なペア serial/GumpID を使用して、サーバー Gump の存在を確認します。

## 引数

- `id` — 1 つの引数形式: 数値 serial、GumpID、または 0 のインデックス。 -1 はここで最後のガンプを選択しません。
- `firstId` — 2 つの引数形式: 数値 32 ビット serial (最上位ビットの負の int を含む)。
- `secondId` — 2 つの引数形式: 正確な 32 ビット GumpID。 0 はワイルドカードではなく正確な数値です。 -1 のみ、serial/GumpID/index として firstId の 1 引数のチェックに戻ります。

## 戻り値

int - 1、対応するウィンドウが現在存在する場合。それ以外の場合は、0。インデックス、serial、または一致の数は返されません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- このチェックではウィンドウの選択や予約は行われません。ペア ID は全体としてチェックされます。最上位ビットを含むID はフィルターを無効にしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。既知の ID をチェック - 直接スクリプト

**引数と実行の流れ：**

- 0x87654321 — 目的の GumpID または serial。 1 つの引数は、これらのスペース ID を区別しません。

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

### 2。正確なペアの確認 - スクリプト関数

**引数と実行の流れ：**

- 最初の番号は serial、2 番目の番号は GumpID です。符号付き int では両方とも負ですが、比較ではすべての 32 ビットが保持されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。保存された識別子の確認 - スクリプト クラス

**引数と実行の流れ：**

- info[0]/info[1]は同じ画像に属します。存在 = 1 はペアが現在存在することを意味します。同じペアで再度開いたウィンドウは、前のウィンドウと変わりません。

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
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
