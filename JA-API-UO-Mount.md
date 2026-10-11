[Українська](API-UO-Mount) · [Русский](RU-API-UO-Mount) · [English](EN-API-UO-Mount) · [Deutsch](DE-API-UO-Mount) · [Français](FR-API-UO-Mount) · [Italiano](IT-API-UO-Mount) · [Español](ES-API-UO-Mount) · [繁體中文](ZH-TW-API-UO-Mount) · [日本語](JA-API-UO-Mount) · [한국어](KO-API-UO-Mount)

# UO.Mount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

選択したマウント/アイテムのマウントを要求します。

## 引数

- `mount` - オプションのserial ターゲット。引数がなければ、LastTarget が採用されます。これはgraphic/typeではなく、IDです。生きている mobile をロードし、1 セル以上離れてはいけません。アイテムはキャラクターのインベントリ内にある必要があります (例: エーテルマウント)。インベントリ内の任意のアイテムがマウント可能になることはありません。サーバーが決定します。

## 戻り値

void - 戻り値はありません。別の回線として呼び出し、結果を 1/true と比較しないでください。サーバーが応答したら、25 レイヤーを確認します。

## 動作

- このコマンドは、マウス エミュレーションを行わずに、プロトコル オブジェクト UO (0x06) を使用するリクエストを送信します。これは、インターフェイスの一般的な double クリック ハンドラーをバイパスします。戦争モードでは、リクエストは攻撃に置き換えられません。
- マウントの状態はレイヤー25から読み取られます。これはサーバーデータの後に変更されます。コマンドから戻っても、着陸/降車の完了は確認されません。
- 繰り返されるマウント/マウント解除リクエストは一時的にマージされます。レイヤー変更、キャラクター変更、または 5 秒が経過するまで、新しいリクエストは送信されません。これにより、スクリプト間の重複が防止されます。
- キャラクターが不在、ゲーム外、または死亡したキャラクターの場合、リクエストは送信されません。所有権、空き状況、座席に関する最終ルールはサーバーによって決定されます。
- キャラクターがすでにマウントされている場合、ターゲットが 0/self である場合、破壊されている場合、死亡している場合、または指定された条件下で利用できない場合、リクエストは送信されません。地面にあるオブジェクトは拒否されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。パラメータなしで lasttarget に到達 - 直接スクリプト

**引数と実行の流れ：**

- 引数なし: LastTarget が使用されます。 Print はサーバーの同意を確認しません。

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。明示的な ID を渡してレイヤーをチェックする - スクリプト関数

**引数と実行の流れ：**

- mount=target, 番号 25 はカスタム キャラクター レイヤーを指します。すでにご乗車されている場合は、新たなお申込みは不要です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。制限付き待機を伴う完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- ターゲット — ID ターゲット。 1 つのリクエストで、20 までは 50 ミリ秒待機します。 true/false はヘルパーを返し、UO.Mount 自体は Unit を返します。
- false は、レイヤーがこの期間内に表示されなかったことを意味します。サーバーの応答が遅れる可能性は依然としてあります。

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
