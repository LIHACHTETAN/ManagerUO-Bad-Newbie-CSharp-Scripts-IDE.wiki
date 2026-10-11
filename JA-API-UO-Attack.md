[Українська](API-UO-Attack) · [Русский](RU-API-UO-Attack) · [English](EN-API-UO-Attack) · [Deutsch](DE-API-UO-Attack) · [Français](FR-API-UO-Attack) · [Italiano](IT-API-UO-Attack) · [Español](ES-API-UO-Attack) · [繁體中文](ZH-TW-API-UO-Attack) · [日本語](JA-API-UO-Attack) · [한국어](KO-API-UO-Attack)

# UO.Attack

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Attack(object? arg0);
```

攻撃リクエストを特定の serial に送信します。ターゲットがユーザーによってすでに選択されているか、別のチームによって見つかっている場合に適しています。ここでは、服装/距離による独立した検索はありません。

## 引数

- `id` — シリアル mobile: int、10 進数/16 進数の文字列、または解決可能なオブジェクト名 (たとえば、lasttarget または名前 AddObject)。 graphic/type やクラス名ではありません。必須の引数。 0 は戦いを止める命令ではありません。 ID を持たないターゲットを選択するには、検索またはゲーム ターゲットを使用します。
- `ObjID` — シリアル mobile: int、10 進数/16 進数の文字列、または解決可能なオブジェクト名 (たとえば、lasttarget または名前 AddObject)。 graphic/type やクラス名ではありません。必須の引数。 0 は戦いを止める命令ではありません。 ID を持たないターゲットを選択するには、検索またはゲーム ターゲットを使用します。

## 戻り値

void - 値がありません。 var result=UO.Attack(...) ではなく、UO.Attack(enemy) を別の行に記述します。通話を終了しても、ヒット、損傷、サーバーの受け入れは確認されません。

## 動作

- チャレンジ自体は、死亡、遠隔、self、味方、空のserial、またはアイテムをノックバックしません。選択したターゲットを確認します。できればGetMobiles/FindManからmobileを濾過​​します。
- 標準 GameActions.Attack が使用されます。EnabledCriminalActionQuery による犯罪攻撃の可能性があります。通常の進行では、LastAttack/NewTargetSystemSerial が更新され、攻撃要求パケットが送信されます。
- このコマンドは WarMode を有効にせず、マウスのダブルクリック、経路の計算、繰り返し攻撃するループの開始も行いません。戦闘モードとその後の戦闘の処理はサーバーに依存します。
- オブジェクト名が不明な文字列の場合、解決エラーが発生する可能性があります。 Exists のテストはオブジェクトの存在を証明しますが、それが mobile であることは証明しません。 GetMobilesは携帯電話から与えられます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。チェック後に最後に選択されたライブターゲットを攻撃します - 直接スクリプト

**引数と実行の流れ：**

- lasttarget はアイテムまたはフレンドリーなキャラクターです。許可リストではこれらのケースは除外されます。 Attack は最大 1 回呼び出されます。

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。まず敵を見つけて、高度が利用可能になったら攻撃 - スクリプト機能

**引数と実行の流れ：**

- FindMan は serial を返し、攻撃しません。 FindMan には aliveOnly がないため、IsDead チェックは別途追加されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。個別のジオメトリ チェックを使用した最も近いターゲット - シナリオ クラス

**引数と実行の流れ：**

- GetMobiles はすでに最も近い = true に順序付けされています。最初のターゲットの前に壁がある場合は、次のターゲットがチェックされます。 visibleOnly の存在自体が CheckLOS に代わるものではありません。サーバーの検証は異なる場合があります。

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
