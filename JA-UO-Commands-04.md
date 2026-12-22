# UO コマンド 4

<a name="entry-api-uo-clearfindlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfindlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfindlist) · [English](EN-UO-Commands-03#entry-api-uo-clearfindlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfindlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearfindlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfindlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearfindlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfindlist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearfindlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfindlist)

<a name="entry-api-uo-clearfindlist-uoclearfindlist"></a>
## UO.ClearFindList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearfindlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? list);
```

現在のランタイムの 1 つの名前付き検索セット、またはすべてのセット AddFindList の定義を削除します。ルールが蓄積するのを防ぐためにフィルターを再構成する前に使用されます。

<a name="entry-api-uo-clearfindlist-引数"></a>
### 引数

- `list` — ルールセットの名前 (例: 「loot」)。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーや見つかったアイテムの配列ではありません。引数が欠落している場合、このランタイムの AddFindList のすべての定義が削除されます。

<a name="entry-api-uo-clearfindlist-戻り値"></a>
### 戻り値

void: 戻り値はありません。呼び出しを変数に割り当てたり、true/1 でテストしたりしないでください。定義の状態は推測できます UO.InfoFindList();検索自体は、UO.FindList() 経由で個別に起動されます。

<a name="entry-api-uo-clearfindlist-動作"></a>
### 動作

- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 存在しない名前は安全です。何も削除されません。このコマンドは、ゲーム アイテムの削除、Ignore のクリア、または移動のキャンセルを行いません。

<a name="entry-api-uo-clearfindlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearfindlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="entry-api-uo-clearfindlist-1-1-つのセットの再構成---直接スクリプト"></a>
#### 1。 1 つのセットの再構成 - 直接スクリプト

**引数と実行の流れ：**

- BuildLoot 内では戦利品のみがクリアされます。このスクリプトの他の名前付きセットは保存されます。

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="entry-api-uo-clearfindlist-2季節セットを交換し予備を保持---スクリプト機能"></a>
#### 2。季節セットを交換し、予備を保持 - スクリプト機能

**引数と実行の流れ：**

- SEASON レジスタは重要ではありません。予備が残っています。今シーズンは新しい type/hue のみです。クリーニング後、最初にレコードが追加され、その後、名前による検索が許可されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-clearfindlist-3新しいスクリプト-モードの前に完全にリセット---スクリプト-クラス"></a>
#### 3。新しいスクリプト モードの前に完全にリセット - スクリプト クラス

**引数と実行の流れ：**

- ClearFindList() は現在のランタイムのすべての定義に影響を与えるため、ライブラリ プロシージャには通常、自己名前付きフォームの方が適しています。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfindlist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearfindlist-uoclearfindlist--uoclearfindlist"></a>
#### `UO.ClearFindList()` — `UO.ClearFindList()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<a name="entry-api-uo-clearfindlist-uoclearfindlistlist--uoclearfindlistany"></a>
#### `UO.ClearFindList(list)` — `UO.ClearFindList(Any)`

**引数:** `list` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cleargumpsignore"></a>

[Українська](UO-Commands-04#entry-api-uo-cleargumpsignore) · [Русский](RU-UO-Commands-04#entry-api-uo-cleargumpsignore) · [English](EN-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Français](FR-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Español](ES-UO-Commands-03#entry-api-uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-cleargumpsignore) · [日本語](JA-UO-Commands-04#entry-api-uo-cleargumpsignore) · [한국어](KO-UO-Commands-03#entry-api-uo-cleargumpsignore)

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore"></a>
## UO.ClearGumpsIgnore

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-cleargumpsignore-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearGumpsIgnore();
```

無視されたガンプ ID とガンプ serial ランタイムの両方のセットをクリアします。

<a name="entry-api-uo-cleargumpsignore-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-cleargumpsignore-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-cleargumpsignore-動作"></a>
### 動作

- 窓を閉めません。クリアされると、GetGumpInfo は以前に無視されたガンプのスナップショットを再び返すことができます。

<a name="entry-api-uo-cleargumpsignore-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-cleargumpsignore-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-1状態のクリア---直接スクリプト"></a>
#### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- 無視されたガンプ ID とガンプ serial ランタイムの両方のセットをクリアします。

```csharp
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-2セットアップ後にクリア---スクリプト機能"></a>
#### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- 追加された無視ルールを削除します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="entry-api-uo-cleargumpsignore-3再パージ---スクリプト-クラス"></a>
#### 3。再パージ - スクリプト クラス

**引数と実行の流れ：**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cleargumpsignore-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore--uocleargumpsignore"></a>
#### `UO.ClearGumpsIgnore()` — `UO.ClearGumpsIgnore()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-cf53488cc8e74306).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearignorelist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearignorelist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearignorelist) · [English](EN-UO-Commands-03#entry-api-uo-clearignorelist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearignorelist) · [Français](FR-UO-Commands-03#entry-api-uo-clearignorelist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearignorelist) · [Español](ES-UO-Commands-03#entry-api-uo-clearignorelist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearignorelist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearignorelist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearignorelist)

<a name="entry-api-uo-clearignorelist-uoclearignorelist"></a>
## UO.ClearIgnoreList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearignorelist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? list);
```

検索例外をリセットします。名前付き - type/hue の 1 セットのみ。引数なし - すべての名前付きセットと、Ignore を通じて追加されたすべての serial。クリーンなルールで新しい並べ替えを開始すると便利です。

<a name="entry-api-uo-clearignorelist-引数"></a>
### 引数

- `list` — 空ではない任意の名前、たとえば「loot_skip」。名前では大文字と小文字は区別されません。これはアイテムの名前ではなく、serial コンテナの名前でも、FindList の名前でもありません。オプション。これが存在しないということは、アクティブ リストだけでなく、全体的なリセットを意味します。

<a name="entry-api-uo-clearignorelist-戻り値"></a>
### 戻り値

void - 値なし。 var result = およびチェック =true を使用せずに、別の行で使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

<a name="entry-api-uo-clearignorelist-動作"></a>
### 動作

- ClearIgnoreList("名前") は、結果として DeleteIgnoreList("名前") と同等です。ここでは空の文字列は許可されません。削除せずに無効にするには、SelectIgnoreList("") を使用します。
- 名前付きリストにはルール graphic/type + hue が含まれ、通常の Ignore には特定の serial が含まれます。これらは異なるフィルタです。検索でサポートされている場合は結合されます。オブジェクトは引き続き表示され、UseObject/MoveItem から直接アクセスできます。これはHide や行為の禁止ではありません。
- リスト名では大文字と小文字が区別されません。エッジスペースが削除されます。 1 つの名前付きリストがアクティブで、初期状態はデフォルトです。 AddIgnoreList は自動的に選択しません。 SelectIgnoreList("") は、指定されたフィルターのみを無効にします。
- このルールは、追加後にアップロードされたアイテムを含む、新しい検索に適用されます。すでに受信した配列と前の結果 FindCount は、新たな検索が行われるまで再計算されません。すべてを除外する場合を除き、ルール -1、-1 を含むリストを選択しないでください。
- フィルターでは、FindType/FindTypeEx/FindTypesArrayEx、FindList、FindAtCoord、FindNotoriety、Count/CountEx、および拡張選択GetMobiles、GetWorldItems、UseType、 WaitTarget、Attack/AttackNearest/FindMan。 includeIgnored=true を指定すると、serial と type/hue の両方がバイパスされます。引数のない完全な列挙型 GetContent/GetEquipment、GetWorldItems()、および口頭の FindMobile(human,near,...) は、これらのルールを使用しません。
- GetIgnoreList は、明示的に追加された serial のみを返します。名前付きリストの行はこの配列には含まれません。 IgnoreReset は serial フィルター全体をクリアし、IgnoreOff(serial) は 1 つの serial 例外を削除します。名前付きルールは保持されます。引数なしの ClearIgnoreList() は両方のビューをクリアします。
- この状態は、クライアント プロファイル スクリプトの一般的な状態に属します。この変更は、この状態の他のスクリプトに影響します。設定は保存されたスナップショットに含まれます。ルールを変更した後、別のスクリプトは以前に取得したスナップショットを使用して検索を実行できます。次の検索では更新が表示されます。

<a name="entry-api-uo-clearignorelist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearignorelist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="entry-api-uo-clearignorelist-1一時セットをクリアし残りを保持---直接スクリプト"></a>
#### 1。一時セットをクリアし、残りを保持 - 直接スクリプト

**引数と実行の流れ：**

- 一時的に削除されましたが、引き続きローブは除外されます。通常リスト serial はクリアされません。

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="entry-api-uo-clearignorelist-2以前の例外なしで検索を開始---スクリプト関数"></a>
#### 2。以前の例外なしで検索を開始 - スクリプト関数

**引数と実行の流れ：**

- 引数を指定しないと、両方のタイプの例外がスローされます。古い変数/配列はクリアされません。新しい FindType が結果を再生成します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearignorelist-3セット内容の置換---スクリプトクラス"></a>
#### 3。セット内容の置換 - スクリプトクラス

**引数と実行の流れ：**

- 古い並べ替えルールは新しいルールが追加される前に削除されました。ローブはすべて金色で、0x0044 のカラーリングのみです。個別のコマンド間で、別のスクリプトが中間状態を参照する場合があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearignorelist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearignorelist-uoclearignorelist--uoclearignorelist"></a>
#### `UO.ClearIgnoreList()` — `UO.ClearIgnoreList()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](JA-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](JA-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](JA-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<a name="entry-api-uo-clearignorelist-uoclearignorelistlist--uoclearignorelistany"></a>
#### `UO.ClearIgnoreList(list)` — `UO.ClearIgnoreList(Any)`

**引数:** `list` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](JA-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](JA-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](JA-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearinfowindow"></a>

[Українська](UO-Commands-04#entry-api-uo-clearinfowindow) · [Русский](RU-UO-Commands-04#entry-api-uo-clearinfowindow) · [English](EN-UO-Commands-03#entry-api-uo-clearinfowindow) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearinfowindow) · [Français](FR-UO-Commands-03#entry-api-uo-clearinfowindow) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearinfowindow) · [Español](ES-UO-Commands-03#entry-api-uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearinfowindow) · [日本語](JA-UO-Commands-04#entry-api-uo-clearinfowindow) · [한국어](KO-UO-Commands-03#entry-api-uo-clearinfowindow)

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow"></a>
## UO.ClearInfoWindow

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearinfowindow-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearInfoWindow();
```

クライアントのテキストウィンドウの行をクリアします。

<a name="entry-api-uo-clearinfowindow-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearinfowindow-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-clearinfowindow-動作"></a>
### 動作

- TextClear はバッファをクリアします。ウィンドウが開いている場合は、空のコンテンツでウィンドウを更新します。窓は必ずしも閉まるわけではありません。

<a name="entry-api-uo-clearinfowindow-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearinfowindow-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-1状態のクリア---直接スクリプト"></a>
#### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- クライアントのテキストウィンドウの行をクリアします。

```csharp
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-2セットアップ後にクリア---スクリプト機能"></a>
#### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- 以前に追加したテキスト ウィンドウの行をクリアします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="entry-api-uo-clearinfowindow-3再パージ---スクリプト-クラス"></a>
#### 3。再パージ - スクリプト クラス

**引数と実行の流れ：**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearinfowindow-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7b60ca5d159440b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](JA-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournal"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournal) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournal) · [English](EN-UO-Commands-03#entry-api-uo-clearjournal) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournal) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournal) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournal) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournal) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournal) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournal) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournal)

<a name="entry-api-uo-clearjournal-uoclearjournal"></a>
## UO.ClearJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearjournal-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearJournal();
```

共有ローカルログから行を削除します。

<a name="entry-api-uo-clearjournal-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearjournal-戻り値"></a>
### 戻り値

void - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

<a name="entry-api-uo-clearjournal-動作"></a>
### 動作

- 共有バッファはすべてのスクリプトで使用できます。削除された行はもう存在しません。他のスクリプトによって以前に保存されたスナップショットは残る場合がありますが、そのインデックスは -1 になります。
- テキスト フィルターを使用しない場合、システムを含むクラシック UO バッファー全体がクリアされます。ローカル ログ ファイルとサーバー メッセージは削除されません。

<a name="entry-api-uo-clearjournal-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearjournal-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearJournal");
UO.ClearJournal();
```

<a name="entry-api-uo-clearjournal-1選択したログ領域をクリア---直接スクリプト"></a>
#### 1。選択したログ領域をクリア - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。共有バッファのすべての行が削除されます。
- 最後の検索カウンタは 0 になります。 Print はクリア後に新しい行を追加できます。

```csharp
UO.ClearJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-clearjournal-2待機前にクリア---スクリプト関数"></a>
#### 2。待機前にクリア - スクリプト関数

**引数と実行の流れ：**

- クリアはタイムスタンプが保存される前に行われます。 1000 - ミリ秒単位の制限された待機時間。
- 通常、古いメッセージを除外するにはタイムスタンプで十分です。クリーンアップは他のスクリプトにも影響します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-clearjournal-3-選択したエントリをリセットにチェックを入れる---スクリプトクラス"></a>
#### 3。 「選択したエントリをリセット」にチェックを入れる - スクリプトクラス

**引数と実行の流れ：**

- 現在のスクリプトのインデックス =-1 をクリーンアップした後、バッファーの一部のみが削除された場合でも。
- テキスト変数には以前に読み取られたコピーが保存されており、GetFoundedText はすでにクリアされています。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var text = UO.Journal(0);
        UO.ClearJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournal-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearjournal-uoclearjournal--uoclearjournal"></a>
#### `UO.ClearJournal()` — `UO.ClearJournal()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-062ccd5908b91ff8).
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](JA-Runtime-Helpers-9#helper-9e196c36580c027b): `DeleteJournal()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournalignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournalignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournalignore) · [English](EN-UO-Commands-03#entry-api-uo-clearjournalignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournalignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournalignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournalignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournalignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournalignore) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournalignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournalignore)

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore"></a>
## UO.ClearJournalIgnore

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearjournalignore-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearJournalIgnore();
```

すべてのテキスト フィルター JournalManager を削除します。

<a name="entry-api-uo-clearjournalignore-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearjournalignore-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-clearjournalignore-動作"></a>
### 動作

- フィルターを削除しても、履歴は削除されず、AddChatUserIgnore 名前フィルターはキャンセルされません。

<a name="entry-api-uo-clearjournalignore-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearjournalignore-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearJournalIgnore");
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-1状態のクリア---直接スクリプト"></a>
#### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- すべてのテキスト フィルター JournalManager を削除します。

```csharp
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-2セットアップ後にクリア---スクリプト機能"></a>
#### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- 「You see」テキストが再度表示されるようにします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

<a name="entry-api-uo-clearjournalignore-3再パージ---スクリプト-クラス"></a>
#### 3。再パージ - スクリプト クラス

**引数と実行の流れ：**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearJournalIgnore();
        UO.ClearJournalIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournalignore-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore--uoclearjournalignore"></a>
#### `UO.ClearJournalIgnore()` — `UO.ClearJournalIgnore()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-1#helper-10fd624dfcfa2ea5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore`](JA-Runtime-Helpers-5#helper-51362c06d1211035): `bridge.ClearJournalIgnore()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearshoplist"></a>

<a name="entry-api-uo-clearshoplist-uo-clearshoplist"></a>
<a name="entry-api-uo-clearshoplist-uoclearshoplist"></a>
## UO.ClearShopList

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-clearshoplist)

[Українська](UO-Topic-shops-vendors#uo-clearshoplist) · [English](EN-UO-Topic-shops-vendors#uo-clearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-clearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-clearshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-clearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-clearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-clearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-clearshoplist)

<a name="entry-api-uo-clearshoplist-c-シグネチャ"></a>
### C# シグネチャ

```csharp
void UO.ClearShopList();
```

<a name="entry-api-uo-clearshoplist-用途"></a>
### 用途

この所有者の購入／売却ルールを空にして両方の自動処理を無効にします。リスト定義と戦利品ルールは残し、送信済みサーバー要求は取り消しません。

<a name="entry-api-uo-clearshoplist-パラメーター"></a>
### パラメーター

パラメーターはありません。

<a name="entry-api-uo-clearshoplist-戻り値"></a>
### 戻り値

`void`. 読み取りは状態を取得するだけです。設定は後続の該当操作に適用され、サーバーでの成功を保証しません。

<a name="entry-api-uo-clearshoplist-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-clearshoplist-実際の動作"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-clearshoplist-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.AutoBuyEnabled());
UO.Print("Sell enabled: " + UO.AutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

<a name="entry-api-uo-clearshoplist-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,ClearShopList
```

[購入と売却：ルールの所有者と商人の提示](JA-Shop-Lists)


<a name="entry-api-uo-clearsystemjournal"></a>

[Українська](UO-Commands-04#entry-api-uo-clearsystemjournal) · [Русский](RU-UO-Commands-04#entry-api-uo-clearsystemjournal) · [English](EN-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Français](FR-UO-Commands-04#entry-api-uo-clearsystemjournal) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Español](ES-UO-Commands-03#entry-api-uo-clearsystemjournal) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearsystemjournal) · [日本語](JA-UO-Commands-04#entry-api-uo-clearsystemjournal) · [한국어](KO-UO-Commands-04#entry-api-uo-clearsystemjournal)

<a name="entry-api-uo-clearsystemjournal-uoclearsystemjournal"></a>
## UO.ClearSystemJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearsystemjournal-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearSystemJournal();
```

著者名 System の行を削除します。

<a name="entry-api-uo-clearsystemjournal-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearsystemjournal-戻り値"></a>
### 戻り値

void - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

<a name="entry-api-uo-clearsystemjournal-動作"></a>
### 動作

- 共有バッファはすべてのスクリプトで使用できます。削除された行はもう存在しません。他のスクリプトによって以前に保存されたスナップショットは残る場合がありますが、そのインデックスは -1 になります。
- システムは作成者の名前で認識され、大文字と小文字は区別されません。これは、ClassicUO の一般的なジャーナル フィルターです。

<a name="entry-api-uo-clearsystemjournal-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearsystemjournal-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearSystemJournal");
UO.ClearSystemJournal();
```

<a name="entry-api-uo-clearsystemjournal-1選択したログ領域をクリア---直接スクリプト"></a>
#### 1。選択したログ領域をクリア - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。 System 行のみが削除されます。
- 最後の検索カウンタは 0 になります。 Print はクリア後に新しい行を追加できます。

```csharp
UO.ClearSystemJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-clearsystemjournal-2待機前にクリア---スクリプト関数"></a>
#### 2。待機前にクリア - スクリプト関数

**引数と実行の流れ：**

- クリアはタイムスタンプが保存される前に行われます。 1000 - ミリ秒単位の制限された待機時間。
- 通常、古いメッセージを除外するにはタイムスタンプで十分です。クリーンアップは他のスクリプトにも影響します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearSystemJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-clearsystemjournal-3-選択したエントリをリセットにチェックを入れる---スクリプトクラス"></a>
#### 3。 「選択したエントリをリセット」にチェックを入れる - スクリプトクラス

**引数と実行の流れ：**

- 現在のスクリプトのインデックス =-1 をクリーンアップした後、バッファーの一部のみが削除された場合でも。
- テキスト変数には以前に読み取られたコピーが保存されており、GetFoundedText はすでにクリアされています。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var text = UO.Journal(0);
        UO.ClearSystemJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearsystemjournal-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearsystemjournal-uoclearsystemjournal--uoclearsystemjournal"></a>
#### `UO.ClearSystemJournal()` — `UO.ClearSystemJournal()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-edcc14212f74c013).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`](JA-Runtime-Helpers-A#helper-a39e54070f27000e): `bridge.DeleteSystemJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](JA-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearuserstatics"></a>

[Українська](UO-Commands-04#entry-api-uo-clearuserstatics) · [Русский](RU-UO-Commands-04#entry-api-uo-clearuserstatics) · [English](EN-UO-Commands-03#entry-api-uo-clearuserstatics) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearuserstatics) · [Français](FR-UO-Commands-04#entry-api-uo-clearuserstatics) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearuserstatics) · [Español](ES-UO-Commands-03#entry-api-uo-clearuserstatics) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearuserstatics) · [日本語](JA-UO-Commands-04#entry-api-uo-clearuserstatics) · [한국어](KO-UO-Commands-04#entry-api-uo-clearuserstatics)

<a name="entry-api-uo-clearuserstatics-uoclearuserstatics"></a>
## UO.ClearUserStatics

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clearuserstatics-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearUserStatics();
```

すべてのユーザー静的ランタイム エントリとローカル静的マネージャー オブジェクトを削除します。

<a name="entry-api-uo-clearuserstatics-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clearuserstatics-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-clearuserstatics-動作"></a>
### 動作

- 状態。UserStatics およびマネージャー オブジェクトはクリアされます。アップロードされたマップ ファイルと実サーバーのアイテムは削除されません。

<a name="entry-api-uo-clearuserstatics-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clearuserstatics-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearUserStatics");
UO.ClearUserStatics();
```

<a name="entry-api-uo-clearuserstatics-1状態のクリア---直接スクリプト"></a>
#### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- すべてのユーザー静的ランタイム エントリとローカル静的マネージャー オブジェクトを削除します。

```csharp
UO.ClearUserStatics();
```

<a name="entry-api-uo-clearuserstatics-2セットアップ後にクリア---スクリプト機能"></a>
#### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- 現在のセルにローカル静的静的を追加し、すべてのカスタム静的静的を削除します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

<a name="entry-api-uo-clearuserstatics-3再パージ---スクリプト-クラス"></a>
#### 3。再パージ - スクリプト クラス

**引数と実行の流れ：**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearuserstatics-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clearuserstatics-uoclearuserstatics--uoclearuserstatics"></a>
#### `UO.ClearUserStatics()` — `UO.ClearUserStatics()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5cd902a7b12af474).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics`](JA-Runtime-Helpers-2#helper-2d31e6881aa2ee90): `bridge.ClearUserStatics()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-click"></a>

[Українська](UO-Commands-04#entry-api-uo-click) · [Русский](RU-UO-Commands-04#entry-api-uo-click) · [English](EN-UO-Commands-03#entry-api-uo-click) · [Deutsch](DE-UO-Commands-04#entry-api-uo-click) · [Français](FR-UO-Commands-04#entry-api-uo-click) · [Italiano](IT-UO-Commands-04#entry-api-uo-click) · [Español](ES-UO-Commands-04#entry-api-uo-click) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-click) · [日本語](JA-UO-Commands-04#entry-api-uo-click) · [한국어](KO-UO-Commands-04#entry-api-uo-click)

<a name="entry-api-uo-click-uoclick"></a>
## UO.Click

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-click-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Click(object? name);
```

GameActions.SingleClick 経由でオブジェクトのシングルクリックを送信します。

<a name="entry-api-uo-click-引数"></a>
### 引数

- `name` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

<a name="entry-api-uo-click-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-click-動作"></a>
### 動作

- Click は、ObjectChecked を介してリンクを解決します。 ClickOnObject はまず serial に Arg を使用し、Click(int) を呼び出します。これはアイテムの署名/情報のリクエストであり、DoubleClick またはアイテムの使用ではありません。サーバーの応答は非同期で届きます。

<a name="entry-api-uo-click-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-click-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="entry-api-uo-click-1キャラクターをクリック---直接スクリプト"></a>
#### 1。キャラクターをクリック - 直接スクリプト

**引数と実行の流れ：**

- シングルクリックがselfに送信されます。

```csharp
UO.Click("self");
```

<a name="entry-api-uo-click-2最後のターゲットをクリック---スクリプト関数"></a>
#### 2。最後のターゲットをクリック - スクリプト関数

**引数と実行の流れ：**

- 送信する前に、ターゲットがローカルに存在するかどうかがチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-click-3バックパック---スクリプト-クラスをクリックします"></a>
#### 3。バックパック - スクリプト クラスをクリックします。

**引数と実行の流れ：**

- バックパックをシングルクリックしても、ダブルクリックのように開きません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-click-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-click-uoclickname--uoclickany"></a>
#### `UO.Click(name)` — `UO.Click(Any)`

**引数:** `name` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](JA-Runtime-Helpers-4#helper-49dc839cfccb5dba).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](JA-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](JA-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clickonobject"></a>

[Українська](UO-Commands-04#entry-api-uo-clickonobject) · [Русский](RU-UO-Commands-04#entry-api-uo-clickonobject) · [English](EN-UO-Commands-03#entry-api-uo-clickonobject) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clickonobject) · [Français](FR-UO-Commands-04#entry-api-uo-clickonobject) · [Italiano](IT-UO-Commands-04#entry-api-uo-clickonobject) · [Español](ES-UO-Commands-04#entry-api-uo-clickonobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clickonobject) · [日本語](JA-UO-Commands-04#entry-api-uo-clickonobject) · [한국어](KO-UO-Commands-04#entry-api-uo-clickonobject)

<a name="entry-api-uo-clickonobject-uoclickonobject"></a>
## UO.ClickOnObject

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clickonobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClickOnObject(object? objID);
```

GameActions.SingleClick 経由でオブジェクトのシングルクリックを送信します。

<a name="entry-api-uo-clickonobject-引数"></a>
### 引数

- `objID` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

<a name="entry-api-uo-clickonobject-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-clickonobject-動作"></a>
### 動作

- Click は、ObjectChecked を介してリンクを解決します。 ClickOnObject はまず serial に Arg を使用し、Click(int) を呼び出します。これはアイテムの署名/情報のリクエストであり、DoubleClick またはアイテムの使用ではありません。サーバーの応答は非同期で届きます。

<a name="entry-api-uo-clickonobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clickonobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-1キャラクターをクリック---直接スクリプト"></a>
#### 1。キャラクターをクリック - 直接スクリプト

**引数と実行の流れ：**

- シングルクリックがselfに送信されます。

```csharp
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-2最後のターゲットをクリック---スクリプト関数"></a>
#### 2。最後のターゲットをクリック - スクリプト関数

**引数と実行の流れ：**

- 送信する前に、ターゲットがローカルに存在するかどうかがチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clickonobject-3バックパック---スクリプト-クラスをクリックします"></a>
#### 3。バックパック - スクリプト クラスをクリックします。

**引数と実行の流れ：**

- バックパックをシングルクリックしても、ダブルクリックのように開きません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clickonobject-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clickonobject-uoclickonobjectobjid--uoclickonobjectany"></a>
#### `UO.ClickOnObject(objID)` — `UO.ClickOnObject(Any)`

**引数:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e06e1aab57c89ed6).
- [`InjectionScript.Runtime.InjectionApiUO.Click`](JA-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienthide"></a>

[Українська](UO-Commands-04#entry-api-uo-clienthide) · [Русский](RU-UO-Commands-04#entry-api-uo-clienthide) · [English](EN-UO-Commands-03#entry-api-uo-clienthide) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienthide) · [Français](FR-UO-Commands-04#entry-api-uo-clienthide) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienthide) · [Español](ES-UO-Commands-04#entry-api-uo-clienthide) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienthide) · [日本語](JA-UO-Commands-04#entry-api-uo-clienthide) · [한국어](KO-UO-Commands-04#entry-api-uo-clienthide)

<a name="entry-api-uo-clienthide-uoclienthide"></a>
## UO.ClientHide

Hide は読み込み済みの物件をローカルで隠し、Hiding スキルは使いません。Resend/Resync はこの状態を解除し、元の描画状態を戻します。繰り返し Hide した場合も同じです。物件情報やサーバーの Hidden フラグは変わりません。


[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clienthide-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ClientHide(object? objID);
```

serial のロード済みアイテムまたはその他のキャラクター (コンテナ、ペーパードール、装備アイテムなど) を ClassicUO 表示のみで非表示にします。

<a name="entry-api-uo-clienthide-引数"></a>
### 引数

- `objID` — ロードされた特定のオブジェクトのシリアル: int または 16 進数/10 進数の文字列。これはgraphic/typeではありません。保存名にはGetSerial(名前)を使用します。パラメータは必須です。光景は現れない。

<a name="entry-api-uo-clienthide-戻り値"></a>
### 戻り値

ブリッジコマンド送信後、int 1。履歴結果はオブジェクトの存在を確認しません。不明な serial または self であってもブリッジは失敗を出力し、ランタイムは 1 を返します。この値を、非表示が成功するかどうかのテストとして使用しないでください。互換性メタデータには object? が表示されます。

<a name="entry-api-uo-clienthide-動作"></a>
### 動作

- 引数は 1 つだけ必要です。マウスで選択するには、UO.Hide() を使用します。
- Hide(serial) ​​は、読み込まれた既知のオブジェクトに対して即座に動作します。 graphic/type ではなく、特定のスタック/アイテムの serial を渡します。選択したスタックは、量に関係なく完全に非表示になります。
- アイテムはコンテナ内に残ります。数量、所有者、内容、サーバーの状態は変わりません。 FindType/GetContent はまだ見つけることができます。非表示は、検索フィルター、引き継ぎ、削除、非表示スキル、またはサーバー側の非表示ではありません。
- 通常のコンテナ、取引ウィンドウ、および戦利品グリッドは、非表示のアイテムを描画せず、そのアイテムのクリック/ドラッグを受け入れません。このフラグは、ロードされた同じオブジェクトの使用中にウィンドウが再構築されて再度開かれた場合にも保持されます。
- 装備したアイテムはペーパードール、小さなスロット、キャラクター画像から消えます。装備されたままになります。サーバー上のレイヤー、アーマー、状態は変わりません。隠されたローブが下着と重ならなくなりました。マネージャー内のキャラクター画像は同じフラグを使用して更新されます。実際の機器のリストは引き続き利用可能です。
- Hide は自分のキャラクター、土地、スタティックを隠しません。存在しないserialがメッセージを発します。バッグ自体を非表示にしても、すでに開いている内容ウィンドウは閉じられません。また、含まれている各アイテムが自動的に非表示になることもありません。
- 現在の API には個別の再表示コマンドはありません。非表示は、ロードされたオブジェクト インスタンスに属します。クライアント ワールドからオブジェクト インスタンスを削除し、再ロードすると (たとえば、再接続するとき)、フラグがリセットされます。チェストを閉じたり開いたりするだけでは、アイテムの返品が保証されません。

<a name="entry-api-uo-clienthide-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clienthide-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienthide-1既知の-id---直接スクリプトによる項目の非表示"></a>
#### 1。既知の ID - 直接スクリプトによる項目の非表示

**引数と実行の流れ：**

- ObjID は特定のアイテムであり、その type ではありません。ディスプレイから消え、コンテナ内に残ります。

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-2見つかったスタックを非表示にする---スクリプト関数"></a>
#### 2。見つかったスタックを非表示にする - スクリプト関数

**引数と実行の流れ：**

- FindType は、backpack 内の任意の色の graphic 0x0EED を検索します。返された serial は ClientHide に送信されます。スタック全体が完全に非表示になります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-3名前付きオブジェクトの使用---スクリプト-クラス"></a>
#### 3。名前付きオブジェクトの使用 - スクリプト クラス

**引数と実行の流れ：**

- GetSerial は、以前に保存された装飾名を解決します。アイテムは、コンテナを開けるなど、最初にロードする必要があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienthide-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7c38c5d10758ead5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](JA-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientinfo"></a>

[Українська](UO-Commands-04#entry-api-uo-clientinfo) · [Русский](RU-UO-Commands-04#entry-api-uo-clientinfo) · [English](EN-UO-Commands-03#entry-api-uo-clientinfo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientinfo) · [Français](FR-UO-Commands-04#entry-api-uo-clientinfo) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientinfo) · [Español](ES-UO-Commands-04#entry-api-uo-clientinfo) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientinfo) · [日本語](JA-UO-Commands-04#entry-api-uo-clientinfo) · [한국어](KO-UO-Commands-04#entry-api-uo-clientinfo)

<a name="entry-api-uo-clientinfo-uoclientinfo"></a>
## UO.ClientInfo

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clientinfo-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ClientInfo();
```

実行中のクライアントに関する簡単な情報を読み取ります。

<a name="entry-api-uo-clientinfo-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clientinfo-戻り値"></a>
### 戻り値

3 つの string の配列: [0] - 製品名、[1] - 実行中のクライアントのバージョン、[2] - クライアント ディレクトリ。インデックスは 0 で始まります。これは文字列 JSON ではなく、辞書でもありません。

<a name="entry-api-uo-clientinfo-動作"></a>
### 動作

- データはRuntimeProductName、RuntimeProductVersion、ClientPathから読み取られます。このコマンドは何も変更せず、サーバーに何も送信しません。
- 一般的なヘルパー関数でインデックスを作成する前に、ArrayLength を使用します。クライアント情報をキャラクター統計やサーバーのバージョンと混同しないでください。
- 現在の ClassicUO クライアントに関する情報を読み取ります。

<a name="entry-api-uo-clientinfo-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clientinfo-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clientinfo-1-3-つのフィールドすべてを読み取ります---直接スクリプト"></a>
#### 1。 3 つのフィールドすべてを読み取ります - 直接スクリプト

**引数と実行の流れ：**

- 0 - 製品、1 - バージョン、2 - カタログ。バージョン値は起動時に取得されます。この例では修正されていません。

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="entry-api-uo-clientinfo-2配列のループ---スクリプト関数"></a>
#### 2。配列のループ - スクリプト関数

**引数と実行の流れ：**

- ArrayLength はフィールドの数を返します。最後の有効なインデックスは、長さから 1 を引いたものと等しくなります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientinfo-3完全なクライアント署名取得関数---スクリプト-クラス"></a>
#### 3。完全なクライアント署名取得関数 - スクリプト クラス

**引数と実行の流れ：**

- ClientCaption はタイトルとバージョンの文字列を返します。元の配列は変更されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientinfo-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clientinfo-uoclientinfo--uoclientinfo"></a>
#### `UO.ClientInfo()` — `UO.ClientInfo()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Array`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f163501b231ae31c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](JA-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](JA-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](JA-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientmarkchar"></a>

[Українська](UO-Commands-04#entry-api-uo-clientmarkchar) · [Русский](RU-UO-Commands-04#entry-api-uo-clientmarkchar) · [English](EN-UO-Commands-03#entry-api-uo-clientmarkchar) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientmarkchar) · [Français](FR-UO-Commands-04#entry-api-uo-clientmarkchar) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientmarkchar) · [Español](ES-UO-Commands-04#entry-api-uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientmarkchar) · [日本語](JA-UO-Commands-04#entry-api-uo-clientmarkchar) · [한국어](KO-UO-Commands-04#entry-api-uo-clientmarkchar)

<a name="entry-api-uo-clientmarkchar-uoclientmarkchar"></a>
## UO.ClientMarkChar

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clientmarkchar-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

クライアントラベル LastTarget および/または LastAttack を更新します。

<a name="entry-api-uo-clientmarkchar-引数"></a>
### 引数

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 - 両方。他の値ではエラーが出力されます。
- `id` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

<a name="entry-api-uo-clientmarkchar-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-clientmarkchar-動作"></a>
### 動作

- ClientMarkChar は、攻撃を送信したりサーバーターゲットに応答したりせずに、保存されたターゲットを変更します。後続のコマンドでは、新しいラベルを使用できます。

<a name="entry-api-uo-clientmarkchar-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clientmarkchar-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="entry-api-uo-clientmarkchar-1-lasttarget-を更新---直接スクリプト"></a>
#### 1。 LastTarget を更新 - 直接スクリプト

**引数と実行の流れ：**

- 保存した対象が自分のキャラクターとなります。

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="entry-api-uo-clientmarkchar-2両方のラベルを更新---スクリプト関数"></a>
#### 2。両方のラベルを更新 - スクリプト関数

**引数と実行の流れ：**

- 後者のターゲットは両方のクライアント タグに使用されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientmarkchar-3不正なアクション---スクリプト-クラス"></a>
#### 3。不正なアクション - スクリプト クラス

**引数と実行の流れ：**

- ゼロはアクション セットの一部ではないため、エラー メッセージが表示されます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientmarkchar-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**引数:** `actionIndex` (Any), `id` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](JA-Runtime-Helpers-C#helper-c93867236dc9ea37).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](JA-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientpath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientpath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientpath) · [English](EN-UO-Commands-03#entry-api-uo-clientpath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientpath) · [Français](FR-UO-Commands-04#entry-api-uo-clientpath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientpath) · [Español](ES-UO-Commands-04#entry-api-uo-clientpath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientpath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientpath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientpath)

<a name="entry-api-uo-clientpath-uoclientpath"></a>
## UO.ClientPath

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clientpath-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.ClientPath();
```

クライアントのインストール/実行可能ディレクトリを返します。

<a name="entry-api-uo-clientpath-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clientpath-戻り値"></a>
### 戻り値

string — ディレクトリへのパス。 bool、配列、そしてID​​ ではありません。空のパスは、値が使用できないことを意味します。これをデフォルトの現在の作業フォルダーとして使用しないでください。

<a name="entry-api-uo-clientpath-動作"></a>
### 動作

- CUOEnviroment.ExecutablePath を読み取ります。これは、運転ルート、ウェイポイントのリスト、スクリプト フォルダー、またはゲーム データへのパスではありません。
- このコマンドはパスを読み取るだけで、何も開いたり、作成したり、保存したりしません。末尾の区切り文字は想定されるべきではありません。ヘルパーの例では、必要に応じてそれを追加します。
- 名前はゲーム/クライアント名 API で、UO と綴られます。 ClientPath はクライアント ディレクトリを返し、ClientProfilePath はアクティブなプロファイル ディレクトリを返します。

<a name="entry-api-uo-clientpath-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clientpath-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientpath-1読み取りパス---直接スクリプト"></a>
#### 1。読み取りパス - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。フォルダー - 文字列;空の値は個別に処理されます。

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-2クライアントフォルダーとプロファイルフォルダーの比較---スクリプト関数"></a>
#### 2。クライアントフォルダーとプロファイルフォルダーの比較 - スクリプト関数

**引数と実行の流れ：**

- これらのフォルダーにはさまざまな目的があります。スクリプトは、構成やプロファイルを変更せずに両方の行を出力します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-3ファイルへのパスを構築するための完全な関数---スクリプト-クラス"></a>
#### 3。ファイルへのパスを構築するための完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- ChildPath は全体が表示されます。フォルダーは結果のディレクトリ、リーフはファイル名です。これは指定された名前の文字列連結であり、ユニバーサル パス ノーマライザーではありません。
- ファイルは作成も読み取りもされません。まず、結果の文字列を確認できます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientpath-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-cd6115196f08b7e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](JA-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprint"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprint) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprint) · [English](EN-UO-Commands-03#entry-api-uo-clientprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprint) · [Français](FR-UO-Commands-04#entry-api-uo-clientprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprint) · [Español](ES-UO-Commands-04#entry-api-uo-clientprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprint) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprint) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprint)

<a name="entry-api-uo-clientprint-uoclientprint"></a>
## UO.ClientPrint

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clientprint-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClientPrint(object? text);
```

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。

<a name="entry-api-uo-clientprint-引数"></a>
### 引数

<a name="entry-api-uo-clientprint-戻り値"></a>
### 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

<a name="entry-api-uo-clientprint-動作"></a>
### 動作

- メッセージはゲーム ウィンドウの左下の領域とローカル ログに保存されます。コピーは出力 IDE で利用できます。マネージャーの一般ログで、スクリプト メッセージ フィルターを有効にします。エントリはゲーム ウィンドウなしで利用できます。サーバー システムのメッセージ フィルターは、そのようなレコードを選択しません。ネットワーク音声パケットは送信されません。頭上の碑文にはUO.CharPrintがあります。
- `UO.Print` は、ゲーム メッセージ ログに新しいエントリを追加します。まず、目的の検索文字列/結果を読み取るか保存し、次に診断メッセージを記録します。高速ループでは、反復ごとではなく、変更が発生したときにメッセージを記録します。
- このスクリプト ランタイムのシステム メッセージの色が使用されます。最初は 0x0440、変更された場合は UO.ConColor です。これはローカル エントリです。コマンド名はサーバーへの送信を意味するものではありません。
- [UO.Print](JA-UO-Commands-22#entry-api-uo-print) · [UO.CharPrint](JA-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](JA-UO-Commands-23#entry-api-uo-say) · [UO.ConColor](JA-UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-clientprint-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clientprint-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文で、戻り値はありません（`void`）。メッセージ本文は呼び出しに直接記載されています。

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="entry-api-uo-clientprint-1簡単なレポート---直接スクリプト"></a>
#### 1。簡単なレポート - 直接スクリプト

**引数と実行の流れ：**

- 処理済み=12 — すでに処理されたアイテムのデモ番号。 Convert.ToString はそれを文字列に変換します。この例では数値のみが報告されます。オブジェクト自体は転送されません。

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-clientprint-2過負荷警告---スクリプト関数"></a>
#### 2。過負荷警告 - スクリプト関数

**引数と実行の流れ：**

- キャラクターの体重と最大値を読み取ります。ゼロまたは不明な最大値は過負荷とみなされません。重み >= 最大の場合、1 行が印刷され、メインが終了します。アイテムは捨てられません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprint-3重みの変更のみをレポート---スクリプト-クラス"></a>
#### 3。重みの変更のみをレポート - スクリプト クラス

**引数と実行の流れ：**

- Main は重みを記憶し、1000 ミリ秒待機して、完全に宣言された ReportWeight を呼び出します。アシスタントは、重量が変更された場合にのみ印刷し、次のチェックのために新しい重量を返します。それ自体は無限ループを作成しません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprint-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**引数:** `text` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-fb3378221a657d3f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprintex"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprintex) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprintex) · [English](EN-UO-Commands-03#entry-api-uo-clientprintex) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprintex) · [Français](FR-UO-Commands-04#entry-api-uo-clientprintex) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprintex) · [Español](ES-UO-Commands-04#entry-api-uo-clientprintex) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprintex) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprintex) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprintex)

<a name="entry-api-uo-clientprintex-uoclientprintex"></a>
## UO.ClientPrintEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clientprintex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

ロードされたオブジェクトの上にあなただけに見える碑文を作成します。たとえば、選択したターゲットのマークやキャラクターの上の警告などです。これはキャラクターのスピーチやゲーム ウィンドウの下部に表示されるメッセージではありません。

<a name="entry-api-uo-clientprintex-引数"></a>
### 引数

- `senderID` はオブジェクトのシリアル番号であり、graphic/type や座標ではありません。 3 引数形式の UO.CharPrint は、self、lasttarget、および格納されたオブジェクト名も理解します。 UO.ClientPrintEx の SenderID には、UO.Hex2Int(UO.GetSerial("self") などの番号を使用します。文字列エイリアスはそこでオブジェクトとして解決されません。
- `color` は RGB ではなく、UO hue です。数値の最下位 16 ビットが取得されます。 0x0044 は一例です。 -1は「任意の色」という意味ではなく、0xFFFFになります。カラーConColorはここでは使用されていません。
- `font` — ポイント サイズや Windows フォント名ではなく、フォント番号 UO。番号は 0..255 の範囲に制限されます。特定のフォントが利用できるかどうかは、ゲーム ファイルによって異なります。例では、3 が通常のフォント番号です。

<a name="entry-api-uo-clientprintex-戻り値"></a>
### 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

<a name="entry-api-uo-clientprintex-動作"></a>
### 動作

- オブジェクトはロードされたワールドに存在する必要があり、削除されてはなりません。空のテキストや欠落しているターゲットは描画されません。このコマンドはサーバーからオブジェクトをダウンロードしません。サーバーと他のプレイヤーはこのメッセージを受け取りません。ゲーム ウィンドウがなければ、碑文は世界中で見ることができません。これはマネージャーの syslog に代わるものではありません。
- UO.CharPrint(color, msg) は自分のキャラクターを選択します。 UO.CharPrint(id, color, msg) は指定されたオブジェクトを選択します。どちらの形式でもフォント 3 が使用されます。 UO.ClientPrintEx には、SenderID、Color、Font、Text の順で 4 つの引数すべてが必要です。
- フォント番号は UO であり、ポイント サイズや Windows フォント名ではありません。番号は 0..255 の範囲に制限されます。特定のフォントが利用できるかどうかは、ゲーム ファイルによって異なります。例では、3 が通常のフォント番号です。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。
- [UO.Print](JA-UO-Commands-22#entry-api-uo-print) · [UO.CharPrint](JA-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](JA-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](JA-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-clientprintex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clientprintex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-1-uoclientprintex---1---直接スクリプト"></a>
#### 1。 UO.ClientPrintEx - 1 - 直接スクリプト

**引数と実行の流れ：**

- 最初の形式 CharPrint は、その文字の上に Ready を配置します。 ClientPrintEx は、UO.Hex2Int(UO.GetSerial("self") 経由でserial) を受け取り、フォントを明示的に 3 に渡します。碑文にはゲームモードは含まれていません。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-2-uoclientprintex--2--スクリプト関数"></a>
#### 2。 UO.ClientPrintEx — 2 — スクリプト関数

**引数と実行の流れ：**

- ターゲット — 最後のターゲットの serial。この例では、ゼロはタグ付けする人がいないことを意味します。選択されたターゲット - ローカル シグネチャのみ: ターゲットは攻撃されず、アクティブ サーバー ターゲットは満たされません。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprintex-3-uoclientprintex---3---シナリオクラス"></a>
#### 3。 UO.ClientPrintEx - 3 - シナリオクラス

**引数と実行の流れ：**

- ShowWeightWarning の全文を以下に宣言します。彼女はその重さを既知の正の制限と比較し、過負荷になった場合にのみキャラクターを上書きします。何も捨てません。 Convert.ToString は重みをテキストに変換します。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprintex-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**引数:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-70cefee220f133ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](JA-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprofilepath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprofilepath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprofilepath) · [English](EN-UO-Commands-04#entry-api-uo-clientprofilepath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprofilepath) · [Français](FR-UO-Commands-04#entry-api-uo-clientprofilepath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprofilepath) · [Español](ES-UO-Commands-04#entry-api-uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprofilepath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprofilepath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprofilepath)

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath"></a>
## UO.ClientProfilePath

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clientprofilepath-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.ClientProfilePath();
```

現在のクライアント プロファイル ディレクトリを返します。

<a name="entry-api-uo-clientprofilepath-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clientprofilepath-戻り値"></a>
### 戻り値

string — ディレクトリへのパス。 bool、配列、そしてID​​ ではありません。空のパスは、値が使用できないことを意味します。これをデフォルトの現在の作業フォルダーとして使用しないでください。

<a name="entry-api-uo-clientprofilepath-動作"></a>
### 動作

- ProfileManager.ProfilePath を読み取ります。プロファイルがまだ選択されていない場合は、空の文字列が返されます。通話自体はプロファイルを作成せず、設定も転送しません。
- このコマンドはパスを読み取るだけで、何も開いたり、作成したり、保存したりしません。末尾の区切り文字は想定されるべきではありません。ヘルパーの例では、必要に応じてそれを追加します。
- 名前はゲーム/クライアント名 API で、UO と綴られます。 ClientPath はクライアント ディレクトリを返し、ClientProfilePath はアクティブなプロファイル ディレクトリを返します。

<a name="entry-api-uo-clientprofilepath-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clientprofilepath-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientprofilepath-1読み取りパス---直接スクリプト"></a>
#### 1。読み取りパス - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。フォルダー - 文字列;空の値は個別に処理されます。

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-2クライアントフォルダーとプロファイルフォルダーの比較---スクリプト関数"></a>
#### 2。クライアントフォルダーとプロファイルフォルダーの比較 - スクリプト関数

**引数と実行の流れ：**

- これらのフォルダーにはさまざまな目的があります。スクリプトは、構成やプロファイルを変更せずに両方の行を出力します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-3ファイルへのパスを構築するための完全な関数---スクリプト-クラス"></a>
#### 3。ファイルへのパスを構築するための完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- ChildPath は全体が表示されます。フォルダーは結果のディレクトリ、リーフはファイル名です。これは指定された名前の文字列連結であり、ユニバーサル パス ノーマライザーではありません。
- ファイルは作成も読み取りもされません。まず、結果の文字列を確認できます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprofilepath-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a7ddadfc918f28b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](JA-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientrequestobjecttarget"></a>

[Українська](UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequestobjecttarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequestobjecttarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequestobjecttarget)

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget"></a>
## UO.ClientRequestObjectTarget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clientrequestobjecttarget-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClientRequestObjectTarget();
```

アイテムまたはキャラクターを手動で選択するためのローカル十字線を開きます。

<a name="entry-api-uo-clientrequestobjecttarget-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clientrequestobjecttarget-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false、serial、またはtypeとしては使用しないでください。メタデータ object?互換性のあるフォームの場合、実際の結果 void は変わりません。

<a name="entry-api-uo-clientrequestobjecttarget-動作"></a>
### 動作

- このランタイムの以前の結果はリセットされます。コマンドはクリックを待たずにすぐに戻ります。
- 結果は、WaitForClientTargetResponse または ClientTargetResponsePresent の後に ClientTargetResponse が読み取られます。
- 実行中のプロシージャを停止すると、そのプロシージャに属するスコープが最も近いフレームから削除されます。別のリクエストがすでにカーソルを置き換えている場合、それをキャンセルしても影響を受けません。
- 1 つのクライアント インターフェイスの十字線を 2 つの独立した手動選択に同時に使用することはできません。前のリクエストが処理されるまで、新しいリクエストを開始しないでください。

<a name="entry-api-uo-clientrequestobjecttarget-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clientrequestobjecttarget-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClientRequestObjectTarget");
UO.ClientRequestObjectTarget();
```

<a name="entry-api-uo-clientrequestobjecttarget-1アイテムまたはキャラクターを選択---直接スクリプト"></a>
#### 1。アイテムまたはキャラクターを選択 - 直接スクリプト

**引数と実行の流れ：**

- 5000 — ミリ秒単位の待機タイムアウトをクリックします。新しいクエリは前の結果をリセットします。
- 5 つのフィールドの配列は、選択されたオブジェクトを示します。結果[0]はtypeではなく、serialです。

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequestobjecttarget-2キャンセルは応答ですがオブジェクトではありません---スクリプト関数"></a>
#### 2。キャンセルは応答ですが、オブジェクトではありません - スクリプト関数

**引数と実行の流れ：**

- CancelTarget はローカル選択をキャンセルします。コールバックは空の結果を返します。
- ClientTargetResponsePresent は 1 を与えますが、配列の長さは 0 です。長さを確認せずに result[0] にアクセスしないでください。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequestobjecttarget-3オブジェクトを選択して名前付き参照を保存---スクリプト-クラス"></a>
#### 3。オブジェクトを選択して名前付き参照を保存 - スクリプト クラス

**引数と実行の流れ：**

- 応答には 5 つのフィールドが含まれます。 serial は結果 [0] にあります。タイムアウトやキャンセルでは、使用可能な serial は生成されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequestobjecttarget-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget--uoclientrequestobjecttarget"></a>
#### `UO.ClientRequestObjectTarget()` — `UO.ClientRequestObjectTarget()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-80310dd9ab0dcfee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](JA-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientrequesttiletarget"></a>

[Українська](UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequesttiletarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequesttiletarget)

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clientrequesttiletarget-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClientRequestTileTarget();
```

ポイント/タイルまたはオブジェクトを手動で選択するためのローカル十字線を開きます。

<a name="entry-api-uo-clientrequesttiletarget-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clientrequesttiletarget-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false、serial、またはtypeとしては使用しないでください。メタデータ object?互換性のあるフォームの場合、実際の結果 void は変わりません。

<a name="entry-api-uo-clientrequesttiletarget-動作"></a>
### 動作

- このランタイムの以前の結果はリセットされます。コマンドはクリックを待たずにすぐに戻ります。
- 結果は、WaitForClientTargetResponse または ClientTargetResponsePresent の後に ClientTargetResponse が読み取られます。
- 実行中のプロシージャを停止すると、そのプロシージャに属するスコープが最も近いフレームから削除されます。別のリクエストがすでにカーソルを置き換えている場合、それをキャンセルしても影響を受けません。
- 1 つのクライアント インターフェイスの十字線を 2 つの独立した手動選択に同時に使用することはできません。前のリクエストが処理されるまで、新しいリクエストを開始しないでください。

<a name="entry-api-uo-clientrequesttiletarget-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clientrequesttiletarget-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="entry-api-uo-clientrequesttiletarget-1選択したタイルの座標を読み取る---直接スクリプト"></a>
#### 1。選択したタイルの座標を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 結果[1] - graphic、結果[2]/[3]/[4] - X/Y/Z。ワールド タイル serial の結果 [0] は 0 と同等です。
- タイプ、座標、および serial は別のフィールドです。この配列には静的なレイヤー インデックスがありません。

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequesttiletarget-2選択したセルの座標を保存---スクリプト関数"></a>
#### 2。選択したセルの座標を保存 - スクリプト関数

**引数と実行の流れ：**

- セルの場合、X/Y/Z はフィールド 2/3/4 にあります。グローバルには文字列が格納されます。 graphic と serial はここでは座標を置き換えません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

<a name="entry-api-uo-clientrequesttiletarget-3ローカルセルの選択を中止する---スクリプトクラス"></a>
#### 3。ローカルセルの選択を中止する - スクリプトクラス

**引数と実行の流れ：**

- CancelTarget はローカル カーソルをオーバーライドします。キャンセル後のコールバックの存在は、選択が成功したことを意味するものではありません。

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequesttiletarget-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget--uoclientrequesttiletarget"></a>
#### `UO.ClientRequestTileTarget()` — `UO.ClientRequestTileTarget()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-d4ab0f2e13bebcc3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](JA-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponse"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponse) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponse) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienttargetresponse) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponse) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponse)

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse"></a>
## UO.ClientTargetResponse

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clienttargetresponse-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ClientTargetResponse();
```

最後のローカル ClientRequest* の結果を配列にコピーします。

<a name="entry-api-uo-clienttargetresponse-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clienttargetresponse-戻り値"></a>
### 戻り値

5 つの int の配列: [0]=serial オブジェクト (0 地面/静的付近)、[1]=graphic/type、[2]=X、 [3]=Y、[4]=Z。選択前、新しいリクエストによってリセットされた後、またはキャンセルまたは不適切な選択時に、空の配列が返されます。 hue、マップ、静的レイヤー インデックス、土地/静的属性がありません。これは名前付きフィールドを持つオブジェクトではありません。

<a name="entry-api-uo-clienttargetresponse-動作"></a>
### 動作

- 読み取りによって結果は消費されません。結果は再度読み取ることができます。新しい ClientRequest* がこれを置き換えます。
- インデックスにアクセスする前に、必ず ArrayLength(結果)=5 を確認してください。

<a name="entry-api-uo-clienttargetresponse-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clienttargetresponse-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponse-1アイテムまたはキャラクターを選択---直接スクリプト"></a>
#### 1。アイテムまたはキャラクターを選択 - 直接スクリプト

**引数と実行の流れ：**

- 5000 — ミリ秒単位の待機タイムアウトをクリックします。新しいクエリは前の結果をリセットします。
- 5 つのフィールドの配列は、選択されたオブジェクトを示します。結果[0]はtypeではなく、serialです。

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-2選択したタイルの座標を読み取る---スクリプト関数"></a>
#### 2。選択したタイルの座標を読み取る - スクリプト関数

**引数と実行の流れ：**

- 結果[1] - graphic、結果[2]/[3]/[4] - X/Y/Z。ワールド タイル serial の結果 [0] は 0 と同等です。
- タイプ、座標、および serial は別のフィールドです。この配列には静的なレイヤー インデックスがありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-3キャンセルは応答ですがオブジェクトではありません---スクリプト-クラス"></a>
#### 3。キャンセルは応答ですが、オブジェクトではありません - スクリプト クラス

**引数と実行の流れ：**

- CancelTarget はローカル選択をキャンセルします。コールバックは空の結果を返します。
- ClientTargetResponsePresent は 1 を与えますが、配列の長さは 0 です。長さを確認せずに result[0] にアクセスしないでください。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponse-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse--uoclienttargetresponse"></a>
#### `UO.ClientTargetResponse()` — `UO.ClientTargetResponse()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-3c581e99cee5b27f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](JA-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponsepresent"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponsepresent)

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent"></a>
## UO.ClientTargetResponsePresent

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-clienttargetresponsepresent-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ClientTargetResponsePresent();
```

最後のローカル選択リクエストに対する応答が受信されたかどうかを確認します。

<a name="entry-api-uo-clienttargetresponsepresent-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-clienttargetresponsepresent-戻り値"></a>
### 戻り値

int 1 — コールバックはキャンセルを含めてすでに応答しています。 0 - 新しい選択はまだ完了していません。値 1 はオブジェクトの存在を保証しません。キャンセルされると、ClientTargetResponse は空の配列を返します。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-clienttargetresponsepresent-動作"></a>
### 動作

- サーバーサイトの存在を示すものではなく、WaitTarget キューについても説明しません。
- 結果を読み取っても、このフラグはリセットされません。次の ClientRequest* によってリセットされます。

<a name="entry-api-uo-clienttargetresponsepresent-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-clienttargetresponsepresent-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ClientTargetResponsePresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponsepresent-1キャンセルは応答ですがオブジェクトではありません---ストレート-スクリプト"></a>
#### 1。キャンセルは応答ですが、オブジェクトではありません - ストレート スクリプト

**引数と実行の流れ：**

- CancelTarget はローカル選択をキャンセルします。コールバックは空の結果を返します。
- ClientTargetResponsePresent は 1 を与えますが、配列の長さは 0 です。長さを確認せずに result[0] にアクセスしないでください。

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponsepresent-2オブジェクト選択後の準備状況の確認---スクリプト関数"></a>
#### 2。オブジェクト選択後の準備状況の確認 - スクリプト関数

**引数と実行の流れ：**

- 応答の準備状況とその内容の両方がチェックされます。属性 1 は serial オブジェクトではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

<a name="entry-api-uo-clienttargetresponsepresent-3セル選択の準備状況ポーリング---スクリプト-クラス"></a>
#### 3。セル選択の準備状況ポーリング - スクリプト クラス

**引数と実行の流れ：**

- ポーリングは 5 秒に制限されています。応答がない場合、カーソルはキャンセルされます。 X/Y/Z フィールドは完全な応答から読み取り専用です。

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponsepresent-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent--uoclienttargetresponsepresent"></a>
#### `UO.ClientTargetResponsePresent()` — `UO.ClientTargetResponsePresent()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-03a6165886209873).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](JA-Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientgump"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientgump) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientgump) · [English](EN-UO-Commands-04#entry-api-uo-closeclientgump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientgump) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientgump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientgump) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientgump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientgump) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientgump) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientgump)

<a name="entry-api-uo-closeclientgump-uocloseclientgump"></a>
## UO.CloseClientGump

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-closeclientgump-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CloseClientGump(object? id);
```

ServerSerial が渡された ID と一致するローカルサーバーのガンプを削除します。

<a name="entry-api-uo-closeclientgump-引数"></a>
### 引数

- `id` - int/数値 ID は ServerSerial と比較して大きくなります。これはリスト インデックスでも、ローカル serial でもありません。

<a name="entry-api-uo-closeclientgump-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-closeclientgump-動作"></a>
### 動作

- ServerGumpsUnsafe を繰り返し、すべての一致のスナップショットを作成し、Dispose を呼び出します。 0 ボタンまたはフォームの結果をサーバーに送信しません。一致しない場合は何も変わりません。

<a name="entry-api-uo-closeclientgump-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-closeclientgump-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="entry-api-uo-closeclientgump-1-id---直接スクリプトで最初のガンプを閉じる"></a>
#### 1。 ID - 直接スクリプトで最初のガンプを閉じる

**引数と実行の流れ：**

- GetGumpID はサーバー ID を提供します。 CloseClientGump は、一致するローカル ウィンドウを削除します。

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientgump-2変数からのid---スクリプト関数"></a>
#### 2。変数からのID - スクリプト関数

**引数と実行の流れ：**

- 目的のサーバーガンプのIDを指定します。一致しないものは受け入れられません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="entry-api-uo-closeclientgump-3再クローズ---スクリプトクラス"></a>
#### 3。再クローズ - スクリプトクラス

**引数と実行の流れ：**

- 通常、最初の Dispose の後、2 回目に閉じるとウィンドウは見つかりません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeclientgump-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-closeclientgump-uocloseclientgumpid--uocloseclientgumpany"></a>
#### `UO.CloseClientGump(id)` — `UO.CloseClientGump(Any)`

**引数:** `id` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-85822abf6387f354).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](JA-Runtime-Helpers-F#helper-fe5fbb7fdda432f9): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientuiwindow"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientuiwindow) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientuiwindow) · [English](EN-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientuiwindow)

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindow"></a>
## UO.CloseClientUIWindow

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-closeclientuiwindow-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

特定のオブジェクトの指定されたタイプのローカル クライアント ウィンドウを閉じます。たとえば、キャラクターの紙人形、ステータス、バックパックのウィンドウを削除できます。このコマンドはゲーム クライアントを閉じず、サーバーのガンプ ボタンにも応答しません。

<a name="entry-api-uo-closeclientuiwindow-引数"></a>
### 引数

- `uiWindowType` — 必須の数値ウィンドウ コード: 0 — ペーパードール (装備)、1 — キャラクターのステータス、2 — プロフィール、3 — コンテナ。これは 4 つのコードの別個のリストであり、graphic/type 本体や ID サーバーガンプではありません。他の番号ではウィンドウが見つかりません。
- `id` — ウィンドウが属するオブジェクトのシリアル: 0..2 タイプの場合は self/serial 文字、3 タイプの場合は backpack/serial コンテナ。数値、16 進文字列、または解決可能なオブジェクト エイリアスを受け入れます。これはリスト InfoGumps のウィンドウ番号ではありません。不明なオブジェクトのエイリアスは 0 に変換されます。

<a name="entry-api-uo-closeclientuiwindow-戻り値"></a>
### 戻り値

void - 値なし。呼び出しは、var result = および if UO.CloseClientUIWindow(...) なしで、別の行に書き込まれます。適切な開いているウィンドウがない場合は、何も起こりません。コマンドは true/false を返しません。

<a name="entry-api-uo-closeclientuiwindow-動作"></a>
### 動作

- 両方のパラメータが必要です。ウィンドウクラスとLocalSerialの両方が比較されます。 (3、self) ​​で呼び出すことはバックパックを意味しません。バックパックには backpack が必要です。
- バイパスは、このタイプの開いている、まだ破棄されていないウィンドウに影響します/serial;ゲーム スレッド上で一致するすべてのウィンドウが閉じられます。残りのウィンドウは開いたままになります。
- インターフェイスが閉じても、アイテムはコンテナから削除されず、キャラクターも世界から消えません。繰り返しても問題ありません。ウィンドウがすでに閉じている場合、一致するものはありません。
- サーバー側のダイアログについては、[UO.CloseSimpleGump](JA-UO-Commands-04#entry-api-uo-closesimplegump) と [UO.NumGumpButton](JA-UO-Commands-21#entry-api-uo-numgumpbutton) ​​を学習してください。このコマンドのコード 0..3 はそこには適用されません。

<a name="entry-api-uo-closeclientuiwindow-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-closeclientuiwindow-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-1紙人形を取り除く---直接スクリプト"></a>
#### 1。紙人形を取り除く - 直接スクリプト

**引数と実行の流れ：**

- キャラクターの装備のウィンドウのみが閉じます。彼のステータス、プロフィール、バックパックは別のウィンドウのままです。

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-2作業後にバックパックウィンドウを閉じる---スクリプト機能"></a>
#### 2。作業後にバックパックウィンドウを閉じる - スクリプト機能

**引数と実行の流れ：**

- バックパックを開けていない場合、アクションは何も変わりません。このコマンドは項目を移動せず、結果を返しません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientuiwindow-3選択したキャラクターのステータスとプロフィールを削除---シナリオクラス"></a>
#### 3。選択したキャラクターのステータスとプロフィールを削除 - シナリオクラス

**引数と実行の流れ：**

- 1 - ステータス、2 - プロフィール。 ID は選択した mobile の serial です。ここで、ASC(text,0) は、文字列 serial を予備の 0 を含む数値に解析します。ユーザー プロシージャはウィンドウの存在について何も保証しません。どちらの呼び出しにも Unit があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeclientuiwindow-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**引数:** `uiWindowType` (Any), `id` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-90ee0776a55f40f1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](JA-Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closehandle"></a>

[Українська](UO-Commands-05#entry-api-uo-closehandle) · [Русский](RU-UO-Commands-05#entry-api-uo-closehandle) · [English](EN-UO-Commands-04#entry-api-uo-closehandle) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closehandle) · [Français](FR-UO-Commands-04#entry-api-uo-closehandle) · [Italiano](IT-UO-Commands-04#entry-api-uo-closehandle) · [Español](ES-UO-Commands-04#entry-api-uo-closehandle) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closehandle) · [日本語](JA-UO-Commands-04#entry-api-uo-closehandle) · [한국어](KO-UO-Commands-04#entry-api-uo-closehandle)

<a name="entry-api-uo-closehandle-uoclosehandle"></a>
## UO.CloseHandle

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-closehandle-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CloseHandle();
```

Client.Game.Exit を介して現在のクライアント アプリケーションを終了するように要求します。

<a name="entry-api-uo-closehandle-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-closehandle-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-closehandle-動作"></a>
### 動作

- CloseUO は同じブリッジに送信されます。CloseHandle。終了はゲーム スレッドで実行されます。 Client.Game がない場合、アクションはありません。このコマンドは、別のガンプをシャットダウンするものではありません。

<a name="entry-api-uo-closehandle-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-closehandle-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-1クライアントの終了---直接スクリプト"></a>
#### 1。クライアントの終了 - 直接スクリプト

**引数と実行の流れ：**

- この呼び出しは、クライアント アプリケーションの終了を要求します。

```csharp
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-2明示的な終了条件---スクリプト関数"></a>
#### 2。明示的な終了条件 - スクリプト関数

**引数と実行の流れ：**

- この例は制御された状態を示しています。値 0 はクライアントを開いたままにします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closehandle-3完了手順---スクリプトクラス"></a>
#### 3。完了手順 - スクリプトクラス

**引数と実行の流れ：**

- 完全に宣言されたヘルパーにより、明示的な終了の有効化が可能になります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closehandle-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](JA-Runtime-Helpers-C#helper-cd31cbfe4370e6c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](JA-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closemenu"></a>

[Українська](UO-Commands-05#entry-api-uo-closemenu) · [Русский](RU-UO-Commands-05#entry-api-uo-closemenu) · [English](EN-UO-Commands-04#entry-api-uo-closemenu) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closemenu) · [Français](FR-UO-Commands-04#entry-api-uo-closemenu) · [Italiano](IT-UO-Commands-04#entry-api-uo-closemenu) · [Español](ES-UO-Commands-04#entry-api-uo-closemenu) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closemenu) · [日本語](JA-UO-Commands-04#entry-api-uo-closemenu) · [한국어](KO-UO-Commands-04#entry-api-uo-closemenu)

<a name="entry-api-uo-closemenu-uoclosemenu"></a>
## UO.CloseMenu

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-closemenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CloseMenu();
```

CancelForBadNewbie を介して、アクティブな古いサーバーのメニューをすべてキャンセルします。

<a name="entry-api-uo-closemenu-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-closemenu-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-closemenu-動作"></a>
### 動作

- スナップショット ServerMenus を反復処理し、各モデルを破棄します。自動メニュー フックは削除されず、任意のガンプ/インターフェイス ウィンドウは閉じられません。

<a name="entry-api-uo-closemenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-closemenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-1開いているメニューをキャンセル---直接スクリプト"></a>
#### 1。開いているメニューをキャンセル - 直接スクリプト

**引数と実行の流れ：**

- キャンセルは古いMenuGump/サーバーメニューに適用されます。

```csharp
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-2フックを削除してメニューをキャンセル---スクリプト関数"></a>
#### 2。フックを削除してメニューをキャンセル - スクリプト関数

**引数と実行の流れ：**

- 自動選択と開いたメニューは別のコマンドで処理されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="entry-api-uo-closemenu-3表示後にキャンセル---スクリプト-クラス"></a>
#### 3。表示後にキャンセル - スクリプト クラス

**引数と実行の流れ：**

- メニューをキャンセルした後でも、リストのスナップショットはアイテムに保存されます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closemenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-closemenu-uoclosemenu--uoclosemenu"></a>
#### `UO.CloseMenu()` — `UO.CloseMenu()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-2#helper-2101e20177ad39a6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](JA-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closesimplegump"></a>

[Українська](UO-Commands-05#entry-api-uo-closesimplegump) · [Русский](RU-UO-Commands-05#entry-api-uo-closesimplegump) · [English](EN-UO-Commands-04#entry-api-uo-closesimplegump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closesimplegump) · [Français](FR-UO-Commands-04#entry-api-uo-closesimplegump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closesimplegump) · [Español](ES-UO-Commands-04#entry-api-uo-closesimplegump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closesimplegump) · [日本語](JA-UO-Commands-04#entry-api-uo-closesimplegump) · [한국어](KO-UO-Commands-04#entry-api-uo-closesimplegump)

<a name="entry-api-uo-closesimplegump-uoclosesimplegump"></a>
## UO.CloseSimpleGump

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-closesimplegump-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

厳密なインデックスによって閉じることが許可されているサーバー ガンプをローカルで閉じます。

<a name="entry-api-uo-closesimplegump-引数"></a>
### 引数

- `gumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

<a name="entry-api-uo-closesimplegump-戻り値"></a>
### 戻り値

void - 何も返しません。結果はサーバーまたはboolの確認として解釈されるべきではありません。

<a name="entry-api-uo-closesimplegump-動作"></a>
### 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- 無効なインデックスと NoClose は何も変更しません。このコマンドはボタンの応答をサーバーに送信しません。この回答には、SendGumpSelect を使用してください。
- 閉じるとリストとインデックスが変更されます。一括クローズするには、リストを最後のインデックスから最初のインデックスまでたどります。

<a name="entry-api-uo-closesimplegump-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-closesimplegump-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-1最初のウィンドウを閉じる---直接スクリプト"></a>
#### 1。最初のウィンドウを閉じる - 直接スクリプト

**引数と実行の流れ：**

- 0 はインデックスであり、ID ではありません。ウィンドウが閉じることを禁止している場合、ウィンドウは開いたままになります。

```csharp
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-2有効なウィンドウをすべて閉じる---スクリプト機能"></a>
#### 2。有効なウィンドウをすべて閉じる - スクリプト機能

**引数と実行の流れ：**

- リバーストラバーサルは、取引終了後のインデックスシフトの影響を軽減します。新しいウィンドウを並行して開く場合は、リストを再度確認してください。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closesimplegump-3閉じる前に情報を保存する---スクリプト-クラス"></a>
#### 3。閉じる前に情報を保存する - スクリプト クラス

**引数と実行の流れ：**

- info[1] - GumpID を保存しました。アクションは何も返さないため、結果は変数に代入されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closesimplegump-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**引数:** `gumpIndex` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-306d12871cfc2393).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](JA-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeuo"></a>

[Українська](UO-Commands-05#entry-api-uo-closeuo) · [Русский](RU-UO-Commands-05#entry-api-uo-closeuo) · [English](EN-UO-Commands-04#entry-api-uo-closeuo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeuo) · [Français](FR-UO-Commands-04#entry-api-uo-closeuo) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeuo) · [Español](ES-UO-Commands-04#entry-api-uo-closeuo) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeuo) · [日本語](JA-UO-Commands-04#entry-api-uo-closeuo) · [한국어](KO-UO-Commands-04#entry-api-uo-closeuo)

<a name="entry-api-uo-closeuo-uocloseuo"></a>
## UO.CloseUO

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-closeuo-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CloseUO();
```

Client.Game.Exit を介して現在のクライアント アプリケーションを終了するように要求します。

<a name="entry-api-uo-closeuo-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-closeuo-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="entry-api-uo-closeuo-動作"></a>
### 動作

- CloseUO は同じブリッジに送信されます。CloseHandle。終了はゲーム スレッドで実行されます。 Client.Game がない場合、アクションはありません。このコマンドは、別のガンプをシャットダウンするものではありません。

<a name="entry-api-uo-closeuo-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-closeuo-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-1クライアントの終了---直接スクリプト"></a>
#### 1。クライアントの終了 - 直接スクリプト

**引数と実行の流れ：**

- この呼び出しは、クライアント アプリケーションの終了を要求します。

```csharp
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-2明示的な終了条件---スクリプト関数"></a>
#### 2。明示的な終了条件 - スクリプト関数

**引数と実行の流れ：**

- この例は制御された状態を示しています。値 0 はクライアントを開いたままにします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeuo-3完了手順---スクリプトクラス"></a>
#### 3。完了手順 - スクリプトクラス

**引数と実行の流れ：**

- 完全に宣言されたヘルパーにより、明示的な終了の有効化が可能になります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeuo-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](JA-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-coldresist"></a>

[Українська](UO-Commands-05#entry-api-uo-coldresist) · [Русский](RU-UO-Commands-05#entry-api-uo-coldresist) · [English](EN-UO-Commands-04#entry-api-uo-coldresist) · [Deutsch](DE-UO-Commands-04#entry-api-uo-coldresist) · [Français](FR-UO-Commands-04#entry-api-uo-coldresist) · [Italiano](IT-UO-Commands-04#entry-api-uo-coldresist) · [Español](ES-UO-Commands-04#entry-api-uo-coldresist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-coldresist) · [日本語](JA-UO-Commands-04#entry-api-uo-coldresist) · [한국어](KO-UO-Commands-04#entry-api-uo-coldresist)

<a name="entry-api-uo-coldresist-uocoldresist"></a>
## UO.ColdResist

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-coldresist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ColdResist();
```

現在のキャラクターの抵抗フィールド「冷気」を読み取ります。

<a name="entry-api-uo-coldresist-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-coldresist-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="entry-api-uo-coldresist-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.ColdResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- 要素フィールドは拡張 CharacterStatus (0x11)、type >= 4 になります。コマンド自体はサーバー エポックをチェックしません。これらのフィールドのないコンパクト/古いステータスは、以前のキャッシュを残します。新しいプレーヤーは最初は 0 です。毒耐性は Poisoned フラグではありません。また、これは Resisting Spells スキルでもありません。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-coldresist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-coldresist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ColdResist();
UO.Print("ColdResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-coldresist-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.ColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-coldresist-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ColdResist();
    await Delay(500);
    var after = UO.ColdResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-coldresist-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ColdResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-coldresist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-coldresist-uocoldresist--uocoldresist"></a>
#### `UO.ColdResist()` — `UO.ColdResist()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-54c7b278180982ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](JA-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-colorprint"></a>

[Українська](UO-Commands-05#entry-api-uo-colorprint) · [Русский](RU-UO-Commands-05#entry-api-uo-colorprint) · [English](EN-UO-Commands-04#entry-api-uo-colorprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-colorprint) · [Français](FR-UO-Commands-04#entry-api-uo-colorprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-colorprint) · [Español](ES-UO-Commands-04#entry-api-uo-colorprint) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-colorprint) · [日本語](JA-UO-Commands-04#entry-api-uo-colorprint) · [한국어](KO-UO-Commands-04#entry-api-uo-colorprint)

<a name="entry-api-uo-colorprint-uocolorprint"></a>
## UO.ColorPrint

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-colorprint-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ColorPrint(object? color, object? msg);
```

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。

<a name="entry-api-uo-colorprint-引数"></a>
### 引数

- RGB ではなく、`color` - UO hue。数値または 16 進数の文字列。ブリッジは下位 16 ビットを使用します。 graphic/typeと混同しないでください。例の 0x0044 は、選択された hue です。カラーなしの場合は、hue 0x03B2 が使用されます。 UO.Print(text, color) は最初にテキストを受け入れます。 UO.ColorPrint(color, text) – 最初に色を付けます。

<a name="entry-api-uo-colorprint-戻り値"></a>
### 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

<a name="entry-api-uo-colorprint-動作"></a>
### 動作

- メッセージはゲーム ウィンドウの左下の領域とローカル ログに保存されます。コピーは出力 IDE で利用できます。マネージャーの一般ログで、スクリプト メッセージ フィルターを有効にします。エントリはゲーム ウィンドウなしで利用できます。サーバー システムのメッセージ フィルターは、そのようなレコードを選択しません。ネットワーク音声パケットは送信されません。頭上の碑文にはUO.CharPrintがあります。
- `UO.Print` は、ゲーム メッセージ ログに新しいエントリを追加します。まず、目的の検索文字列/結果を読み取るか保存し、次に診断メッセージを記録します。高速ループでは、反復ごとではなく、変更が発生したときにメッセージを記録します。
- 色なしの場合は、hue 0x03B2 が使用されます。 UO.Print(text, color) は最初にテキストを受け入れます。 UO.ColorPrint(color, text) – 最初に色を付けます。
- [UO.Print](JA-UO-Commands-22#entry-api-uo-print) · [UO.CharPrint](JA-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](JA-UO-Commands-23#entry-api-uo-say) · [UO.ConColor](JA-UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-colorprint-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-colorprint-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文で、戻り値はありません（`void`）。メッセージ本文は呼び出しに直接記載されています。

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="entry-api-uo-colorprint-1簡単なレポート---直接スクリプト"></a>
#### 1。簡単なレポート - 直接スクリプト

**引数と実行の流れ：**

- 処理済み=12 — すでに処理されたアイテムのデモ番号。 Convert.ToString はそれを文字列に変換します。この例では数値のみが報告されます。オブジェクト自体は転送されません。

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-colorprint-2過負荷警告---スクリプト関数"></a>
#### 2。過負荷警告 - スクリプト関数

**引数と実行の流れ：**

- キャラクターの体重と最大値を読み取ります。ゼロまたは不明な最大値は過負荷とみなされません。重み >= 最大の場合、1 行が印刷され、メインが終了します。アイテムは捨てられません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-colorprint-3重みの変更のみをレポート---スクリプト-クラス"></a>
#### 3。重みの変更のみをレポート - スクリプト クラス

**引数と実行の流れ：**

- Main は重みを記憶し、1000 ミリ秒待機して、完全に宣言された ReportWeight を呼び出します。アシスタントは、重量が変更された場合にのみ印刷し、次のチェックのために新しい重量を返します。それ自体は無限ループを作成しません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-colorprint-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**引数:** `color` (Any), `msg` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](JA-Runtime-Helpers-5#helper-5728cbe63315896a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](JA-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-commandprefix"></a>

<a name="entry-api-uo-commandprefix-uo-commandprefix"></a>
<a name="entry-api-uo-commandprefix-uocommandprefix"></a>
## UO.CommandPrefix

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-commandprefix)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix)

<a name="entry-api-uo-commandprefix-uo-commandprefix-signatures"></a>
<a name="entry-api-uo-commandprefix-c-シグネチャ"></a>
### C# シグネチャ

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-purpose"></a>
<a name="entry-api-uo-commandprefix-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — チャットコマンドの接頭辞.

<a name="entry-api-uo-commandprefix-uo-commandprefix-parameters"></a>
<a name="entry-api-uo-commandprefix-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `string` | 1～8 文字。空白のみは不可で、CR／LF／TAB は含められません。新しい接頭辞は次のチャット入力から適用されます。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-commandprefix-uo-commandprefix-returns"></a>
<a name="entry-api-uo-commandprefix-戻り値"></a>
### 戻り値

`string` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `","`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-ownership"></a>
<a name="entry-api-uo-commandprefix-有効範囲"></a>
### 有効範囲

現在のキャラクター／セッションで共有するホスト設定です。実行ごとの設定に対する明示的な例外であり、スクリプトとチャットは同じ検証済みホスト設定を変更します。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-commandprefix-uo-commandprefix-behavior"></a>
<a name="entry-api-uo-commandprefix-実際の動作"></a>
### 実際の動作

接頭辞は既存のチャットコマンド解析を選びます。変更してもサーバーへ発言せず、通常の文章を C# コードに変換しません。

`Profile.CommandPrefix → BadNewbieInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-examples"></a>
<a name="entry-api-uo-commandprefix-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-chat"></a>
<a name="entry-api-uo-commandprefix-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-related"></a>
<a name="entry-api-uo-commandprefix-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)


