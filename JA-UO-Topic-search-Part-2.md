[Українська](UO-Topic-search-Part-2) · [Русский](RU-UO-Topic-search-Part-2) · [English](EN-UO-Topic-search-Part-2) · [Deutsch](DE-UO-Topic-search-Part-2) · [Français](FR-UO-Topic-search-Part-2) · [Italiano](IT-UO-Topic-search-Part-2) · [Español](ES-UO-Topic-search-Part-2) · [繁體中文](ZH-TW-UO-Topic-search-Part-2) · [日本語](JA-UO-Topic-search-Part-2) · [한국어](KO-UO-Topic-search-Part-2)

# 検索 — 2

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## リファレンスの各部

[1](JA-UO-Topic-search) · [2](JA-UO-Topic-search-Part-2)

## コマンドの完全なリファレンス

---

<a name="uo-ignore"></a>
## UO.Ignore

[Українська](UO-Topic-search-Part-2#uo-ignore) · [Русский](RU-UO-Topic-search-Part-2#uo-ignore) · [English](EN-UO-Topic-search-Part-2#uo-ignore) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignore) · [Français](FR-UO-Topic-search-Part-2#uo-ignore) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignore) · [Español](ES-UO-Topic-search-Part-2#uo-ignore) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignore) · [日本語](JA-UO-Topic-search-Part-2#uo-ignore) · [한국어](KO-UO-Topic-search-Part-2#uo-ignore)

<a name="uo-ignore-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Ignore(object? arg0);
void UO.Ignore(object? arg0, object? arg1);
```

通常の検索無視リストに serial を追加または削除します。

<a name="uo-ignore-引数"></a>
### 引数

- `id` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `stateValue` — オプションのモード。数字 0 がオフになり、ゼロ以外の場合はオンになります。 「off」、「false」（大文字と小文字を区別しない）、および正確に「0」の行はオフになります。他の行には以下が含まれます。モード引数なし - 追加します。

<a name="uo-ignore-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-ignore-動作"></a>
### 動作

- Ignore(id) は、bridge.Ignore(serial) を呼び出し、serial を State.IgnoredSerials に追加します。 Ignore(id,stateValue) ​​は、Ignore または無視を選択します。空でない文字列は true とみなされません。リストされたエスケープ ワードは個別に処理されます。
- これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルターは個別に保存されます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-ignore-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-ignore-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="uo-ignore-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 通常の検索無視リストに serial を追加または削除します。

```csharp
UO.Ignore("lasttarget");
```

<a name="uo-ignore-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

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

<a name="uo-ignore-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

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

---

<a name="uo-ignoreoff"></a>
## UO.IgnoreOff

[Українська](UO-Topic-search-Part-2#uo-ignoreoff) · [Русский](RU-UO-Topic-search-Part-2#uo-ignoreoff) · [English](EN-UO-Topic-search-Part-2#uo-ignoreoff) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignoreoff) · [Français](FR-UO-Topic-search-Part-2#uo-ignoreoff) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignoreoff) · [Español](ES-UO-Topic-search-Part-2#uo-ignoreoff) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignoreoff) · [日本語](JA-UO-Topic-search-Part-2#uo-ignoreoff) · [한국어](KO-UO-Topic-search-Part-2#uo-ignoreoff)

<a name="uo-ignoreoff-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.IgnoreOff(object? arg0);
```

通常の無視リストから 1 つの serial を削除します。

<a name="uo-ignoreoff-引数"></a>
### 引数

- `id` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

<a name="uo-ignoreoff-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-ignoreoff-動作"></a>
### 動作

- Bridge.Unignore は、State.IgnoredSerials から ID を削除します。他の serial および名前付きの AddIgnoreList フィルターはクリアされません。アイテムは世界から削除されません。
- 検索フィルターのローカル変更。パケットは送信されません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-ignoreoff-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-ignoreoff-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="uo-ignoreoff-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 通常の無視リストから 1 つの serial を削除します。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.IgnoreOff(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.Unignore は、State.IgnoredSerials から ID を削除します。他の serial および名前付きの AddIgnoreList フィルターはクリアされません。アイテムは世界から削除されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.IgnoreOff(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 検索フィルターのローカル変更。パケットは送信されません。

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.IgnoreOff(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ignorereset"></a>
## UO.IgnoreReset

[Українська](UO-Topic-search-Part-2#uo-ignorereset) · [Русский](RU-UO-Topic-search-Part-2#uo-ignorereset) · [English](EN-UO-Topic-search-Part-2#uo-ignorereset) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignorereset) · [Français](FR-UO-Topic-search-Part-2#uo-ignorereset) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignorereset) · [Español](ES-UO-Topic-search-Part-2#uo-ignorereset) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignorereset) · [日本語](JA-UO-Topic-search-Part-2#uo-ignorereset) · [한국어](KO-UO-Topic-search-Part-2#uo-ignorereset)

<a name="uo-ignorereset-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.IgnoreReset();
```

無視されたserialの通常リストをクリアします。

<a name="uo-ignorereset-引数"></a>
### 引数

パラメータはありません。

<a name="uo-ignorereset-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-ignorereset-動作"></a>
### 動作

- Bridge.IgnoreReset は State.IgnoredSerials.Clear を呼び出します。ブリッジ セッション全体の別の検索によって追加されたものも含め、このフィルターからすべての serial を削除します。
- AddIgnoreList という名前のクリア、オブジェクトの削除、または FindType の結果のリセットは行いません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-ignorereset-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-ignorereset-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="uo-ignorereset-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 無視されたserialの通常リストをクリアします。

```csharp
UO.IgnoreReset();
```

<a name="uo-ignorereset-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.IgnoreReset は State.IgnoredSerials.Clear を呼び出します。ブリッジ セッション全体の別の検索によって追加されたものも含め、このフィルターからすべての serial を削除します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="uo-ignorereset-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- AddIgnoreList という名前のクリア、オブジェクトの削除、または FindType の結果のリセットは行いません。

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

---

<a name="uo-infofindlist"></a>
## UO.InfoFindList

[Українська](UO-Topic-search-Part-2#uo-infofindlist) · [Русский](RU-UO-Topic-search-Part-2#uo-infofindlist) · [English](EN-UO-Topic-search-Part-2#uo-infofindlist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-infofindlist) · [Français](FR-UO-Topic-search-Part-2#uo-infofindlist) · [Italiano](IT-UO-Topic-search-Part-2#uo-infofindlist) · [Español](ES-UO-Topic-search-Part-2#uo-infofindlist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-infofindlist) · [日本語](JA-UO-Topic-search-Part-2#uo-infofindlist) · [한국어](KO-UO-Topic-search-Part-2#uo-infofindlist)

<a name="uo-infofindlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.InfoFindList();
```

保存された定義 AddFindList をクライアントのローカル ログに出力します。ルールを追加または削除した後に、名前、順序、type、hue を確認するのに役立ちます。世界で見つかったオブジェクトは表示されません。

<a name="uo-infofindlist-引数"></a>
### 引数

パラメータはありません。

<a name="uo-infofindlist-戻り値"></a>
### 戻り値

void: 戻り値はありません。呼び出しを変数に割り当てたり、true/1 でテストしたりしないでください。定義の状態は推測できます UO.InfoFindList();検索自体は、UO.FindList() 経由で個別に起動されます。

<a name="uo-infofindlist-動作"></a>
### 動作

- 引数を受け入れません。現在のランタイムのすべてのセットを 1 行に出力します。
- AddFindList が 2 つの引数を指定して呼び出された場合、list|type|color エントリには色がありません。 "|"エントリ間で使用されます。数値リテラルは 10 進数のテキストで表示されます。この順序は加算に相当します。
- FindList は実行されず、FindItem/FindCount は変化しません。空のストアの場合、空の文字列がメッセージ チャネルに渡されます。これは、明示的な「リストが空です」というメッセージではありません。
- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-infofindlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-infofindlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.InfoFindList");
UO.InfoFindList();
```

<a name="uo-infofindlist-1作成されたルールを確認する---直接スクリプト"></a>
#### 1。作成されたルールを確認する - 直接スクリプト

**引数と実行の流れ：**

- このために、ライン戦利品|3821|-1 | を設定します。戦利品|3962|-1: 3821 = 0x0EED、3962 = 0x0F7A。これは見つかったもののserialではなく、typeです。

```csharp
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-infofindlist-2削除前後の定義比較---スクリプト機能"></a>
#### 2。削除前後の定義比較 - スクリプト機能

**引数と実行の流れ：**

- Before/After の出力では、1 つの色だけが削除されていることがわかります。他の名前付きセットが存在する場合は、それらも表示されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("check");
    UO.AddFindList("check", 0x0EED, 0);
    UO.AddFindList("check", 0x0EED, 0x0044);
    UO.Print("Before:");
    UO.InfoFindList();
    UO.DeleteFindList("check", 0x0EED, 0x0044);
    UO.Print("After:");
    UO.InfoFindList();
    return null;
}
```

<a name="uo-infofindlist-3ルールと物事の実際の存在を区別する---シナリオクラス"></a>
#### 3。ルールと物事の実際の存在を区別する - シナリオクラス

**引数と実行の流れ：**

- 在庫|3821 の存在はルールを確認しますが、金の存在は確認しません。検索が成功すると、serial の数とユニットの合計が読み取られます。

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
        UO.ClearFindList("stock");
        UO.AddFindList("stock", 0x0EED);
        UO.InfoFindList();
        var first = UO.FindList("stock", "backpack");
        if (Truth(first == ""))
        {
            UO.Print("Rule exists, but no matching item is loaded");
        }
        else
        {
            UO.Print("Objects: " + Convert.ToString(UO.FindCount()));
            UO.Print("Units: " + Convert.ToString(UO.FindFullQuantity()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mfgi"></a>
## UO.MFGI

[Українська](UO-Topic-search-Part-2#uo-mfgi) · [Русский](RU-UO-Topic-search-Part-2#uo-mfgi) · [English](EN-UO-Topic-search-Part-2#uo-mfgi) · [Deutsch](DE-UO-Topic-search-Part-2#uo-mfgi) · [Français](FR-UO-Topic-search-Part-2#uo-mfgi) · [Italiano](IT-UO-Topic-search-Part-2#uo-mfgi) · [Español](ES-UO-Topic-search-Part-2#uo-mfgi) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-mfgi) · [日本語](JA-UO-Topic-search-Part-2#uo-mfgi) · [한국어](KO-UO-Topic-search-Part-2#uo-mfgi)

<a name="uo-mfgi-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MFGI();
```

現在の検索結果のリストを印刷します。

<a name="uo-mfgi-引数"></a>
### 引数

パラメータはありません。

<a name="uo-mfgi-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-mfgi-動作"></a>
### 動作

- ExecuteLegacyManualAlias は GetFoundItems を読み取り、各 serial を 0xXXXXXXXX としてフォーマットし、行を「|」で連結します。デリミタ。新しい検索は実行されません。空のリストは空の文字列を返します。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

<a name="uo-mfgi-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-mfgi-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="uo-mfgi-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在の検索結果のリストを印刷します。

```csharp
UO.MFGI();
```

<a name="uo-mfgi-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は GetFoundItems を読み取り、各 serial を 0xXXXXXXXX としてフォーマットし、行を「|」で連結します。デリミタ。新しい検索は実行されません。空のリストは空の文字列を返します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="uo-mfgi-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

---

<a name="uo-selectignorelist"></a>
## UO.SelectIgnoreList

[Українська](UO-Topic-search-Part-2#uo-selectignorelist) · [Русский](RU-UO-Topic-search-Part-2#uo-selectignorelist) · [English](EN-UO-Topic-search-Part-2#uo-selectignorelist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-selectignorelist) · [Français](FR-UO-Topic-search-Part-2#uo-selectignorelist) · [Italiano](IT-UO-Topic-search-Part-2#uo-selectignorelist) · [Español](ES-UO-Topic-search-Part-2#uo-selectignorelist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-selectignorelist) · [日本語](JA-UO-Topic-search-Part-2#uo-selectignorelist) · [한국어](KO-UO-Topic-search-Part-2#uo-selectignorelist)

<a name="uo-selectignorelist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SelectIgnoreList(object? arg0);
```

アクティブな名前付き検索フィルターを切り替えます。保存されたルールを削除せずに、マイニング、ソート、ターゲティングの間で例外セットを変更すると便利です。このコマンドは検索自体を実行しません。

<a name="uo-selectignorelist-引数"></a>
### 引数

- `list` — 空ではない任意の名前、たとえば「loot_skip」。名前では大文字と小文字は区別されません。これはアイテムの名前ではなく、serial コンテナの名前でも、FindList の名前でもありません。ここでは空の文字列 "" も使用できます: 名前付きルールを無効にします。

<a name="uo-selectignorelist-戻り値"></a>
### 戻り値

void - 値なし。 var result = およびチェック =true を使用せずに、別の行で使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

<a name="uo-selectignorelist-動作"></a>
### 動作

- 存在しない名前を指定すると、空のフィルターが選択されます。この名前の故 AddIgnoreList が次の探索で行動を開始します。通常のIgnore(serial)は、選択に関係なく動作し続けます。
- 名前付きリストにはルール graphic/type + hue が含まれ、通常の Ignore には特定の serial が含まれます。これらは異なるフィルタです。検索でサポートされている場合は結合されます。オブジェクトは引き続き表示され、UseObject/MoveItem から直接アクセスできます。これはHide や行為の禁止ではありません。
- リスト名では大文字と小文字が区別されません。エッジスペースが削除されます。 1 つの名前付きリストがアクティブで、初期状態はデフォルトです。 AddIgnoreList は自動的に選択しません。 SelectIgnoreList("") は、指定されたフィルターのみを無効にします。
- このルールは、追加後にアップロードされたアイテムを含む、新しい検索に適用されます。すでに受信した配列と前の結果 FindCount は、新たな検索が行われるまで再計算されません。すべてを除外する場合を除き、ルール -1、-1 を含むリストを選択しないでください。
- フィルターでは、FindType/FindTypeEx/FindTypesArrayEx、FindList、FindAtCoord、FindNotoriety、Count/CountEx、および拡張選択GetMobiles、GetWorldItems、UseType、 WaitTarget、Attack/AttackNearest/FindMan。 includeIgnored=true を指定すると、serial と type/hue の両方がバイパスされます。引数のない完全な列挙型 GetContent/GetEquipment、GetWorldItems()、および口頭の FindMobile(human,near,...) は、これらのルールを使用しません。
- GetIgnoreList は、明示的に追加された serial のみを返します。名前付きリストの行はこの配列には含まれません。 IgnoreReset は serial フィルター全体をクリアし、IgnoreOff(serial) は 1 つの serial 例外を削除します。名前付きルールは保持されます。引数なしの ClearIgnoreList() は両方のビューをクリアします。
- この状態は、クライアント プロファイル スクリプトの一般的な状態に属します。この変更は、この状態の他のスクリプトに影響します。設定は保存されたスナップショットに含まれます。ルールを変更した後、別のスクリプトは以前に取得したスナップショットを使用して検索を実行できます。次の検索では更新が表示されます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-selectignorelist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-selectignorelist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SelectIgnoreList");
UO.SelectIgnoreList("SORT");
```

<a name="uo-selectignorelist-1並べ替えモードの切り替え---直接スクリプト"></a>
#### 1。並べ替えモードの切り替え - 直接スクリプト

**引数と実行の流れ：**

- SORT と sort は 1 つのリストです。検索では、最初に許可されたバックパック オブジェクトが選択されます。名前を保存しても、名前は転送されません。

```csharp
UO.AddIgnoreList("sort", 0x0EED);
UO.SelectIgnoreList("SORT");
var item = UO.FindType(-1, -1, "backpack");
if (Truth(item != ""))
{
    UO.AddObject("sort_candidate", item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-2ルール-type-をオフにしセット自体を保存します---スクリプト関数"></a>
#### 2。ルール type をオフにし、セット自体を保存します - スクリプト関数

**引数と実行の流れ：**

- 空の行は、指定されたフィルターのみを無効にします。後で復元するには、セット名を再度渡します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SelectIgnoreList("");
    var gold = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(gold != ""))
    {
        UO.AddObject("gold_candidate", gold);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-3名前を選択した後にフィルターを準備します---スクリプト-クラス"></a>
#### 3。名前を選択した後にフィルターを準備します - スクリプト クラス

**引数と実行の流れ：**

- 後でルールを追加する前は空です。一度追加されると、たとえ出現したばかりであっても、ゴールドのスタックは次の検索に合格しません。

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
        UO.SelectIgnoreList("later");
        UO.AddIgnoreList("later", 0x0EED);
        var item = UO.FindType(0x0EED, -1, "ground");
        if (Truth(item == ""))
        {
            UO.Print("Gold is excluded by the selected rule");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setbadlocation"></a>
## UO.SetBadLocation

[Українська](UO-Topic-search-Part-2#uo-setbadlocation) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadlocation) · [English](EN-UO-Topic-search-Part-2#uo-setbadlocation) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadlocation) · [Français](FR-UO-Topic-search-Part-2#uo-setbadlocation) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadlocation) · [Español](ES-UO-Topic-search-Part-2#uo-setbadlocation) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadlocation) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadlocation) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadlocation)

<a name="uo-setbadlocation-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

次のルート MoveXY、NewMoveXY、MoveXYZ、PMove の禁止セルのリストに X/Y を追加し、GetPathArray/GetPathArray3D を要求します。

<a name="uo-setbadlocation-引数"></a>
### 引数

- `X` — 除外されたセルのワールド X。
- `Y` — 除外されたセルのワールド Y。

<a name="uo-setbadlocation-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

<a name="uo-setbadlocation-動作"></a>
### 動作

- キーは X/Y、マップなし、Z で構成されます。座標は 0..65535 内の整数である必要があります。範囲外になるとスクリプト エラーが発生します。
- 禁止事項は、呼び出し側スクリプトのランタイムに適用されます。新しいルートまたはリクエストは、そのスナップショットを受け取ります。すでに実行中のルートは、内部の再計算を含むスナップショットを保存します。リストを変更したら、新しいルートを開始します。
- これはマップの変更ではありません。通常の手動移動やその他の実行時ルートはこの禁止を受けません。禁止マークが付いている場合でも、元の広場から離れることができます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-setbadlocation-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setbadlocation-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="uo-setbadlocation-1隣接するセルを計算から除外---直接スクリプト"></a>
#### 1。隣接するセルを計算から除外 - 直接スクリプト

**引数と実行の流れ：**

- X/Y - 文字の東のセル。
- トラバースが可能な場合は、別のフルパスが返されます。キャラクターは動きません。

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadlocation-2-2-つのセルを追加---スクリプト関数"></a>
#### 2。 2 つのセルを追加 - スクリプト関数

**引数と実行の流れ：**

- 呼び出しごとに 1 つの X/Y ペアが追加されます。
- ペアを繰り返しても、2 番目の個別の禁止は作成されません。 Z はパラメータではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="uo-setbadlocation-3隣接するセルに既知の障害物を設定する---シナリオ-クラス"></a>
#### 3。隣接するセルに既知の障害物を設定する - シナリオ クラス

**引数と実行の流れ：**

- 座標を実際に通行できないセルに置き換えます。このコマンドはローカル ルート データを設定し、ワールド内にオブジェクトを作成しません。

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

---

<a name="uo-setbadobject"></a>
## UO.SetBadObject

[Українська](UO-Topic-search-Part-2#uo-setbadobject) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadobject) · [English](EN-UO-Topic-search-Part-2#uo-setbadobject) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadobject) · [Français](FR-UO-Topic-search-Part-2#uo-setbadobject) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadobject) · [Español](ES-UO-Topic-search-Part-2#uo-setbadobject) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadobject) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadobject) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadobject)

<a name="uo-setbadobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

次のルートから除外し、graphic と hue で選択されたロードされたワールド オブジェクトの周囲のセルのパスをクエリします。

<a name="uo-setbadobject-引数"></a>
### 引数

- `ObjType` - アイテムのグラフィック/type、0..65535。 0xFFFF または -1 は任意のタイプを許可します。これは serial 固有のインスタンスではありません。
- `Color` — アイテムの色合い、0..65535。 0xFFFF または -1 では任意の色を使用できます。 0 は正確に hue 0 を意味します。
- `Radius` — セル内の半径、0..255 を含みます。 0 は項目セルを除外します。 R は、対角のセルを含め、周囲の正方形 max(abs(dx),abs(dy)) <= R を除外します。

<a name="uo-setbadobject-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

<a name="uo-setbadobject-動作"></a>
### 動作

- パラメータは必須です。範囲が不適切な場合、サイレント数値切り捨てではなく、スクリプト エラーが発生します。
- ルールは現在のランタイムに蓄積されます。一致ルールが結合されます。最大の半径が 1 つの項目に適用されます。 ClearBadObjectList はこれらのルールをすべて削除します。
- Container=0 でロードされた動的アイテムは、クライアントがアクセスできるドアを含めて考慮されます。コンテナ内のアイテム、NPC、およびマップの静的情報は、このフィルターでは選択されません。文字には avoidMobiles を使用し、個々のセルには SetBadLocation を使用します。
- MoveXY/NewMoveXY/MoveXYZ/PMove または GetPathArray/GetPathArray3D を開始すると、アイテムのルールと位置のスナップショットが作成されます。ワールドとリストをさらに変更しても、このスナップショットは変更されません。新たに起動すると、新しいデータが受信されます。
- フィルターはサーバーに何も送信せず、閉じたコンテナーにコンテンツを強制的にロードしたり、手動の動作を変更したりしません。 X/Y ルールには個別の Z 制限はありません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-setbadobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setbadobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="uo-setbadobject-1特定のタイプのオブジェクトをバイパスする---直接スクリプト"></a>
#### 1。特定のタイプのオブジェクトをバイパスする - 直接スクリプト

**引数と実行の流れ：**

- ObjType=0x398C - 例 graphic: サーバー上の障害物のタイプに置き換えます。 Color=0xFFFF は任意の色を選択します。半径=1 は、一致する各アイテムの周囲の3×3 の正方形を削除します。
- NewMoveXY は、コールバックなし、タイムアウト = 5000 ミリ秒で、正確な X/Y で 5 セル東に徒歩で移動します。 ok=1 は目標を達成することを意味します。 0 はバイパスを確認しません。

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

<a name="uo-setbadobject-2動きのない正確な色でパスを確認---スクリプト機能"></a>
#### 2。動きのない正確な色でパスを確認 - スクリプト機能

**引数と実行の流れ：**

- Color=0x0044 は hue のみを選択し、Radius=0 は項目が占有しているセルのみを除外します。 ClearBadObjectList は、以前のタイプと色のルールを削除します。
- GetPathArray は、原点を含むエントリ [x,y,z] を返します。空の配列は、現在の制約を考慮すると完全なパスが存在しないことを意味します。キャラクターはそのまま残ります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadobject-3世界中のオブジェクトのセルを一時的に除外します---スクリプト-クラス"></a>
#### 3。世界中のオブジェクトのセルを一時的に除外します - スクリプト クラス

**引数と実行の流れ：**

- ObjType=-1 と Color=-1 は両方ともワイルドカードです。 Radius=0 は、読み込まれたすべてのワールド アイテムのセルを除外しますが、NPC やバッグの中身は除外しません。
- クリーンアップは今後のリクエストに適用されます。すでに受信したパスは保存されます。これは座標の配列であり、アクティブなルートではありません。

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
