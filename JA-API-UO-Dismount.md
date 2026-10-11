[Українська](API-UO-Dismount) · [Русский](RU-API-UO-Dismount) · [English](EN-API-UO-Dismount) · [Deutsch](DE-API-UO-Dismount) · [Français](FR-API-UO-Dismount) · [Italiano](IT-API-UO-Dismount) · [Español](ES-API-UO-Dismount) · [繁體中文](ZH-TW-API-UO-Dismount) · [日本語](JA-API-UO-Dismount) · [한국어](KO-API-UO-Dismount)

# UO.Dismount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Dismount();
```

キャラクターが現在マウントされている場合、マウントの解除を要求します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。別の回線として呼び出し、結果を 1/true と比較しないでください。サーバーが応答したら、25 レイヤーを確認します。

## 動作

- このコマンドは、マウス エミュレーションを行わずに、プロトコル オブジェクト UO (0x06) を使用するリクエストを送信します。これは、インターフェイスの一般的な double クリック ハンドラーをバイパスします。戦争モードでは、リクエストは攻撃に置き換えられません。
- マウントの状態はレイヤー25から読み取られます。これはサーバーデータの後に変更されます。コマンドから戻っても、着陸/降車の完了は確認されません。
- 繰り返されるマウント/マウント解除リクエストは一時的にマージされます。レイヤー変更、キャラクター変更、または 5 秒が経過するまで、新しいリクエストは送信されません。これにより、スクリプト間の重複が防止されます。
- キャラクターが不在、ゲーム外、または死亡したキャラクターの場合、リクエストは送信されません。所有権、空き状況、座席に関する最終ルールはサーバーによって決定されます。
- レイヤー 25 が空の場合、プロンプトは表示されず、paperdoll は開きません。 graphic 0x3E96 が付いたサービスボートアイテムは、そのチームの通常の乗馬としてカウントされません。
- UO.Exec("dismount") は同じハンドラーを呼び出し、同じリプレイ保護を使用します。 dismount 行にパラメータを渡すことはできません。追加の引数を指定するとエラーが発生し、リクエストは送信されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。マウント解除の要求 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。戻り値もありません。

```csharp
UO.Dismount();
```

### 2。リクエスト前にマウントされたアイテムの存在を確認する - スクリプト関数

**引数と実行の流れ：**

- Ridden — レイヤー項目の ID であり、Mount を再度呼び出すターゲットではありません。 Dismount は引数を取りません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ridden = UO.ObjAtLayer(25);
    if (Truth(ridden == 0))
    {
        UO.Print("No loaded mount layer");
        return null;
    }

    UO.Print("Mounted item ID: " + Convert.ToString(ridden));
    UO.Dismount();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全な空レイヤー待機関数 - スクリプト クラス

**引数と実行の流れ：**

- レイヤーがすでに空であるか、想定内で空になった場合、ヘルパーは true を返します。送信されるリクエストは 1 つだけです。
- これは、UO.Dismount の戻り値ではなく、サーバー応答後のクライアントの状態のチェックです。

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
        var dismounted = await TryDismount();
        UO.Print("Mount layer empty: " + Convert.ToString(dismounted));
        return null;
    }

    async Task<dynamic> TryDismount()
    {
        if (Truth(UO.ObjAtLayer(25) == 0))
        {
            return true;
        }

        UO.Dismount();
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) == 0))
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
