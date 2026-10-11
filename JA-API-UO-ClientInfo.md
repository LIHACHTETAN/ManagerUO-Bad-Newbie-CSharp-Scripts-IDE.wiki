[Українська](API-UO-ClientInfo) · [Русский](RU-API-UO-ClientInfo) · [English](EN-API-UO-ClientInfo) · [Deutsch](DE-API-UO-ClientInfo) · [Français](FR-API-UO-ClientInfo) · [Italiano](IT-API-UO-ClientInfo) · [Español](ES-API-UO-ClientInfo) · [繁體中文](ZH-TW-API-UO-ClientInfo) · [日本語](JA-API-UO-ClientInfo) · [한국어](KO-API-UO-ClientInfo)

# UO.ClientInfo

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.ClientInfo();
```

実行中のクライアントに関する簡単な情報を読み取ります。

## 引数

パラメータはありません。

## 戻り値

3 つの string の配列: [0] - 製品名、[1] - 実行中のクライアントのバージョン、[2] - クライアント ディレクトリ。インデックスは 0 で始まります。これは文字列 JSON ではなく、辞書でもありません。

## 動作

- データはRuntimeProductName、RuntimeProductVersion、ClientPathから読み取られます。このコマンドは何も変更せず、サーバーに何も送信しません。
- 一般的なヘルパー関数でインデックスを作成する前に、ArrayLength を使用します。クライアント情報をキャラクター統計やサーバーのバージョンと混同しないでください。
- 現在の ClassicUO クライアントに関する情報を読み取ります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 3 つのフィールドすべてを読み取ります - 直接スクリプト

**引数と実行の流れ：**

- 0 - 製品、1 - バージョン、2 - カタログ。バージョン値は起動時に取得されます。この例では修正されていません。

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

### 2。配列のループ - スクリプト関数

**引数と実行の流れ：**

- ArrayLength はフィールドの数を返します。最後の有効なインデックスは、長さから 1 を引いたものと等しくなります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なクライアント署名取得関数 - スクリプト クラス

**引数と実行の流れ：**

- ClientCaption はタイトルとバージョンの文字列を返します。元の配列は変更されません。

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
