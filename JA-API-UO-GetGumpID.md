[Українська](API-UO-GetGumpID) · [Русский](RU-API-UO-GetGumpID) · [English](EN-API-UO-GetGumpID) · [Deutsch](DE-API-UO-GetGumpID) · [Français](FR-API-UO-GetGumpID) · [Italiano](IT-API-UO-GetGumpID) · [Español](ES-API-UO-GetGumpID) · [繁體中文](ZH-TW-API-UO-GetGumpID) · [日本語](JA-API-UO-GetGumpID) · [한국어](KO-API-UO-GetGumpID)

# UO.GetGumpID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetGumpID(object? arg0);
```

サーバーの Gump インデックスから GumpID ウィンドウ タイプ ID を読み取ります。

## 引数

- `GumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

## 戻り値

int — 32 ビットのウィンドウ タイプ識別子 GumpID。 0 は無効なインデックスです (ウィンドウ自体に serial=0 が存在する可能性もあります)。最上位ビットが設定されている場合、int は負になります。表示には Hex(value) を使用します。これは被験者の type やインデックスではありません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- 一致する serial/GumpID ペアの場合、1 つの GetGumpInfo、つまり info[0] フィールドと info[1] フィールドを使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 ID を 16 進数で表示 - 直接スクリプト

**引数と実行の流れ：**

- 0 はサーバーリストの最初のインデックスです。 Hex には、負の int のビット表現が格納されます。

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2。チェックリスト境界 - スクリプト関数

**引数と実行の流れ：**

- 不変リストの場合、カウントは最後のインデックスの後にあるため、missing=0 となります。最後の有効なインデックスは count-1 です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3。既知の ID - スクリプト クラスによる開いているウィンドウの検索

**引数と実行の流れ：**

- 0x999 は ID の例です。これを目的のウィンドウの実際の ID に置き換えます。インデックス、ID、serial の所有者は異なる値です。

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```
