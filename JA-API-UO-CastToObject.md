[Українська](API-UO-CastToObject) · [Русский](RU-API-UO-CastToObject) · [English](EN-API-UO-CastToObject) · [Deutsch](DE-API-UO-CastToObject) · [Français](FR-API-UO-CastToObject) · [Italiano](IT-API-UO-CastToObject) · [Español](ES-API-UO-CastToObject) · [繁體中文](ZH-TW-API-UO-CastToObject) · [日本語](JA-API-UO-CastToObject) · [한국어](KO-API-UO-CastToObject)

# UO.CastToObject

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.CastToObject(object? arg0, object? arg1);
```

待機オブジェクトのターゲットを配置し、名前または数値 ID で呪文を送信します。

## 引数

- `SpellName` - string は、スペースの代わりにアンダースコアを含む呪文の名前、またはブリッジの場合は数値 ID です。Cast。
- `ObjID` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

## 戻り値

int/論理結果 1 - クライアントはリクエスト Cast を受け入れました。 0 - リクエストは拒否されました。呪文の成功はサーバーによって確認されません。

## 動作

- 文字列形式は CastAtTarget を通過します。数値形式では、WaitTargetObject を入力し、次にブリッジCast を入力します。 Cast が失敗すると、保留中のターゲットはキャンセルされます。承認されると、ticksSpell が更新されます。
- ブリッジは、非正の spellId、接続なし、および無効な文字を拒否します。タイマーはキャストの終了ではなく、送信をマークします。オブジェクトへの影響の結果はサーバーによって異なります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。自分へのご褒美 - 直接脚本

**引数と実行の流れ：**

- Heal は、self を次のサーバー カーソルのターゲットにします。

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

### 2。数値 ID - スクリプト関数

**引数と実行の流れ：**

- 数値形式は ID 4 をクライアントに渡します。 1 はリクエストの送信を意味します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3。 Check Selected Object - Script Class

**引数と実行の流れ：**

- ローカルの存在チェックは、欠落している lasttarget の使用を回避するのに役立ちます。

## 呪文 / 呪文

[呪文/呪文](JA-Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
