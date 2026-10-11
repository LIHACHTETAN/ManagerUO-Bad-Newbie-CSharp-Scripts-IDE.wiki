[Українська](API-UO-Cast) · [Русский](RU-API-UO-Cast) · [English](EN-API-UO-Cast) · [Deutsch](DE-API-UO-Cast) · [Français](FR-API-UO-Cast) · [Italiano](IT-API-UO-Cast) · [Español](ES-API-UO-Cast) · [繁體中文](ZH-TW-API-UO-Cast) · [日本語](JA-API-UO-Cast) · [한국어](KO-API-UO-Cast)

# UO.Cast

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Cast(object? arg0);
```

名前で呪文の使用を要求します。パラメーターは 1 つだけです: spellName (例: UO.Cast("Heal"))。ターゲットは個別に選択されます。マウスで表示された十字線を使用するか、Cast の前に WaitTargetObject を使用します。リクエストを受け入れても、効果が成功したことは確認されません。

## 引数

- `spellName` - 必須行 - 引用符で囲んだ呪文の英語名：「Heal」、「Cure」、「Greater Heal」。名前はインターフェイスとともに翻訳されません。この辞書は、組み込みのエイリアスや綴りの単語も認識します。数値 IDという行を含む29「ターゲット、距離、知名度、 maxZ と wait はパラメータではありません Cast. [全員の名前と学校](JA-Spell-Catalog).

## 戻り値

int: 1/true - クライアントはリクエストを受け入れました。 0/false - 名前が認識されないか、リクエストがローカルで拒否されました。 if UO.Cast("Heal") { ... } と書くか、1/true と比較することができます。これらはID の呪文や治癒/ダメージの証拠ではありません。引数が欠落しているか、余分な引数があるとエラーが発生します。このコマンドは、呪文を狙って完了することを期待していません。

## 動作

- 単一形式: UO.Cast(spellName)。 2 番目以降の引数はありません。ターゲットの検索、応答の準備、待機、クリアは別のコマンドで実行されます。
- 手動で選択するには、前のキュー CancelWaitTarget をクリアし、Cast を呼び出して、十字線で目的のオブジェクトをクリックします。 Cast 自体はキューをクリアしません。スクリプトが事前にキューを準備していた可能性があります。
- 自動ターゲットの場合は、最初に WaitTargetObject(serial/alias) を呼び出し、次に Cast(name) を呼び出します。この順序により、サーバーの素早い狙いに対応することができます。範囲のない呪文については、答えを用意しないでください。
- サーバーは、呪文の利用可能性、リソース、有効なターゲット、範囲、効果を決定します。肯定的な結果は、ローカルでのリクエストの受け入れを確認するだけです。
- サーバーに障害が発生した場合、準備されたキューは無人のままになる可能性があります。制限された待機またはローカル障害の後に、CancelWaitTarget を削除します。他のスクリプトをターゲットと並行して実行しないでください。
- 受け入れられたリクエストは TicksSpell を更新します。 Cast は、HP がアニメーション化、回復、または変更されるのを待ちません。カタログ ID では内部プロトコルについて説明していますが、引数内の名前は置き換えられません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。治療法: マウスでターゲットを選択 - 直接スクリプト

**引数と実行の流れ：**

- Cast に対する唯一の議論は Cure です。起動後、ゲームサイトを使用してキャラクターを選択します。サーバー障害とゲーム内の結果を確認してください。

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。ヒール: 自分用の個別のターゲット - スクリプト機能

**引数と実行の流れ：**

- self — 引数 WaitTargetObject; Cast に対する唯一の引数は Heal です。 3000 - この例では目標時間は 3 秒ですが、治癒の完了を保証するものではありません。最後に、失敗した場合は残りの応答を削除します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選択した味方のフル機能 - シナリオクラス

**引数と実行の流れ：**

- spellName、ターゲット、cleanupDelayMs - 関数 CastAtObject のパラメータ、オーバーロード UO.Cast ではありません。内部的には、Cast は spellName のみを受け入れます。 ASC は文字列 ID を数値に変換します。 4000 — キュークリアの遅延。 true は、処理の成功ではなく、リクエストの受け入れを意味します。

## 呪文 / 呪文

[呪文/呪文](JA-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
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
}
```
