[Українська](API-UO-GetClilocByID) · [Русский](RU-API-UO-GetClilocByID) · [English](EN-API-UO-GetClilocByID) · [Deutsch](DE-API-UO-GetClilocByID) · [Français](FR-API-UO-GetClilocByID) · [Italiano](IT-API-UO-GetClilocByID) · [Español](ES-API-UO-GetClilocByID) · [繁體中文](ZH-TW-API-UO-GetClilocByID) · [日本語](JA-API-UO-GetClilocByID) · [한국어](KO-API-UO-GetClilocByID)

# UO.GetClilocByID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

ゲーム ファイルから cliloc テンプレートを変換し、渡されたパラメータを置き換えます。

## 引数

- `ClilocID` - 必須 int - オブジェクトの serial や graphic ではなく、ローカライズされたメッセージの ID。たとえば、結果 GetTooltipRec の行 [0] の番号です。
- `Params` — ~1_...~、~2_...~ の順序の置換の必須配列<string>。 1 つのスカラー値が許可されます。これは 1 つの文字列の配列になります。パラメーターのないテンプレートの場合は、空の文字列を渡すことができます。 #number 要素は別の cliloc を参照します。要素は文字列に変換されます。文字列を明示的に渡すことをお勧めします。

## 戻り値

string — Params からの置換を含む翻訳されたテンプレート。 cliloc ローダーがない場合は、空の文字列が返されます。 ID が不明な場合、ロードされた ClilocLoader は、診断テキスト MegaCliloc: この数値と置換されたパラメーターが欠落していますを返します。 cliloc ID または成功サインを返しません。

## 動作

- オブジェクトのプロパティについては、まず GetTooltipRec(ObjID): メッセージ番号とオブジェクトが異なります ID。すべてのプロパティの既製のテキストについては、GetTooltip(ObjID) を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ワイルドカードなしのテンプレート - 直接スクリプト

**引数と実行の流れ：**

- ClilocID=1042971 — 例の番号。必要なものと交換してください。 Params は、単一の空の値として渡される空の文字列です。
- ワイルドカード マーカーのないパターンの場合、パラメーターを空にしてもテキストは変更されません。テンプレートがデータを必要とする場合は、次の例のように配列を渡します。

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

### 2。 2つの値を渡す - スクリプト関数

**引数と実行の流れ：**

- ClilocID=1042971 はテンプレートの例です。 args[0] と args[1] は、最初と 2 番目のパラメーターの位置を占めます。
- インデックス変数宣言[1]は、0から1の2つの要素を作成します。適切なパラメーターが必要な ID テンプレートを使用します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

### 3。最初の不動産の変換 - スクリプト クラス

**引数と実行の流れ：**

- 最初の引数は clilocID プロパティです。 2 つ目は、既製の Params 配列です。
- 少なくとも 1 つのレコードの存在がチェックされます。すべてのパラメータはサーバーから受信され、ID とともに送信されます。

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
