[Українська](API-UO-UseSkill) · [Русский](RU-API-UO-UseSkill) · [English](EN-API-UO-UseSkill) · [Deutsch](DE-API-UO-UseSkill) · [Français](FR-API-UO-UseSkill) · [Italiano](IT-API-UO-UseSkill) · [Español](ES-API-UO-UseSkill) · [繁體中文](ZH-TW-API-UO-UseSkill) · [日本語](JA-API-UO-UseSkill) · [한국어](KO-API-UO-UseSkill)

# UO.UseSkill

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.UseSkill(object? arg0);
```

サーバーにスキルを名前で使用するように要求します。パラメーターは 1 つだけです: skillName。 UO.UseSkill("Hiding") は自分の性格を隠そうとします。スキルにターゲットが必要な場合は、ゲームの照準器でターゲットを選択するか、別のコマンド WaitTargetObject で事前に選択します。

## 引数

- `skillName` - 必須行 - スキルの正確な英語名 (「隠れる」、「解剖学」、「瞑想」など)。大文字と小文字は重要ではありません。スペースとアンダースコアは自動的に修正されません。スキル番号、 serial, self、距離、知名度、 maxZ ここでは期待は伝わりません。 [全員の名前](JA-Skill-Catalog).

## 戻り値

int: 1/true - クライアントはリクエストを受け入れました。 0/false - 不明な名前またはローカル障害。これはスキルの成功、スキルの成長、またはステルスの兆候ではありません。ステルスについては、Hidden() をお読みください。 if UO.UseSkill("Hiding") { ... } と書くか、1/true と比較することができます。引数が欠落しているか、余分な引数があると呼び出しエラーになります。

## 動作

- 単一形式: UO.UseSkill(skillName)。 2 番目以降のパラメータはありません。検索、ターゲット、待機は他のコマンドによって実行されます。
- 非表示と瞑想では、別のオブジェクトを選択する必要はありません。彼らのためにWaitTargetObjectを準備しないでください。残りのバーストが次の部外者の視界に反応する可能性があります。
- 解剖学ではスコープを使用します。 UseSkill(「Anatomy」) を呼び出し、マウスでキャラクターを選択します。自動的に応答するには、まず WaitTargetObject を実行し、次に UseSkill を実行します。これにより、サーバーの迅速な応答を見逃すことがなくなります。
- UseSkill は、ターゲット キューを作成またはクリアしません。応答を準備している場合は、失敗/タイムアウト時に応答をクリアします CancelWaitTarget。他の目撃シナリオを同時に実行しないでください。
- ポイズニング、挑発、その他の複数ステップのスキルには、追加のターゲット/ツールを個別に処理する必要があります。事前に選択された 1 つのオブジェクトでは、スキルは完了しません。
- 辞書に載っている名前は、ツールなしでの使用を保証するものではありません。マイニングにはツールが必要です。呪文は Cast によって唱えられます。ルールと成功はサーバーによって決定されます。
- 受け入れられたリクエストは TicksSkill を更新します。チームはステルス、効果、スキルの増加、キューの消費などを期待していません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。非表示による非表示 - 直接スクリプト

**引数と実行の流れ：**

- 非表示にすることが唯一の議論です。 UO.Wait(1000) は応答する時間を与えます。 Hiddenは受信したフラグを読み取ります。 UseSkill から 1 に戻っても、脱出したことにはなりません。

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。別途用意したターゲットによる解剖 - スクリプト機能

**引数と実行の流れ：**

- 解剖学は唯一のパラメーター UseSkill; mobile は WaitTargetObject を指します。 ASC は、範囲チェックのために 16 進文字列 GetSerial を数値に変換します。 1500 — この例では待機するミリ秒。最後に残りのキューをクリアします。ゲーム内の解剖学の結果を参照してください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。瞑想と魔力の観察 - スクリプトクラス

**引数と実行の流れ：**

- 瞑想は目的もなく呼び出されます。 before は前のマナを保存します。2000 は観察期間です。マナの成長には他の理由があるかもしれません。これは瞑想の証拠でも、一定の回復率を約束するものでもありません。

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
