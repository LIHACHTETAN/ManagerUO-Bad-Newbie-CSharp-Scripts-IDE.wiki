[Українська](API-UO-HTTP_Body) · [Русский](RU-API-UO-HTTP_Body) · [English](EN-API-UO-HTTP_Body) · [Deutsch](DE-API-UO-HTTP_Body) · [Français](FR-API-UO-HTTP_Body) · [Italiano](IT-API-UO-HTTP_Body) · [Español](ES-API-UO-HTTP_Body) · [繁體中文](ZH-TW-API-UO-HTTP_Body) · [日本語](JA-API-UO-HTTP_Body) · [한국어](KO-API-UO-HTTP_Body)

# UO.HTTP_Body

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.HTTP_Body();
```

このスクリプトの最後の HTTP 応答のテキストを読み取ります。たとえば、HTTP_Get の後、設定を使用して JSON を解析したり、サービスの応答を予期される文字列と比較したりできます。読み取り自体はネットワークに送信されません。

## 引数

パラメータはありません。

## 戻り値

string — 保存されたテキスト。このランタイムの最初のリクエストの前、ストリームの GET の後、およびネットワーク エラーの後 - 空の行。通常の回答には、HTTP 204 など、空の本文もあります。納期の指標として結果を true/false と比較しないでください。

## 動作

- 最後の応答は、スクリプトの現在のランタイムにのみ保存されます。このランタイムの次の GET/POST がこれを置き換えます。同時に実行されている他のスクリプトでは変更されません。回答はプロフィールに保存されません。次のリクエスト以降に必要な場合は、ボディとヘッダーを事前に変数にコピーしてください。
- GET/POST 実行中のスクリプト スレッドでの応答を待ちます。本文のリクエストと読み取りにかかる合計時間は 20 秒です。スクリプトを停止すると待機がキャンセルされます。 HTTP_Body/HTTP_Header 何も期待しません。 FileStream が転送された場合でも、ボディ全体がメモリにロードされます。これは、大きなファイルのストリーミング ダウンロードではありません。
- テキストは、応答の文字セットに従って、エンコードが存在しない/不明である - UTF-8 でデコードされます。答え HTTP 4xx/5xx も読み込まれます。ネットワーク エラーまたはタイムアウトが発生すると、クライアントはエラーを書き込み、本文とヘッダーが空になります。 Try/Catch は、予期される応答のチェックに代わるものではありません。スクリプトキャンセルはさらに延長されます。ローカル ファイルの書き込みまたは無効な引数エラーは、Try/Catch によってキャッチできます。
- HTTP_Body は最後のバッファのみを読み取ります。要求を繰り返したり、応答をクリアしたり、別のスクリプトからデータを返したりすることはありません。バイナリ GET の後には、このテキスト バッファではなく、MemoryStream.ToArray() または保存されたファイルを使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。予期されるテキストを含むアクションのみを許可 - 直接スクリプト

**引数と実行の流れ：**

- サービスは許可を返す必要があります。空のものも含め、別の答えは false になります。この例では解像度を計算するだけです。移動や戦闘を引き起こしません。
- example.com のアドレスは例示的なものであり、そのようなサービスを提供するものではありません。それらを自分のものに置き換えてください。この例を実行すると、実際の HTTP クエリが作成されます。この例では、ゲーム アクションは実行されません。

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2。 2 つの回答から説明を収集 - スクリプト機能

**引数と実行の流れ：**

- まずルート名が保存され、次に説明が要求されます。 routeName がなければ、2 番目の GET が最初の答えを置き換えます。
- example.com のアドレスは例示的なものであり、そのようなサービスを提供するものではありません。それらを自分のものに置き換えてください。この例を実行すると、実際の HTTP クエリが作成されます。この例では、ゲーム アクションは実行されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

### 3。バイナリ ストリームをテキスト バッファから分離する - スクリプト クラス

**引数と実行の流れ：**

- GET と System.IO.MemoryStream の後は、バイトがストリーム内にあり、HTTP_Body は空です。このルールは、二者択一の正解にも適用されます。空のテキストはバイトがないことを意味しません。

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```
