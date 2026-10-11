[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

スキルまたはそのモード/成長のレガシー値を読み取ります。

## 引数

- `variant` - オプションの int: 0 - 有効値 (デフォルト)、1 - 基本値、2 - 実行時のこのスキルの最初の読み取りからの基本値の増加、3 - ブロッキング モード。
- `skillName` — ランタイム辞書 skillNameToSkillId からの名前 (例: 「Mining」)。大文字と小文字は重要ではありませんが、スペースは削除されず、_ は置換されません。この従来の関数の数値テキストはインデックスではありません。不明な名前はメッセージを表示し、0 を与えます。
- `skill` — ランタイム辞書 skillNameToSkillId からの名前 (例: 「Mining」)。大文字と小文字は重要ではありませんが、スペースは削除されず、_ は置換されません。この従来の関数の数値テキストはインデックスではありません。不明な名前はメッセージを表示し、0 を与えます。

## 戻り値

int: オプション 0/1/2 - スキルポイントの 10 分の 1 (951 = 95.1);オプション 3 - モード 0/1/2 またはプレーヤー/スキルがない場合は -1。不明な名前/変種は 0 を与えます。プレーヤーが存在せず、base=0 が存在しない場合を含め、base が保存されたベースライン ランタイムよりも低い場合、オプション 2 は負の値になる可能性があります。ここはboolではありません。

## 動作

- バリアントを選択する前に SkillBaseVal が取得され、スキルが初めて読み取られる場合はベースラインが保存されます。したがって、variant=0/1/3 を読み取っても、将来の成長のバリアント =2 の開始点が設定されます。
- 間違ったバリアントではメッセージが表示され、0 が表示されますが、ベースラインはすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValue の値はdouble メガネで測定され、スケールが異なります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- スキルまたはそのモード/成長のレガシー値を読み取ります。

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- バリアントを選択する前に SkillBaseVal が取得され、スキルが初めて読み取られる場合はベースラインが保存されます。したがって、variant=0/1/3 を読み取っても、将来の成長のバリアント =2 の開始点が設定されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 間違ったバリアントではメッセージが表示され、0 が表示されますが、ベースラインはすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValue の値はdouble メガネで測定され、スケールが異なります。

## スキル

[スキル](JA-Skill-Catalog)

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
