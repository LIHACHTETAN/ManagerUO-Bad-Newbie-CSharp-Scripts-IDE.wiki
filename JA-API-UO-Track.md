[Українська](API-UO-Track) · [Русский](RU-API-UO-Track) · [English](EN-API-UO-Track) · [Deutsch](DE-API-UO-Track) · [Français](FR-API-UO-Track) · [Italiano](IT-API-UO-Track) · [Español](ES-API-UO-Track) · [繁體中文](ZH-TW-API-UO-Track) · [日本語](JA-API-UO-Track) · [한국어](KO-API-UO-Track)

# UO.Track

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

座標へのローカル矢印を作成または削除します。返却場所を示すのに役立ちます。追跡スキルをトリガーせず、クリーチャーを検索せず、キャラクターを動かしません。

## 引数

- `flag` — 0 — ローカル矢印を削除します。他の全体 - ショー。 UO.Track() と UO.Track(1) は、キャラクターの現在の X/Y に配置します。 UO.Track(1, x, y) は、指定されたポイントにそれを配置します。 UO.Track(0, x, y) は座標を無視します。登録されているAPIには2パラメータフォームは含まれていません。
- `flagRaw` — 0 — ローカル矢印を削除します。他の全体 - ショー。 UO.Track() と UO.Track(1) は、キャラクターの現在の X/Y に配置します。 UO.Track(1, x, y) は、指定されたポイントにそれを配置します。 UO.Track(0, x, y) は座標を無視します。登録されているAPIには2パラメータフォームは含まれていません。
- `x` — ウィンドウのピクセルではなく、現在のマップ上のセル座標。 Z とカード番号は使用できません。マップ上の既存のポイントを選択します。チームは地形を確認したり、ルートを計画したり、移動する目標を追跡したりしません。
- `y` — ウィンドウのピクセルではなく、現在のマップ上のセル座標。 Z とカード番号は使用できません。マップ上の既存のポイントを選択します。チームは地形を確認したり、ルートを計画したり、移動する目標を追跡したりしません。

## 戻り値

void - 値なし。コマンドは移動成功または bool を返しません。ローカルトークンのみが変更されます。

## 動作

- サーバーとローカルの矢印は別々に保存されます。 Track(0) はサーバーの矢印を削除しません。グラフィックスがない場合、マーカーは保存され、ウィンドウを開いたときに表示されます。ゲーム ウィンドウを閉じてもマーカーは削除されません。接続を切断するとそれらはクリアされます。サーバーは矢印を移動または削除できます。座標は、目標が達成可能であることを証明するものではありません。
- ウィンドウのピクセルではなく、現在のマップ上のセル座標。 Z およびカード番号は使用できません。マップ上の既存のポイントを選択します。チームは地形を確認したり、ルートを計画したり、移動する目標を追跡したりしません。
- 0 — ローカル矢印を削除します。他の全体 - ショー。 UO.Track() と UO.Track(1) は、キャラクターの現在の X/Y に配置します。 UO.Track(1, x, y) はそれを指定された点に配置します。 UO.Track(0, x, y) は座標を無視します。登録されているAPIには2パラメータフォームは含まれていません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接適用 - 直接スクリプト

**引数と実行の流れ：**

- UO.Track() は現在のポイントを記憶します。出発すると、矢印は戻ります。ポイントは文字に追従して自動的に更新されません。

```csharp
UO.Track();
```

### 2。ゲームコンディション - シナリオ機能

**引数と実行の流れ：**

- 現在の地図上の1450,1690へのローカル矢印を表示します。すでに 1 マス以内にいる場合は、Track(0) でそれを除去します。座標を置き換えてください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- MarkIfDistant 関数は同じ X/Y と距離を使用します。ターゲットが 2 セルより遠い場合は矢印を置き、そうでない場合は矢印を削除します。関数全体を以下に示します。ここには何の動きも達成への期待もありません。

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
