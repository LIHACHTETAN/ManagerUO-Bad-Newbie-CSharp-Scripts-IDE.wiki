[Українська](API-UO-GetMobile) · [Русский](RU-API-UO-GetMobile) · [English](EN-API-UO-GetMobile) · [Deutsch](DE-API-UO-GetMobile) · [Français](FR-API-UO-GetMobile) · [Italiano](IT-API-UO-GetMobile) · [Español](ES-API-UO-GetMobile) · [繁體中文](ZH-TW-API-UO-GetMobile) · [日本語](JA-API-UO-GetMobile) · [한국어](KO-API-UO-GetMobile)

# UO.GetMobile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetMobile(object? arg0);
```

物件の記録を1件ずつコンパクトにまとめたID。

## 引数

- `ID` — 特定のオブジェクトのシリアル/ID: int、10 進数/16 進数の文字列、またはセットエイリアス self、backpack、lasttarget、lastobject または名前 AddObject。これはgraphic/typeではありません。

## 戻り値

9 フィールドの配列: [0] int serial、[1] string 名前、[2] int X、[3] int Y、[4] int Z、[5] int HP、[6] int MaxHP、[7] int 悪名、[8] int 方向0..7。未知の ID の場合、配列には 9 フィールドもあります。渡された ID が保存され、名前は空で、使用できない数値プロパティは 0 です。これは TMobile の完全な Pascal レコードではありません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- フィールドが 9 つあるからといって、そのキャラクターの存在が確認されるわけではありません。 Exists を使用してください。コマンド自体は、ID が Mobile に属しているかどうかをチェックしません。アイテムの名前/座標およびゼロ文字プロパティが返される場合があります。
- 他のキャラクターのHP/MaxHPはサーバーから送信されたスケールに依存します。 Z - 機器の層ではなく、高さです。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。キャラクターの名前と健康状態を読み取る - 直接スクリプト

**引数と実行の流れ：**

- ID=self。 [1] は名前、[5]/[6] は現在および最大の HP であり、Mana ではありません。
- 配列には 9 つの固定フィールドがあります。ワールドに入る前に、空の名前と0/0が可能です。

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

### 2。選択した文字の座標を読み取る - スクリプト関数

**引数と実行の流れ：**

- lasttarget は文字を指す必要があります。 [2]/[3]/[4] - 世界の X/Y/Z。
- まず、オブジェクトの存在がチェックされます。ターゲットがバッグ内のアイテムの場合、座標はそのガンプを参照します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選択したモバイル - スクリプト クラスのステータスを確認します。

**引数と実行の流れ：**

- [7] - 悪名を意味します。 [8] - 0..7 の方向。 type のフィールドはありません。
- このコマンドは既知のデータを読み取りますが、キャラクターに指示を出したり、戦闘モードを切り替えたりするものではありません。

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
