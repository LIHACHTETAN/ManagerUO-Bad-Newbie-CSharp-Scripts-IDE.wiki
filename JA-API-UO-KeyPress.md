[Українська](API-UO-KeyPress) · [Русский](RU-API-UO-KeyPress) · [English](EN-API-UO-KeyPress) · [Deutsch](DE-API-UO-KeyPress) · [Français](FR-API-UO-KeyPress) · [Italiano](IT-API-UO-KeyPress) · [Español](ES-API-UO-KeyPress) · [繁體中文](ZH-TW-API-UO-KeyPress) · [日本語](JA-API-UO-KeyPress) · [한국어](KO-API-UO-KeyPress)

# UO.KeyPress

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.KeyPress(object? arg0);
void UO.KeyPress(object? arg0, object? arg1);
void UO.KeyPress(object? arg0, object? arg1, object? arg2);
```

1 つ以上の仮想キーの押下を合成します。

## 引数

- `key` - int 仮想キー Windows、byte に縮小されます。これは文字列ではなく、ID ターゲットでもありません。
- `count` — オプションの繰り返し回数、デフォルトは 1。 0/ネガティブ - 押すことも待つこともありません。
- `delay` - 最後のボタンを含め、各ボタンを押すたびにミリ秒単位のオプションの一時停止。デフォルトは 105 です。この機能によるさらなる制限なしに、ブリッジWait によって送信されます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Press はすべてのフォームを KeyPress に転送します。 KeyPress はループ count>0 を実行します: ブリッジ。KeyPress(キー)、ブリッジ。Wait(遅延)、カウント--。ブリッジは user32 keybd_event をダウン/アップに送信します。
- 入力フォーカスを使用して Graphics ClassicUO を開く必要があります。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 1 つ以上の仮想キーの押下を合成します。

```csharp
UO.KeyPress(0x70);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Press はすべてのフォームを KeyPress に転送します。 KeyPress はループ count>0 を実行します: ブリッジ。KeyPress(キー)、ブリッジ。Wait(遅延)、カウント--。ブリッジは user32 keybd_event をダウン/アップに送信します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 入力フォーカスを使用して Graphics ClassicUO を開く必要があります。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```
