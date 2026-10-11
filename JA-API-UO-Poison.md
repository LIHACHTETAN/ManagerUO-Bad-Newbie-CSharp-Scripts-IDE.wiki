[Українська](API-UO-Poison) · [Русский](RU-API-UO-Poison) · [English](EN-API-UO-Poison) · [Deutsch](DE-API-UO-Poison) · [Français](FR-API-UO-Poison) · [Italiano](IT-API-UO-Poison) · [Español](ES-API-UO-Poison) · [繁體中文](ZH-TW-API-UO-Poison) · [日本語](JA-API-UO-Poison) · [한국어](KO-API-UO-Poison)

# UO.Poison

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

必要に応じて、特定のターゲットに毒スキルを使用します。

## 引数

- `target` - オプションの serial/ターゲットエイリアス。引数はありません - UseSkill(「中毒」) のみ。引数付き - UseSkillAtTarget(「中毒」、ターゲット)。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 登録されているレガシーコマンドは、毒耐性や毒ステータスのゲッターではありません。ブランチはスキルを召喚し、1/0を破棄します。
- ターゲットのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルを要求する前にターゲットを準備します。スキルが受け入れられなかった場合、ターゲットはキャンセルされます。サーバーによるターゲットの汚染は保証されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 必要に応じて、特定のターゲットに毒スキルを使用します。

```csharp
UO.Poison();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 登録されているレガシーコマンドは、毒耐性や毒ステータスのゲッターではありません。ブランチはスキルを召喚し、1/0を破棄します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- ターゲットのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルを要求する前にターゲットを準備します。スキルが受け入れられなかった場合、ターゲットはキャンセルされます。サーバーによるターゲットの汚染は保証されません。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
