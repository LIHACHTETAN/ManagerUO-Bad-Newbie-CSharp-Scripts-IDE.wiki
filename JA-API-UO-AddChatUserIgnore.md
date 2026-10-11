[Українська](API-UO-AddChatUserIgnore) · [Русский](RU-API-UO-AddChatUserIgnore) · [English](EN-API-UO-AddChatUserIgnore) · [Deutsch](DE-API-UO-AddChatUserIgnore) · [Français](FR-API-UO-AddChatUserIgnore) · [Italiano](IT-API-UO-AddChatUserIgnore) · [Español](ES-API-UO-AddChatUserIgnore) · [繁體中文](ZH-TW-API-UO-AddChatUserIgnore) · [日本語](JA-API-UO-AddChatUserIgnore) · [한국어](KO-API-UO-AddChatUserIgnore)

# UO.AddChatUserIgnore

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddChatUserIgnore(object? arg0);
```

送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。

## 引数

- `UserName` はログ送信者の名前です。空の値またはスペースが含まれる値は無視されます。エッジスペースが削除されます。

## 戻り値

`void`。コマンドは正常な追加を返しません。

## 動作

- 送信者名の比較では大文字と小文字は区別されません。一致する名前からのメッセージは、ローカル ログ フィルターによって隠されます。これはサーバー上のプレーヤーをブロックするものではありません。 `UO.ClearChatUserIgnore()` はローカルの名前リスト全体をクリアします。フィルタをクリアしても、すでに表示から除外されているレコードは復元されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。現在のテナントでこの名前の新しいログ エントリを非表示にします。 - 直接スクリプト

**引数と実行の流れ：**

- 現在のテナントでこの名前の新しいログ エントリを非表示にします。

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

### 2。文字列変数を介して名前を渡します。 - スクリプト機能

**引数と実行の流れ：**

- 文字列変数を介して名前を渡します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

### 3。ローカル フィルターに 2 つの名前を追加します。呼び出しはサーバー上でそれらをブロックしません。 - スクリプトクラス

**引数と実行の流れ：**

- ローカル フィルターに 2 つの名前を追加します。呼び出しはサーバー上でそれらをブロックしません。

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```
