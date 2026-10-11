[Українська](API-UO-WaitTargetObject) · [Русский](RU-API-UO-WaitTargetObject) · [English](EN-API-UO-WaitTargetObject) · [Deutsch](DE-API-UO-WaitTargetObject) · [Français](FR-API-UO-WaitTargetObject) · [Italiano](IT-API-UO-WaitTargetObject) · [Español](ES-API-UO-WaitTargetObject) · [繁體中文](ZH-TW-API-UO-WaitTargetObject) · [日本語](JA-API-UO-WaitTargetObject) · [한국어](KO-API-UO-WaitTargetObject)

# UO.WaitTargetObject

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitTargetObject(object? arg0);
void UO.WaitTargetObject(object? arg0, object? arg1);
```

サーバーサイトに対する 1 つまたは 2 つの連続した serial 応答を準備します。

## 引数

- `id` — 項目または文字のシリアル/ID、数値または 16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。ここはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 を与えます。 1 つの引数で 1 つの目標を指定します。数値形式と文字列形式も同様に TicksTarget を更新します。
- `ObjID` — 項目または文字のシリアル/ID、数値または 16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。ここはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 を与えます。 1 つの引数で 1 つの目標を指定します。数値形式と文字列形式も同様に TicksTarget を更新します。
- `id1` — 項目または文字のシリアル/ID、数値または 16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。これはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 を与えます。フォームの最初の目標は 2 行にすることです。
- `id2` — 項目または文字のシリアル/ID、数値または 16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。これはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 を与えます。フォームの 2 番目の目的は 2 行であることです。次の個々のスコープに適用されます。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false、serial、またはtypeとしては使用しないでください。メタデータ object?互換性のあるフォームの場合、実際の結果 void は変わりません。

## 動作

- チームは応答を準備するだけであり、アイテム、スキル、呪文自体は使用しません。次のサーバー ターゲットは、クライアント フレームの処理時に準備されたターゲットを受け取ります。
- 連続した呼び出しにより、共通のクライアント キューが形成されます。オブジェクトと座標ターゲットは一度に 1 つずつ処理されます。ローカル選択ウィンドウ ClientRequest*/Info/container はそれを消費しません。
- CancelWaitTarget はキューをクリアします。 TerminateAll は完全にクリーニングします。まだ実行中のプロシージャを停止すると、そのプロシージャ自体の保留中の応答も無効になります。通常、短い手順を完了しても、準備されたターゲットはキャンセルされません。
- 応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。スキル用に自分自身を事前に選択 - 直接スクリプト

**引数と実行の流れ：**

- あなたのキャラクターの id="self" - serial。 CancelWaitTarget は、以前に用意された回答を削除します。
- UseSkill はスキルをリクエストします。彼のサーバーサイトは準備されたターゲットを受け取ります。

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### 2。既知のオブジェクトを数値で選択 serial - スクリプト関数

**引数と実行の流れ：**

- objectId - 例 serial: 自分のものに置き換えます。これはgraphic/typeではありません。
- ここでターゲットは準備されたばかりです。スクリプトの次のステップでは、実際にターゲットを期待するアクションを呼び出す必要があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 2 つのサイト: 最初のオブジェクトと 2 番目のオブジェクト - スクリプト クラス

**引数と実行の流れ：**

- ソースと宛先は事前定義された名前 AddObject です。 GetSerial は、形式 id1/id2 に一致する行を返します。
- 最初のサーバーサイトは最初を使用し、2番目は2番目を使用します。 2 つの連続照準器を使用するアクションにのみ適しています。別のアクションを実行する前に、不要な 2 番目のターゲットをクリアしてください。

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
