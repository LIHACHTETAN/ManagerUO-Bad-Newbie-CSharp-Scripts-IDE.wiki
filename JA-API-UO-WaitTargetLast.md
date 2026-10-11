[Українська](API-UO-WaitTargetLast) · [Русский](RU-API-UO-WaitTargetLast) · [English](EN-API-UO-WaitTargetLast) · [Deutsch](DE-API-UO-WaitTargetLast) · [Français](FR-API-UO-WaitTargetLast) · [Italiano](IT-API-UO-WaitTargetLast) · [Español](ES-API-UO-WaitTargetLast) · [繁體中文](ZH-TW-API-UO-WaitTargetLast) · [日本語](JA-API-UO-WaitTargetLast) · [한국어](KO-API-UO-WaitTargetLast)

# UO.WaitTargetLast

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitTargetLast();
```

エイリアス lasttarget を介して次のサーバー ターゲットへの応答を準備します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false、serial、またはtypeとしては使用しないでください。メタデータ object?互換性のあるフォームの場合、実際の結果 void は変わりません。

## 動作

- チームは応答を準備するだけであり、アイテム、スキル、呪文自体は使用しません。次のサーバー ターゲットは、クライアント フレームの処理時に準備されたターゲットを受け取ります。
- 連続した呼び出しにより、共通のクライアント キューが形成されます。オブジェクトと座標ターゲットは一度に 1 つずつ処理されます。ローカル選択ウィンドウ ClientRequest*/Info/container はそれを消費しません。
- CancelWaitTarget はキューをクリアします。 TerminateAll は完全にクリーニングします。まだ実行中のプロシージャを停止すると、そのプロシージャ自体の保留中の応答も無効になります。通常、短い手順を完了しても、準備されたターゲットはキャンセルされません。
- 応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ターゲットの準備 - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。 lasttarget が使用されます。
- このコマンドはサイトを開いてアクション自体を実行するわけではありません。

```csharp
UO.WaitTargetLast();
```

### 2。選択したオブジェクトの存在を確認する - スクリプト関数

**引数と実行の流れ：**

- lasttarget は、このスキルのロードされたキャラクターに解決される必要があります。
- Exists チェックは、不明なオブジェクトを除外します。オブジェクト タイプの選択とスキルの有効性はスクリプト条件のままです。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。準備されたターゲットのキャンセル - スクリプト クラス

**引数と実行の流れ：**

- IsWaitTargetActive は応答キューをチェックします。
- CancelWaitTarget は、すでに開いているカスタム十字線を閉じずに準備を解除します。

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
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
