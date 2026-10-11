[Українська](API-UO-EmoteAction) · [Русский](RU-API-UO-EmoteAction) · [English](EN-API-UO-EmoteAction) · [Deutsch](DE-API-UO-EmoteAction) · [Français](FR-API-UO-EmoteAction) · [Italiano](IT-API-UO-EmoteAction) · [Español](ES-API-UO-EmoteAction) · [繁體中文](ZH-TW-API-UO-EmoteAction) · [日本語](JA-API-UO-EmoteAction) · [한국어](KO-API-UO-EmoteAction)

# UO.EmoteAction

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.EmoteAction(object? arg0);
```

キャラクターアクション/アニメーション文字列名をGameActions.EmoteActionに送信します。

## 引数

- `action` — お辞儀や敬礼などのアクション名。 stringに変換されました。行動認識はGameActionsによって行われます。

## 戻り値

void - 戻り値はありません。

## 動作

- これはキャラクターのアクションであり、雑誌にフレーズを掲載するものではありません。このコマンドはサーバー確認を返さず、アニメーションを待機しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 Bow - 直接スクリプト

**引数と実行の流れ：**

- アクション名は「弓」です。

```csharp
UO.EmoteAction("bow");
```

### 2。ようこそ — スクリプト関数

**引数と実行の流れ：**

- アクション名敬礼が渡されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EmoteAction("salute");
    return null;
}
```

### 3。変数からの名前 - スクリプトクラス

**引数と実行の流れ：**

- アクション文字列は、オブジェクト ターゲットを割り当てずに渡されます。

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```
