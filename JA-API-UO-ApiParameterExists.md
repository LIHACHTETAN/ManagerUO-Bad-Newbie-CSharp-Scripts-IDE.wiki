[Українська](API-UO-ApiParameterExists) · [Русский](RU-API-UO-ApiParameterExists) · [English](EN-API-UO-ApiParameterExists) · [Deutsch](DE-API-UO-ApiParameterExists) · [Français](FR-API-UO-ApiParameterExists) · [Italiano](IT-API-UO-ApiParameterExists) · [Español](ES-API-UO-ApiParameterExists) · [繁體中文](ZH-TW-API-UO-ApiParameterExists) · [日本語](JA-API-UO-ApiParameterExists) · [한국어](KO-API-UO-ApiParameterExists)

# UO.ApiParameterExists

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.ApiParameterExists(object? arg0);
```

ランタイム値または名前付きオブジェクトが登録されているかどうかを確認します。

## 引数

- `name` - 必須 string: 呼び出し表現ではなく、正確な登録名。大文字と小文字のスペースとエッジのスペースは重要ではありません。 UO。は自動的には追加されません。空の名前または不明な名前は 0 になります。ユーザーの手順は考慮されていません。

## 戻り値

登録が存在する場合は int 1、登録が存在しない場合は 0。 true/false または 1/0 との比較は許容されます。結果は、ゲーム オブジェクトの存在、アクションの成功、サーバーの解決を確認するものではありません。

## 動作

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 UO.ApiParameterExists - 1 - 直接スクリプト

**引数と実行の流れ：**

- 最初の例では、明示的な UO を使用してゲーム名をテストします。そして 1 を返します。テストされる正確な名前と、それが必要な場合の引数の数が呼び出しに表示されます。

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

### 2。 UO.ApiParameterExists — 2 — スクリプト関数

**引数と実行の流れ：**

- 2 番目の例では、C# または格納された引数セレクターをテストします。 Int(値) は存在しますが、Int() は存在しません。 backpackはセレクターです。スクリプトは、示されている呼び出しに従って、1 または "1:0" を返します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

### 3。 UO.ApiParameterExists - 3 - シナリオクラス

**引数と実行の流れ：**

- 3 番目の例には、完全なヘルパー関数が含まれています。削除された短い形式またはサポートされていないアリティを、利用可能な形式と比較します。パラメータ名、first、second、および count のパス名/カウントは変更されません。結果は、呼び出しチェックの場合は 0、値チェックの場合は 0:1 です。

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```
