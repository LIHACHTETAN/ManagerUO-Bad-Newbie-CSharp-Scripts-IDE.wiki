[Українська](API-UO-UseRec) · [Русский](RU-API-UO-UseRec) · [English](EN-API-UO-UseRec) · [Deutsch](DE-API-UO-UseRec) · [Français](FR-API-UO-UseRec) · [Italiano](IT-API-UO-UseRec) · [Español](ES-API-UO-UseRec) · [繁體中文](ZH-TW-API-UO-UseRec) · [日本語](JA-API-UO-UseRec) · [한국어](KO-API-UO-UseRec)

# UO.UseRec

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.UseRec();
```

保存された従来のコマンド UO を繰り返します。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- TryDeserializeRecordedLegacyAction は、YOKOREC1 プレフィックスと型付き引数をチェックします。エントリがありません/無効です - ローカル メッセージ、アクションはありません。有効なエントリは、保存された名前と引数を使用して ExecuteLegacyManualAlias を呼び出します。
- replayingLegacyAction フラグは、リプレイ自体の書き込みを保護し、エラーが発生した場合でも、`finally` でクリアされます。エントリは繰り返しても削除されません: UseRec を再度呼び出すことができます。名前/serial は、保存されたタイプと現在のワールドに従って解決されます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。
- このエントリでは、引数の型 int、double、string、recursive Array、および void が保持されます。他のオブジェクトはテキスト ToString として書き込まれます。ライブオブジェクト/ハンドルは繰り返しても復元されません。
- RecordedAction はプロファイルの一般的な状態であり、recordNextLegacyAction/replayingLegacyAction はこの InjectionApiUO のプライベート フィールドです。このインスタンスのみが次の従来の呼び出しを記録します。別のスクリプトは共有書き込みをクリアまたは再実行できますが、そのインスタンスの書き込み待機フラグは消費しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存された従来のコマンド UO を繰り返します。

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- TryDeserializeRecordedLegacyAction は、YOKOREC1 プレフィックスと型付き引数をチェックします。エントリがありません/無効です - ローカル メッセージ、アクションはありません。有効なエントリは、保存された名前と引数を使用して ExecuteLegacyManualAlias を呼び出します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- replayingLegacyAction フラグは、リプレイ自体の書き込みを保護し、エラーが発生した場合でも、`finally` でクリアされます。エントリは繰り返しても削除されません: UseRec を再度呼び出すことができます。名前/serial は、保存されたタイプと現在のワールドに従って解決されます。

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
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```
