[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

シャードのリストからサーバーを指定し、以降のログイン用の文字を指定します。同じアカウントの特定のキャラクターによってスクリプトを再接続する必要がある場合に便利です。

## 引数

- `ShardName` — IP やポートではなく、ログイン リストからのサーバーのオプションの表示名。空の値または欠損値は、現在の ShardName によって取得されます。端の周りの空白が削除されます。
- `CharName` - 既存のアカウントキャラクターのオプションの名前。空の値または欠損値は、既知の場合は self という名前になります。これは名前であり、スロット番号や serial ではありません。空でない名前はプロファイル スロットより優先されます。
- `UseAtEveryConnect` - オプションのフラグ: デフォルトでは false/0 - 1 回限りの選択。 true/1 またはその他のゼロ以外の整数 - このセッションでの将来のログインのために選択内容を保存します。

## 戻り値

void - 値がありません。これは次の入力を設定するものであり、キャラクターの接続や存在を確認するものではありません。

## 動作

- マネージャーでは、失敗したネットワーク試行全体で nonce が保存され、ワー​​ルドに入った後にのみ消費されます。次回の接続ではプロファイル設定に戻ります。永続的な選択は、新しい設定またはセッション所有者が終了するまで持続します。マネージャープロファイルファイルは上書きされません。ログイン中の新しい設定は次回のログインに適用され、現在の設定が完了しても失われません。
- 別のグラフィカル クライアントでは、サーバーは LastServerName として保存され、キャラクターは LastCharacterManager として保存されます。ログインに成功すると、そのキャラクターは最後に使用されたキャラクターにもなります。使い捨てとは、自動的に前のキャラクターに戻ることを意味するものではありません。永続的なオーバーライドは現在のプロセス内に存在します。
- コマンド自体は自動再接続を有効にせず、接続を切断しません。これを行うには、SetARStatus、Connect、Disconnect を個別に使用します。名前はサーバーリストに存在する必要があります。比較では大文字と小文字は区別されません。マネージャーで自動文字入力が無効になっている場合は、手動選択が残ります。 self という名前はオフラインでは認識されない可能性があります。名前を明示的に指定してください。このコマンドは、アカウント、パスワード、IP、ポート、および暗号化を変更しません。現在の名前が使用できない空の値は、以前に設定された選択をクリアしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 SetARExtParams - 1 - 直接スクリプト

**引数と実行の流れ：**

- 最初の例はオンラインでのみ機能します。 2 つの空の行には現在の名前が入ります。 true は繰り返しログインできるように保存し、SetARStatus(true) は自動再接続ポリシーを有効にします。すぐに再接続されることはありません。

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 SetARExtParams — 2 — スクリプト関数

**引数と実行の流れ：**

- 2 番目の例では、この名前が実際の GetCharsListForShard にある場合にのみサンプル文字を選択します。配列には 0 というインデックスが付けられます。 ToLowerInvariant は、大文字と小文字を区別しない方法で名前を比較します。 false は入力が 1 回成功したことを意味し、設定後、自動再接続が有効になり、Disconnect が呼び出されます。名前をあなたの名前に置き換えます。名前がない場合、接続は維持されます。自動一時停止により、接続が復元されるまで復帰が遅れる場合があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 SetARExtParams - 3 - シナリオクラス

**引数と実行の流れ：**

- 3 番目の例は、実行中のオフライン スクリプトから起動されます。サンプル シャードとサンプル キャラクターは明示的に指定されています。それらを実際の名前に置き換えます。 SetARStatus の true は選択を保持し、false は自動再試行を無効にし、Connect は 1 つの入力を要求します。保存されたアカウントの詳細が必要です。 Connect は世界の準備が整うのを待ちません。自動的に一時停止されたスクリプトは、再開しないとこれらの行に到達しません。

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
