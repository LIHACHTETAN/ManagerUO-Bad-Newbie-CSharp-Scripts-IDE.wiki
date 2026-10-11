[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# 録音・再生

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

サポートされているアクションを記録して繰り返します。記録および再生制限の構成は、コマンドの実装によって決まります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| SetRec | [UO.SetRec](JA-UO-Topic-record-playback#uo-setrec) |
| UseRec | [UO.UseRec](JA-UO-Topic-record-playback#uo-userec) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 録音

[UO.SetRec](JA-UO-Topic-record-playback#uo-setrec) · [UO.UseRec](JA-UO-Topic-record-playback#uo-userec)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.SetRec

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-record-playback#uo-setrec)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-record-playback#uo-userec)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

## コマンドの完全なリファレンス

---

<a name="uo-setrec"></a>
## UO.SetRec

[Українська](UO-Topic-record-playback#uo-setrec) · [Русский](RU-UO-Topic-record-playback#uo-setrec) · [English](EN-UO-Topic-record-playback#uo-setrec) · [Deutsch](DE-UO-Topic-record-playback#uo-setrec) · [Français](FR-UO-Topic-record-playback#uo-setrec) · [Italiano](IT-UO-Topic-record-playback#uo-setrec) · [Español](ES-UO-Topic-record-playback#uo-setrec) · [繁體中文](ZH-TW-UO-Topic-record-playback#uo-setrec) · [日本語](JA-UO-Topic-record-playback#uo-setrec) · [한국어](KO-UO-Topic-record-playback#uo-setrec)

<a name="uo-setrec-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetRec();
```

次のレガシー コマンド UO の記録を準備します。

<a name="uo-setrec-引数"></a>
### 引数

パラメータはありません。

<a name="uo-setrec-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-setrec-動作"></a>
### 動作

- ExecuteLegacyManualAlias は状態をクリアします。 RecordedAction を実行し、recordNextLegacyAction=true を設定します。 SetRec/UseRec を除く、同じレガシー ディスパッチャーへの次の呼び出しでは、コマンドを実行する前に名前と引数がシリアル化され、その後フラグがクリアされます。
- これは、すべてのマウス操作、UO ゲッター、サーバー イベントを記録するわけではありません。サポートされているレガシー ディスパッチャからのコマンドを 1 つだけ繰り返します。古い保存はすぐに消去されます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。
- このエントリでは、引数の型 int、double、string、recursive Array、および void が保持されます。他のオブジェクトはテキスト ToString として書き込まれます。ライブオブジェクト/ハンドルは繰り返しても復元されません。
- RecordedAction はプロファイルの一般的な状態であり、recordNextLegacyAction/replayingLegacyAction はこの InjectionApiUO のプライベート フィールドです。このインスタンスのみが次の従来の呼び出しを記録します。別のスクリプトは共有書き込みをクリアまたは再実行できますが、そのインスタンスの書き込み待機フラグは消費しません。
- 厳密には引数なしで、SetRec() のみが登録されます。 RecordedAction はすぐにクリアされるため、remain() はそのインスタンスによって後続のレガシー アクションが書き込まれる前に 0 を返します。書き込み待機を有効にしても、それ自体は保存されたアクションを作成しません。 main() は読み取りのみを行い、待機フラグを消費しません。

<a name="uo-setrec-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setrec-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="uo-setrec-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 次のレガシー コマンド UO の記録を準備します。

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="uo-setrec-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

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

<a name="uo-setrec-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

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

---

<a name="uo-userec"></a>
## UO.UseRec

[Українська](UO-Topic-record-playback#uo-userec) · [Русский](RU-UO-Topic-record-playback#uo-userec) · [English](EN-UO-Topic-record-playback#uo-userec) · [Deutsch](DE-UO-Topic-record-playback#uo-userec) · [Français](FR-UO-Topic-record-playback#uo-userec) · [Italiano](IT-UO-Topic-record-playback#uo-userec) · [Español](ES-UO-Topic-record-playback#uo-userec) · [繁體中文](ZH-TW-UO-Topic-record-playback#uo-userec) · [日本語](JA-UO-Topic-record-playback#uo-userec) · [한국어](KO-UO-Topic-record-playback#uo-userec)

<a name="uo-userec-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.UseRec();
```

保存された従来のコマンド UO を繰り返します。

<a name="uo-userec-引数"></a>
### 引数

パラメータはありません。

<a name="uo-userec-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-userec-動作"></a>
### 動作

- TryDeserializeRecordedLegacyAction は、YOKOREC1 プレフィックスと型付き引数をチェックします。エントリがありません/無効です - ローカル メッセージ、アクションはありません。有効なエントリは、保存された名前と引数を使用して ExecuteLegacyManualAlias を呼び出します。
- replayingLegacyAction フラグは、リプレイ自体の書き込みを保護し、エラーが発生した場合でも、`finally` でクリアされます。エントリは繰り返しても削除されません: UseRec を再度呼び出すことができます。名前/serial は、保存されたタイプと現在のワールドに従って解決されます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。
- このエントリでは、引数の型 int、double、string、recursive Array、および void が保持されます。他のオブジェクトはテキスト ToString として書き込まれます。ライブオブジェクト/ハンドルは繰り返しても復元されません。
- RecordedAction はプロファイルの一般的な状態であり、recordNextLegacyAction/replayingLegacyAction はこの InjectionApiUO のプライベート フィールドです。このインスタンスのみが次の従来の呼び出しを記録します。別のスクリプトは共有書き込みをクリアまたは再実行できますが、そのインスタンスの書き込み待機フラグは消費しません。

<a name="uo-userec-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-userec-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="uo-userec-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存された従来のコマンド UO を繰り返します。

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="uo-userec-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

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

<a name="uo-userec-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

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
