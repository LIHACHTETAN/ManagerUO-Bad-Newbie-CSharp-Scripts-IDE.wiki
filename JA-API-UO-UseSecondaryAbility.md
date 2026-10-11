[Українська](API-UO-UseSecondaryAbility) · [Русский](RU-API-UO-UseSecondaryAbility) · [English](EN-API-UO-UseSecondaryAbility) · [Deutsch](DE-API-UO-UseSecondaryAbility) · [Français](FR-API-UO-UseSecondaryAbility) · [Italiano](IT-API-UO-UseSecondaryAbility) · [Español](ES-API-UO-UseSecondaryAbility) · [繁體中文](ZH-TW-API-UO-UseSecondaryAbility) · [日本語](JA-API-UO-UseSecondaryAbility) · [한국어](KO-API-UO-UseSecondaryAbility)

# UO.UseSecondaryAbility

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.UseSecondaryAbility();
```

追加の武器能力を召喚します。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- UseSecondaryAbility は Invoke 経由で GameActions.UseSecondaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
- GameActions は、能力選択ビット 0x80 を切り替えます。すでに選択されている能力は ID 0 を送信し、選択を解除します。それ以外の場合、両方の選択ビットがクリアされ、選択された ID が送信され、そのビットがローカルに設定されます。したがって、再度呼び出すと機能がオフになる可能性があります。ローカルの変更は、成功したヒットやサーバーの確認を意味するものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 追加の武器能力を召喚します。

```csharp
UO.UseSecondaryAbility();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- UseSecondaryAbility は Invoke 経由で GameActions.UseSecondaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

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
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```
