[Українська](API-UO-Dye) · [Русский](RU-API-UO-Dye) · [English](EN-API-UO-Dye) · [Deutsch](DE-API-UO-Dye) · [Français](FR-API-UO-Dye) · [Italiano](IT-API-UO-Dye) · [Español](ES-API-UO-Dye) · [繁體中文](ZH-TW-API-UO-Dye) · [日本語](JA-API-UO-Dye) · [한국어](KO-API-UO-Dye)

# UO.Dye

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Dye(object? arg0);
void UO.Dye(object? arg0, object? arg1);
```

転写されたカラーリングアイテムを使用します。 2 番目の引数は、オブジェクト UO.Wait-target を事前に設定します。

## 引数

- `dyeObject` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。
- `target` - オプションのオブジェクト/serial 次のターゲット。 2 番目の引数がないと、新しい目標は設定されません。

## 戻り値

void - 戻り値はありません。

## 動作

- 2 つの引数の形式は、最初に WaitTargetObject(ターゲット) を呼び出し、次に UseObject(dyeObject) を呼び出します。引数が 1 つの形式では、主語のみが使用されます。これはアクションを送信しています。色、着色権、合計はサーバーによって決定されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。染料アイテムの使用 - ダイレクトスクリプト

**引数と実行の流れ：**

- 引数が 1 つの呼び出しでは、ターゲットは指定されません。

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。カラー選択ターゲット - スクリプト関数

**引数と実行の流れ：**

- Target は染料をダブルクリックする前に配置されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。保存された名前 - スクリプト クラス

**引数と実行の流れ：**

- この例では、以前に保存した名前「dye」と「cloth」を使用します。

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
