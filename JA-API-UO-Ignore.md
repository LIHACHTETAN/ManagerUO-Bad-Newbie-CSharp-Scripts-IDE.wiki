[Українська](API-UO-Ignore) · [Русский](RU-API-UO-Ignore) · [English](EN-API-UO-Ignore) · [Deutsch](DE-API-UO-Ignore) · [Français](FR-API-UO-Ignore) · [Italiano](IT-API-UO-Ignore) · [Español](ES-API-UO-Ignore) · [繁體中文](ZH-TW-API-UO-Ignore) · [日本語](JA-API-UO-Ignore) · [한국어](KO-API-UO-Ignore)

# UO.Ignore

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Ignore(object? arg0);
void UO.Ignore(object? arg0, object? arg1);
```

通常の検索無視リストに serial を追加または削除します。

## 引数

- `id` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `stateValue` — オプションのモード。数字 0 がオフになり、ゼロ以外の場合はオンになります。 「off」、「false」（大文字と小文字を区別しない）、および正確に「0」の行はオフになります。他の行には以下が含まれます。モード引数なし - 追加します。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Ignore(id) は、bridge.Ignore(serial) を呼び出し、serial を State.IgnoredSerials に追加します。 Ignore(id,stateValue) ​​は、Ignore または無視を選択します。空でない文字列は true とみなされません。リストされたエスケープ ワードは個別に処理されます。
- これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルターは個別に保存されます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 通常の検索無視リストに serial を追加または削除します。

```csharp
UO.Ignore("lasttarget");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Ignore(id) は、bridge.Ignore(serial) を呼び出し、serial を State.IgnoredSerials に追加します。 Ignore(id,stateValue) ​​は、Ignore または無視を選択します。空でない文字列は true とみなされません。リストされたエスケープ ワードは個別に処理されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルターは個別に保存されます。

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
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
