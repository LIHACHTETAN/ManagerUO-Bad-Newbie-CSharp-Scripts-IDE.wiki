[Українська](API-UO-IsActiveSpellAbility) · [Русский](RU-API-UO-IsActiveSpellAbility) · [English](EN-API-UO-IsActiveSpellAbility) · [Deutsch](DE-API-UO-IsActiveSpellAbility) · [Français](FR-API-UO-IsActiveSpellAbility) · [Italiano](IT-API-UO-IsActiveSpellAbility) · [Español](ES-API-UO-IsActiveSpellAbility) · [繁體中文](ZH-TW-API-UO-IsActiveSpellAbility) · [日本語](JA-API-UO-IsActiveSpellAbility) · [한국어](KO-API-UO-IsActiveSpellAbility)

# UO.IsActiveSpellAbility

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

サーバーが選択した能力/呪文のアクティブ状態を報告したかどうかを確認します。チャネリングされたアビリティを再アクティブ化する前に役立ちます。何もオンにせず、ターゲットをキャストしたり選択したりしません。

## 引数

- `SpellName` - 唯一の必須パラメータ: スペルカタログの英語名、または ID 全体。たとえば、「Confidence」と 402 は同じ武士道の呪文を表します。大文字と小文字は重要ではありません。名前内のアンダースコアはスペースに置き換えられます。数直線も認識されます。 ID キャラクター、type アイテム、またはスキル番号を渡さないでください。

## 戻り値

int: 1 - サーバーはこの ID のアクティブ状態を報告しました。 0 - 現在、そのようなアクティブな状態はありません。 C# で数値結果を確認します: if (UO.IsActiveSpellAbility(402) != 0) { ... }。これは論理的な符号であり、最後のキャストの数、時間、結果ではありません。不明な名前、ID が 1…65535 の外側にあり、結果の状態が 0 を与えることもありません。

## 動作

- リストはサーバー パッケージ 0xBF/0x25 を更新します。有効にすると ID が追加され、無効にすると削除されます。グラフィックス ウィンドウや画面上のスペル ボタンがなくても動作します。ウィンドウを閉じると状態が保存されます。接続を切断すると接続がクリアされます。 0 と答えることは、キャラクターが呪文を唱えることができないことを証明するものではありません。サーバーはこのステータスを送信する必要があります。これはすべてのバフに共通のチェックではありません。インスタント ヒール/リコールの場合、このような例ではキャストの成功が確認されません。呪文の持続時間、残りのマナ、利用可能性、および成功は、このコマンドによって決まりません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 ID - ダイレクトスクリプトを使用してステータスを確認する

**引数と実行の流れ：**

- 402 - ID 自信。アクティブな変数には、1 または 0 のいずれかが含まれます。ここでの true は 1 と同等です。メッセージは、キャスト試行の結果ではなく、受信ステータスを説明します。

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。アクティブアビリティを繰り返さない - スクリプト機能

**引数と実行の流れ：**

- 「自信」 - 同じID 402。 Cast は名前のみを受け入れます。アクティブなステータスがない場合、リクエストは 1 回送信されます。サーバー上での成功は保証されません。このスニペットを高速ループで実行しないでください。サーバーの応答が遅れる可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。制限付きの承認待ち - スクリプト クラス

**引数と実行の流れ：**

- スペル - 名前または ID; Expected - 有効にする場合は true、無効にする場合は false。 timeoutMs — ミリ秒単位の待機制限。 Main は 500 ミリ秒まで待機し、25 ミリ秒ごとにチェックし、何もキャストしません。この関数は、一致する場合は true を返し、一致しない場合は false を返します。これは地方国家に対する限定的な期待であり、その変化の理由を証明するものではありません。スクリプトが一時停止しているか負荷がかかっている場合、実際の時間は長くなる可能性があります。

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
