[Українська](API-UO-Connect) · [Русский](RU-API-UO-Connect) · [English](EN-API-UO-Connect) · [Deutsch](DE-API-UO-Connect) · [Français](FR-API-UO-Connect) · [Italiano](IT-API-UO-Connect) · [Español](ES-API-UO-Connect) · [繁體中文](ZH-TW-API-UO-Connect) · [日本語](JA-API-UO-Connect) · [한국어](KO-API-UO-Connect)

# UO.Connect

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Connect();
```

現在のクライアント セッションの接続または再接続を要求します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- マネージャーセッションで、SessionControl.RequestConnect を呼び出します。スタンドアロン クライアントでは、アクティブ/準備済みの接続は変更されません。
- GameScene の場合、更新中にシーンが変更されないように、保存された再接続を計画します。 LoginScene では、自動再接続がオフになっている場合でも、現在のアカウントと保存されたパスワードを使用し、再接続をオンにして、記憶されているシャード/キャラクターで Connect を呼び出します。
- チームは世界への参入を待っていません。さらなるアクションで接続が必要な場合は、別の待機後に UO.Connected を確認してください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Connect");
UO.Connect();
```

### 1。接続 - 直接スクリプト

**引数と実行の流れ：**

- この呼び出しは接続を開始するだけです。

```csharp
UO.Connect();
```

### 2。接続がない場合に接続する - スクリプト関数

**引数と実行の流れ：**

- 検証により再リクエストを回避できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。後でステータスを確認する - スクリプト クラス

**引数と実行の流れ：**

- 1000 ミリ秒待ってもエントリーは保証されません。出力には実際の現在のフラグが表示されます。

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

### `UO.Connect()` — `UO.Connect()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-683a7c75997f0e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](JA-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
