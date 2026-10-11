[Українська](API-UO-GetParent) · [Русский](RU-API-UO-GetParent) · [English](EN-API-UO-GetParent) · [Deutsch](DE-API-UO-GetParent) · [Français](FR-API-UO-GetParent) · [Italiano](IT-API-UO-GetParent) · [Español](ES-API-UO-GetParent) · [繁體中文](ZH-TW-API-UO-GetParent) · [日本語](JA-API-UO-GetParent) · [한국어](KO-API-UO-GetParent)

# UO.GetParent

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetParent(object? arg0);
```

項目の直接の親を読み取ります。

## 引数

- `ObjID` — 特定のオブジェクトのシリアル/ID: int、10 進数/16 進数の文字列、またはセットエイリアス self、backpack、lasttarget、lastobject または名前 AddObject。これはgraphic/typeではありません。

## 戻り値

int - serial コンテナ/キャラクターの所有者。地上のアイテムの場合、クライアントの入力に応じて、0 または -1 (ビット 0xFFFFFFFF) になります。未知のオブジェクトまたはモバイルの場合 - 0。これはコンテナの graphic ではなく、アイテム自体の ID でもなく、ネストされたバッグのルート所有者でもありません。

## 動作

- ローカル項目の Container フィールドは、再帰的な走査やサーバーの呼び出しを行わずに読み取られます。 null の結果を解釈する前に、Exists を確認してください。 Ground は 2 つの有効な表現を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。アイテムのコンテナを見つける - 直接スクリプト

**引数と実行の流れ：**

- アイテムは見つかったスタックの serial です。 type=0x0EEDはFindTypeによってのみ送信されます。
- 親は、バックパックを含むキャラクターではなく、実際のバックパックを示します。

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.GetParent(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。バックパックの所有者を調べる - スクリプト機能

**引数と実行の流れ：**

- 議論の対象はバックパックそのものです。
- 装備したバックパックの親はキャラクターのserialとなります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.GetParent(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 Check Item on Ground - Script Class

**引数と実行の流れ：**

- GetContent("ground") はコンテナの外にあるアイテムを ID に与えます。
- 土地の表現は両方とも有効です。 Exists のない 1 つの null 親だけでは、項目の位置を推測するには十分ではありません。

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.GetParent(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
