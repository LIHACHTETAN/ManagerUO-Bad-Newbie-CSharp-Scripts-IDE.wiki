[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

ロードされたアイテムまたはキャラクターに関する情報を表示します: serial、graphic/type、オブジェクトの色、座標、プロパティ。

## 引数

- `object` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。引数のない形式では、通常のプロシージャは lasttarget を使用します。対話型コマンドでは、マウスでオブジェクトを選択するように求められます。

## 戻り値

void - 戻り値はありません。結果を serial、graphic/type、数量、または true/false として割り当てることはできません。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

## 動作

- オブジェクト タイプによって追加フィールドが決まります。アイテムにはコンテナ、レイヤー、量があります。キャラクターにはHP/Mana/Stamina、悪名、その他の状態があります。アクセスできないオブジェクトは、別のオブジェクトに関する情報ではなく、メッセージを提供します。
- Info はオブジェクトを指します。 InfoGump/InfoGumps - サーバーウィンドウへ、InfoTile - 接地/静的。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。スクリプトからのあなた自身に関する情報 - 直接スクリプト

**引数と実行の流れ：**

- object=self - 自分のキャラクター。
- テキストはジャーナルに出力されます。 Info には戻り文字列がありません。

```csharp
UO.Info("self");
```

### 2。名前付きオブジェクトのチェック - スクリプト関数

**引数と実行の流れ：**

- チェストは AddObject 経由で指定する必要があります。こちらは胸部のserialです。
- Exists では、欠落しているオブジェクトに関する情報のクエリを実行できなくなります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。最後のターゲットと別の読書type - シナリオクラス

**引数と実行の流れ：**

- この手順のInfo()はlasttargetを選択します。
- GetGraphic は、数値 graphic/type を個別に返します。 Info 自体は何も返しません。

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
