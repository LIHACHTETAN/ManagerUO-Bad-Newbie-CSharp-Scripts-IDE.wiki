[Українська](API-UO-SetRec) · [Русский](RU-API-UO-SetRec) · [English](EN-API-UO-SetRec) · [Deutsch](DE-API-UO-SetRec) · [Français](FR-API-UO-SetRec) · [Italiano](IT-API-UO-SetRec) · [Español](ES-API-UO-SetRec) · [繁體中文](ZH-TW-API-UO-SetRec) · [日本語](JA-API-UO-SetRec) · [한국어](KO-API-UO-SetRec)

# UO.SetRec

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetRec();
```

次のレガシー コマンド UO の記録を準備します。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は状態をクリアします。 RecordedAction を実行し、recordNextLegacyAction=true を設定します。 SetRec/UseRec を除く、同じレガシー ディスパッチャーへの次の呼び出しでは、コマンドを実行する前に名前と引数がシリアル化され、その後フラグがクリアされます。
- これは、すべてのマウス操作、UO ゲッター、サーバー イベントを記録するわけではありません。サポートされているレガシー ディスパッチャからのコマンドを 1 つだけ繰り返します。古い保存はすぐに消去されます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。
- このエントリでは、引数の型 int、double、string、recursive Array、および void が保持されます。他のオブジェクトはテキスト ToString として書き込まれます。ライブオブジェクト/ハンドルは繰り返しても復元されません。
- RecordedAction はプロファイルの一般的な状態であり、recordNextLegacyAction/replayingLegacyAction はこの InjectionApiUO のプライベート フィールドです。このインスタンスのみが次の従来の呼び出しを記録します。別のスクリプトは共有書き込みをクリアまたは再実行できますが、そのインスタンスの書き込み待機フラグは消費しません。
- 厳密には引数なしで、SetRec() のみが登録されます。 RecordedAction はすぐにクリアされるため、remain() はそのインスタンスによって後続のレガシー アクションが書き込まれる前に 0 を返します。書き込み待機を有効にしても、それ自体は保存されたアクションを作成しません。 main() は読み取りのみを行い、待機フラグを消費しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 次のレガシー コマンド UO の記録を準備します。

```csharp
UO.SetRec();
UO.Light(15);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は状態をクリアします。 RecordedAction を実行し、recordNextLegacyAction=true を設定します。 SetRec/UseRec を除く、同じレガシー ディスパッチャーへの次の呼び出しでは、コマンドを実行する前に名前と引数がシリアル化され、その後フラグがクリアされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これは、すべてのマウス操作、UO ゲッター、サーバー イベントを記録するわけではありません。サポートされているレガシー ディスパッチャからのコマンドを 1 つだけ繰り返します。古い保存はすぐに消去されます。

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
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```
