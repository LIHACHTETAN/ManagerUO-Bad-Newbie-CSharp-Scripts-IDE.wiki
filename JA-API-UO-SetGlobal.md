[Українська](API-UO-SetGlobal) · [Русский](RU-API-UO-SetGlobal) · [English](EN-API-UO-SetGlobal) · [Deutsch](DE-API-UO-SetGlobal) · [Français](FR-API-UO-SetGlobal) · [Italiano](IT-API-UO-SetGlobal) · [Español](ES-API-UO-SetGlobal) · [繁體中文](ZH-TW-API-UO-SetGlobal) · [日本語](JA-API-UO-SetGlobal) · [한국어](KO-API-UO-SetGlobal)

# UO.SetGlobal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetGlobal(object? arg0, object? arg1);
void UO.SetGlobal(object? arg0, object? arg1, object? arg2);
```

後で UO.GetGlobal 経由で読み取れるように、名前付きスクリプト設定を書き込みます。エントリを繰り返すと、同じキーの値が置き換えられます。

## 引数

- `name` — 短い形式の名前。大文字と小文字は重要です。「Loot」と「loot」は異なるキーです。これはファイルパスではありません。
- `GlobalRegion` - GlobalRegion - カスタム領域ラベル、VarName - その中の名前。どちらも文字列に変換されます。この形式では、両方の部分の大文字と小文字は重要ではありません。ラベル 0 および 1 は有効ですが、クロスプロファイル共有は有効にならず、サーバー ストレージも選択されません。これらの名前には U+001F 制御区切り文字を使用しないでください。
- `VarName` - GlobalRegion - カスタム領域ラベル、VarName - その中の名前。どちらも文字列に変換されます。この形式では、両方の部分の大文字と小文字は重要ではありません。ラベル 0 および 1 は有効ですが、クロスプロファイル共有は有効にならず、サーバー ストレージも選択されません。これらの名前には U+001F 制御区切り文字を使用しないでください。

## 戻り値

void - 戻り値はありません。結果を代入してtrueと比較することなく、別の行として呼び出します。

## 動作

- ショートフォームとリージョンフォームは、現在の実行時状態では 2 つの独立したストアです。 SetGlobal("x", value) は、GetGlobal(0, "x") に書き込みません。スナップショットには両方のストアが含まれていますが、呼び出し自体はファイルを保存しません。ディスクへの書き込みはプロファイル保存メカニズムによって行われます。他のプロファイルはこれらの値を自動的に受け取りません。グローバル var/変数宣言と GList は別のメカニズムです。
- 保持されている「N/A」（短縮形）と「」（地域別形式）は、GetGlobal が 1 つ存在しないことと区別できません。設定については、不在マーカー以外の有効な値を選択するか、別の不在キーを作成します。まず文字列を確認してから、数値を変換します。
- [UO.GetGlobal](JA-API-UO-GetGlobal) · [UO.SetGlobal](JA-API-UO-SetGlobal) · [UO.GListGet](JA-API-UO-GListGet)
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 SetGlobal - 1 - 直接スクリプト

**引数と実行の流れ：**

- 遅延:マニュアル.遅延 - 名前; 350/600 - ミリ秒。 GetGlobal は行を読み取り、IsNumeric は Val の前にそれをチェックします。 UO.Wait はこのスクリプトのみを一時停止します。この例では、ネットワーク速度は変更されません。

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2。 SetGlobal — 2 — スクリプト関数

**引数と実行の流れ：**

- モード: 手動および収集 - 異なるエリアラベル。モード - キー。 MANUAL/MODE を読み取ると、マニュアル/モードが見つかります。非表示モードのみが非表示スキルをトリガーします。 SetGlobal自体はゲーム内で何も行いません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 SetGlobal - 3 - シナリオクラス

**引数と実行の流れ：**

- ReadDelay(名前、フォールバック) は完全に表示されます: 欠落、数値以外、または範囲 50–5000 設定外の場合は、予備の 350 ミリ秒を返します。このサイクルは、無限ではなく、3 回の待機試行に制限されています。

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
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
