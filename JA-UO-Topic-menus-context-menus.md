[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# メニューとコンテキスト メニュー

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

古いメニュー、コンテキスト メニュー、テキスト入力。これらは別個のメカニズムです。ご希望のメニューの回答から商品番号を取得します。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| AutoMenu | [UO.AutoMenu](JA-UO-Topic-menus-context-menus#uo-automenu) |
| WaitMenu | [UO.WaitMenu](JA-UO-Topic-menus-context-menus#uo-waitmenu) |
| Menu Hooks | [UO.MenuHookPresent](JA-UO-Topic-menus-context-menus#uo-menuhookpresent) · [UO.CancelAllMenuHooks](JA-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) |
|メニュー項目 | [UO.GetMenuItems](JA-UO-Topic-menus-context-menus#uo-getmenuitems) · [UO.GetMenuItemsEx](JA-UO-Topic-menus-context-menus#uo-getmenuitemsex) ​​· [UO.GetLastMenuItems](JA-UO-Topic-menus-context-menus#uo-getlastmenuitems) |
| CancelMenu | [UO.CancelMenu](JA-UO-Topic-menus-context-menus#uo-cancelmenu) |
| Context Menu | [UO.GetContextMenu](JA-UO-Topic-menus-context-menus#uo-getcontextmenu) · [UO.ClearContextMenu](JA-UO-Topic-menus-context-menus#uo-clearcontextmenu) |
| RequestContextMenu | [UO.RequestContextMenu](JA-UO-Topic-menus-context-menus#uo-requestcontextmenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](JA-UO-Topic-menus-context-menus#uo-setcontextmenuhook) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### メニュー

[UO.AutoMenu](JA-UO-Topic-menus-context-menus#uo-automenu) · [UO.WaitMenu](JA-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.GetMenuItems](JA-UO-Topic-menus-context-menus#uo-getmenuitems) · [UO.GetMenuItemsEx](JA-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [UO.GetLastMenuItems](JA-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [UO.MenuHookPresent](JA-UO-Topic-menus-context-menus#uo-menuhookpresent) · [UO.MenuPresent](JA-UO-Topic-menus-context-menus#uo-menupresent) · [UO.CancelAllMenuHooks](JA-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [UO.CancelMenu](JA-UO-Topic-menus-context-menus#uo-cancelmenu) · [UO.CloseMenu](JA-UO-Topic-menus-context-menus#uo-closemenu) · [UO.WaitingForMenu](JA-UO-Topic-menus-context-menus#uo-waitingformenu) · [UO.WaitingMenu](JA-UO-Topic-menus-context-menus#uo-waitingmenu)

### コンテキストメニュー

[UO.GetContextMenu](JA-UO-Topic-menus-context-menus#uo-getcontextmenu) · [UO.RequestContextMenu](JA-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [UO.SetContextMenuHook](JA-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [UO.ClearContextMenu](JA-UO-Topic-menus-context-menus#uo-clearcontextmenu)

### テキスト入力

[UO.WaitTextEntry](JA-UO-Topic-menus-context-menus#uo-waittextentry) · [UO.ConsoleEntryReply](JA-UO-Topic-menus-context-menus#uo-consoleentryreply) · [UO.ConsoleEntryUnicodeReply](JA-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.RequestContextMenu

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-menus-context-menus#uo-requestcontextmenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-menus-context-menus#uo-waitmenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```

## コマンドの完全なリファレンス

---

<a name="uo-automenu"></a>
## UO.AutoMenu

[Українська](UO-Topic-menus-context-menus#uo-automenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-automenu) · [English](EN-UO-Topic-menus-context-menus#uo-automenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-automenu) · [Français](FR-UO-Topic-menus-context-menus#uo-automenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-automenu) · [Español](ES-UO-Topic-menus-context-menus#uo-automenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-automenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-automenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-automenu)

<a name="uo-automenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AutoMenu(object? prompt, object? choice);
```

永続的なメニュー フックを登録します。適切なキャプションを持つサーバー メニューが表示されると、クライアントは適切な項目を選択します。この呼び出しではメニューは開かず、メニューを同期的に待機しません。

<a name="uo-automenu-引数"></a>
### 引数

- `prompt` — サーバーメニュータイトルの部分文字列。
- `choice` — メニュー項目署名の部分文字列。

<a name="uo-automenu-戻り値"></a>
### 戻り値

`void`。この呼び出しではフックが登録されるだけで、メニューが見つかったかどうか、または項目が正常に選択されたかどうかは報告されません。

<a name="uo-automenu-動作"></a>
### 動作

- クライアントが更新されるたびに、フックはまだ閉じられておらず、タイトルに `prompt` が含まれるサーバー メニューを探します。署名に `choice` が含まれるアイテムが見つかった場合、クライアントはそれを選択します。フックは選択後も登録されたままとなるため、後続の一致するメニューで機能します。 `UO.CancelMenu()`を使用してフックを削除できます。

<a name="uo-automenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-automenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-1-素材の選択というタイトルのメニューが表示されるまで待ち銅というテキストの項目を選択します---直接スクリプト"></a>
#### 1。 「素材の選択」というタイトルのメニューが表示されるまで待ち、「銅」というテキストの項目を選択します。 - 直接スクリプト

**引数と実行の流れ：**

- 「素材の選択」というタイトルのメニューが表示されるまで待ち、「銅」というテキストの項目を選択します。

```csharp
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-2部分文字列は大文字と小文字を区別せずに比較されますフックはその後に一致するメニューにも影響します---スクリプト機能"></a>
#### 2。部分文字列は大文字と小文字を区別せずに比較されます。フックは、その後に一致するメニューにも影響します。 - スクリプト機能

**引数と実行の流れ：**

- 部分文字列は大文字と小文字を区別せずに比較されます。フックは、その後に一致するメニューにも影響します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

<a name="uo-automenu-3このタスクの期間中にフックを登録しその後このクライアントのすべてのフックを削除します---スクリプトクラス"></a>
#### 3。このタスクの期間中にフックを登録し、その後、このクライアントのすべてのフックを削除します。 - スクリプトクラス

**引数と実行の流れ：**

- このタスクの期間中にフックを登録し、その後、このクライアントのすべてのフックを削除します。
- メニューが表示される前に、他のスクリプト アクションを実行できます。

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-automenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-automenu-uoautomenuprompt-choice--uoautomenuanyany"></a>
#### `UO.AutoMenu(prompt, choice)` — `UO.AutoMenu(Any,Any)`

**引数:** `prompt` (Any), `choice` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-B#helper-b5a1aaeac4db1917).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](JA-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Українська](UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Русский](RU-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [English](EN-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Français](FR-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Italiano](IT-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Español](ES-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [日本語](JA-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [한국어](KO-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

<a name="uo-cancelallmenuhooks-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CancelAllMenuHooks();
```

登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。

<a name="uo-cancelallmenuhooks-引数"></a>
### 引数

パラメータはありません。

<a name="uo-cancelallmenuhooks-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-cancelallmenuhooks-動作"></a>
### 動作

- ClearMenuHooks マネージャーに電話します。 AutoMenu と WaitMenu を含む、単一の永続的な選択ルールが削除されます。このコマンドは、すでに開いているメニューを閉じません。 CloseMenuはこれに使用されます。

<a name="uo-cancelallmenuhooks-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-cancelallmenuhooks-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-1すべてのフックを削除---直接スクリプト"></a>
#### 1。すべてのフックを削除 - 直接スクリプト

**引数と実行の流れ：**

- 削除はクライアント メニュー フックのセット全体に適用されます。

```csharp
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-2アクションの制限-automenu---スクリプト関数"></a>
#### 2。アクションの制限 AutoMenu - スクリプト関数

**引数と実行の流れ：**

- フックはすぐに取り外されます。今後、一致するメニューは自動的に選択されなくなります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="uo-cancelallmenuhooks-3自動選択を停止してメニューを閉じる---スクリプト-クラス"></a>
#### 3。自動選択を停止してメニューを閉じる - スクリプト クラス

**引数と実行の流れ：**

- 最初のコマンドはフックを削除します。 2 つ目は、開いている古いメニューを個別にキャンセルします。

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelallmenuhooks-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-cancelallmenuhooks-uocancelallmenuhooks--uocancelallmenuhooks"></a>
#### `UO.CancelAllMenuHooks()` — `UO.CancelAllMenuHooks()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5d0fb477b04eb64e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](JA-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelmenu"></a>
## UO.CancelMenu

[Українська](UO-Topic-menus-context-menus#uo-cancelmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-cancelmenu) · [English](EN-UO-Topic-menus-context-menus#uo-cancelmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-cancelmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-cancelmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-cancelmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-cancelmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-cancelmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-cancelmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-cancelmenu)

<a name="uo-cancelmenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CancelMenu();
```

登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。

<a name="uo-cancelmenu-引数"></a>
### 引数

パラメータはありません。

<a name="uo-cancelmenu-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-cancelmenu-動作"></a>
### 動作

- ClearMenuHooks マネージャーに電話します。 AutoMenu と WaitMenu を含む、単一の永続的な選択ルールが削除されます。このコマンドは、すでに開いているメニューを閉じません。 CloseMenuはこれに使用されます。

<a name="uo-cancelmenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-cancelmenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

<a name="uo-cancelmenu-1すべてのフックを削除---直接スクリプト"></a>
#### 1。すべてのフックを削除 - 直接スクリプト

**引数と実行の流れ：**

- 削除はクライアント メニュー フックのセット全体に適用されます。

```csharp
UO.CancelMenu();
```

<a name="uo-cancelmenu-2アクションの制限-automenu---スクリプト関数"></a>
#### 2。アクションの制限 AutoMenu - スクリプト関数

**引数と実行の流れ：**

- フックはすぐに取り外されます。今後、一致するメニューは自動的に選択されなくなります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

<a name="uo-cancelmenu-3自動選択を停止してメニューを閉じる---スクリプト-クラス"></a>
#### 3。自動選択を停止してメニューを閉じる - スクリプト クラス

**引数と実行の流れ：**

- 最初のコマンドはフックを削除します。 2 つ目は、開いている古いメニューを個別にキャンセルします。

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
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelmenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-cancelmenu-uocancelmenu--uocancelmenu"></a>
#### `UO.CancelMenu()` — `UO.CancelMenu()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-6b8a413e6e01e9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](JA-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearcontextmenu"></a>
## UO.ClearContextMenu

[Українська](UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-clearcontextmenu)

<a name="uo-clearcontextmenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearContextMenu();
```

現在のローカル コンテキスト メニュー モデルを削除します。

<a name="uo-clearcontextmenu-引数"></a>
### 引数

パラメータはありません。

<a name="uo-clearcontextmenu-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-clearcontextmenu-動作"></a>
### 動作

- モデルがある場合は、ServerMenus.Context で Dispose を呼び出します。次のリクエストの後に新しいサーバー メニューが表示される場合があります。ここはCloseMenuではありません。

<a name="uo-clearcontextmenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-clearcontextmenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-1状態のクリア---直接スクリプト"></a>
#### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- 現在のローカル コンテキスト メニュー モデルを削除します。

```csharp
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-2セットアップ後にクリア---スクリプト機能"></a>
#### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- スナップショットの読み取り後にローカル コンテキスト メニューを削除します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="uo-clearcontextmenu-3再パージ---スクリプト-クラス"></a>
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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearcontextmenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-clearcontextmenu-uoclearcontextmenu--uoclearcontextmenu"></a>
#### `UO.ClearContextMenu()` — `UO.ClearContextMenu()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-fcfa5ca733504de5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](JA-Runtime-Helpers-1#helper-1fe5ea627519f4a1): `bridge.ClearContextMenu()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closemenu"></a>
## UO.CloseMenu

[Українська](UO-Topic-menus-context-menus#uo-closemenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-closemenu) · [English](EN-UO-Topic-menus-context-menus#uo-closemenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-closemenu) · [Français](FR-UO-Topic-menus-context-menus#uo-closemenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-closemenu) · [Español](ES-UO-Topic-menus-context-menus#uo-closemenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-closemenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-closemenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-closemenu)

<a name="uo-closemenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CloseMenu();
```

CancelForBadNewbie を介して、アクティブな古いサーバーのメニューをすべてキャンセルします。

<a name="uo-closemenu-引数"></a>
### 引数

パラメータはありません。

<a name="uo-closemenu-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-closemenu-動作"></a>
### 動作

- スナップショット ServerMenus を反復処理し、各モデルを破棄します。自動メニュー フックは削除されず、任意のガンプ/インターフェイス ウィンドウは閉じられません。

<a name="uo-closemenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-closemenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="uo-closemenu-1開いているメニューをキャンセル---直接スクリプト"></a>
#### 1。開いているメニューをキャンセル - 直接スクリプト

**引数と実行の流れ：**

- キャンセルは古いMenuGump/サーバーメニューに適用されます。

```csharp
UO.CloseMenu();
```

<a name="uo-closemenu-2フックを削除してメニューをキャンセル---スクリプト関数"></a>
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

<a name="uo-closemenu-3表示後にキャンセル---スクリプト-クラス"></a>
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
<a name="uo-closemenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-closemenu-uoclosemenu--uoclosemenu"></a>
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

---

<a name="uo-consoleentryreply"></a>
## UO.ConsoleEntryReply

[Українська](UO-Topic-menus-context-menus#uo-consoleentryreply) · [Русский](RU-UO-Topic-menus-context-menus#uo-consoleentryreply) · [English](EN-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Français](FR-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Italiano](IT-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Español](ES-UO-Topic-menus-context-menus#uo-consoleentryreply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryreply) · [日本語](JA-UO-Topic-menus-context-menus#uo-consoleentryreply) · [한국어](KO-UO-Topic-menus-context-menus#uo-consoleentryreply)

<a name="uo-consoleentryreply-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ConsoleEntryReply(object? text);
```

MessageManager.SendServerPromptResponse を介してアクティブなサーバー プロンプトにテキストで応答します。

<a name="uo-consoleentryreply-引数"></a>
### 引数

- `text` — 文字列に変換される値。空の文字列は空の応答として送信されます。

<a name="uo-consoleentryreply-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-consoleentryreply-動作"></a>
### 動作

- 両チームともReplyServerPromptへ向かいます。パッケージ タイプ ASCII/Unicode は、保存されたサーバー プロンプトの状態に基づいて選択されます。コマンド名によって別のエンコーディングが強制されることはありません。アクティブなプロンプトがない場合、マネージャーは応答を送信しません。

<a name="uo-consoleentryreply-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-consoleentryreply-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-1プロンプトへの回答---直接スクリプト"></a>
#### 1。プロンプトへの回答 - 直接スクリプト

**引数と実行の流れ：**

- 送信とは、現在のサーバー入力リクエストを指します。

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-2空の応答---スクリプト関数"></a>
#### 2。空の応答 - スクリプト関数

**引数と実行の流れ：**

- 空のテキストは空の応答としてマネージャーに送信されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="uo-consoleentryreply-3変数からの応答---スクリプトクラス"></a>
#### 3。変数からの応答 - スクリプトクラス

**引数と実行の流れ：**

- 変数名は、選択したサーバー プロンプト形式には影響しません。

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleentryreply-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-consoleentryreply-uoconsoleentryreplytext--uoconsoleentryreplyany"></a>
#### `UO.ConsoleEntryReply(text)` — `UO.ConsoleEntryReply(Any)`

**引数:** `text` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-b4d790a925d5619c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](JA-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Українська](UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Русский](RU-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [English](EN-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Français](FR-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Italiano](IT-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Español](ES-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [日本語](JA-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [한국어](KO-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

<a name="uo-consoleentryunicodereply-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ConsoleEntryUnicodeReply(object? text);
```

MessageManager.SendServerPromptResponse を介してアクティブなサーバー プロンプトにテキストで応答します。

<a name="uo-consoleentryunicodereply-引数"></a>
### 引数

- `text` — 文字列に変換される値。空の文字列は空の応答として送信されます。

<a name="uo-consoleentryunicodereply-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-consoleentryunicodereply-動作"></a>
### 動作

- 両チームともReplyServerPromptへ向かいます。パッケージ タイプ ASCII/Unicode は、保存されたサーバー プロンプトの状態に基づいて選択されます。コマンド名によって別のエンコーディングが強制されることはありません。アクティブなプロンプトがない場合、マネージャーは応答を送信しません。

<a name="uo-consoleentryunicodereply-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-consoleentryunicodereply-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-1プロンプトへの回答---直接スクリプト"></a>
#### 1。プロンプトへの回答 - 直接スクリプト

**引数と実行の流れ：**

- 送信とは、現在のサーバー入力リクエストを指します。

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-2空の応答---スクリプト関数"></a>
#### 2。空の応答 - スクリプト関数

**引数と実行の流れ：**

- 空のテキストは空の応答としてマネージャーに送信されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="uo-consoleentryunicodereply-3変数からの応答---スクリプトクラス"></a>
#### 3。変数からの応答 - スクリプトクラス

**引数と実行の流れ：**

- 変数名は、選択したサーバー プロンプト形式には影響しません。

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleentryunicodereply-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-consoleentryunicodereply-uoconsoleentryunicodereplytext--uoconsoleentryunicodereplyany"></a>
#### `UO.ConsoleEntryUnicodeReply(text)` — `UO.ConsoleEntryUnicodeReply(Any)`

**引数:** `text` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-c42afa26aa1b7747).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](JA-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcontextmenu"></a>
## UO.GetContextMenu

[Українська](UO-Topic-menus-context-menus#uo-getcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-getcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-getcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-getcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-getcontextmenu)

<a name="uo-getcontextmenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetContextMenu();
```

現在のコンテキスト メニュー モデルの項目文字列を読み取ります。

<a name="uo-getcontextmenu-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getcontextmenu-戻り値"></a>
### 戻り値

ServerMenus.Context.GetBadNewbieItems(); からの文字列の配列モデルがない場合は空の配列。

<a name="uo-getcontextmenu-動作"></a>
### 動作

- RequestContextMenu を送信せず、サーバーの応答を待ちません。新しいメニューを取得するには、まず個別にリクエストし、モデルが表示されるのを待ちます。 ClearContextMenu は読み取り後にモデルを削除します。

<a name="uo-getcontextmenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getcontextmenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetContextMenu();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontextmenu-1現在のメニューを読み取る---直接スクリプト"></a>
#### 1。現在のメニューを読み取る - 直接スクリプト

**引数と実行の流れ：**

- 既存のモデルが読み込まれます。

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontextmenu-2リクエストして後で読む---スクリプト機能"></a>
#### 2。リクエストして後で読む - スクリプト機能

**引数と実行の流れ：**

- 500 ms - 一時停止の例であり、サーバーの応答を保証するものではありません。空の配列も受け入れられます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getcontextmenu-3クリーンアップ前のスナップショット---スクリプト-クラス"></a>
#### 3。クリーンアップ前のスナップショット - スクリプト クラス

**引数と実行の流れ：**

- 保存した配列はメニューモデルをクリアしても消えません。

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcontextmenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getcontextmenu-uogetcontextmenu--uogetcontextmenu"></a>
#### `UO.GetContextMenu()` — `UO.GetContextMenu()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5b1e5fe065df28d0).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](JA-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetContextMenu())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`](JA-Runtime-Helpers-5#helper-5aa8284336e1c877): `bridge.GetContextMenu()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlastmenuitems"></a>
## UO.GetLastMenuItems

[Українська](UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [English](EN-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uo-getlastmenuitems)

<a name="uo-getlastmenuitems-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetLastMenuItems();
```

すでに開いている古いサーバーメニューの項目を読み取ります。

<a name="uo-getlastmenuitems-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getlastmenuitems-戻り値"></a>
### 戻り値

文字列の配列。項目名/説明行GetBadNewbieItems。適切なメニューが見つからない場合は、空の配列が返されます。

<a name="uo-getlastmenuitems-動作"></a>
### 動作

- 最後の写真メニューServerMenusが選択されています。このコマンドはメニューを開いたり、フックを配置したり、項目を選択したりしません。これはコンテキスト メニューや通常のサーバー ガンプではありません。
- 次数はモデルの点に対応します。リストはスナップショットです。その後メニューを変更しても、保存された配列は更新されません。

<a name="uo-getlastmenuitems-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getlastmenuitems-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetLastMenuItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlastmenuitems-1すべての項目を表示---直接スクリプト"></a>
#### 1。すべての項目を表示 - 直接スクリプト

**引数と実行の流れ：**

- 空の配列はループセーフです。

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlastmenuitems-2最初のポイントはスクリプト機能です"></a>
#### 2。最初のポイントはスクリプト機能です

**引数と実行の流れ：**

- インデックス 0 は、サイズを確認した後にのみ読み取られます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlastmenuitems-3閉じる前にスナップショットを保存---スクリプト-クラス"></a>
#### 3。閉じる前にスナップショットを保存 - スクリプト クラス

**引数と実行の流れ：**

- サーバー メニューをキャンセルした後も、アレイは引き続き使用できます。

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
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlastmenuitems-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getlastmenuitems-uogetlastmenuitems--uogetlastmenuitems"></a>
#### `UO.GetLastMenuItems()` — `UO.GetLastMenuItems()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-d43a5d5e58f4574b).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](JA-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](JA-Runtime-Helpers-E#helper-e9ab1447f350d576): `bridge.GetLastMenuItems()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmenuitems"></a>
## UO.GetMenuItems

[Українська](UO-Topic-menus-context-menus#uo-getmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uo-getmenuitems) · [English](EN-UO-Topic-menus-context-menus#uo-getmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uo-getmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uo-getmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uo-getmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uo-getmenuitems)

<a name="uo-getmenuitems-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetMenuItems(object? caption);
```

すでに開いている古いサーバーメニューの項目を読み取ります。

<a name="uo-getmenuitems-引数"></a>
### 引数

- `caption` — 古いサーバー メニューのタイトルの部分文字列。 OrdinalIgnoreCase を検索してください。空の行は任意のヘッダーと一致します。

<a name="uo-getmenuitems-戻り値"></a>
### 戻り値

文字列の配列。項目名/説明行GetBadNewbieItems。適切なメニューが見つからない場合は、空の配列が返されます。

<a name="uo-getmenuitems-動作"></a>
### 動作

- 一致するタイトル部分文字列を持つ最後の非廃棄メニューが選択されます。このコマンドはメニューを開いたり、フックを配置したり、項目を選択したりしません。これはコンテキスト メニューや通常のサーバー ガンプではありません。
- 次数はモデルの点に対応します。リストはスナップショットです。その後メニューを変更しても、保存された配列は更新されません。

<a name="uo-getmenuitems-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getmenuitems-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetMenuItems("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitems-1すべての項目を表示---直接スクリプト"></a>
#### 1。すべての項目を表示 - 直接スクリプト

**引数と実行の流れ：**

- 空の配列はループセーフです。

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitems-2最初のポイントはスクリプト機能です"></a>
#### 2。最初のポイントはスクリプト機能です

**引数と実行の流れ：**

- インデックス 0 は、サイズを確認した後にのみ読み取られます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitems-3閉じる前にスナップショットを保存---スクリプト-クラス"></a>
#### 3。閉じる前にスナップショットを保存 - スクリプト クラス

**引数と実行の流れ：**

- サーバー メニューをキャンセルした後も、アレイは引き続き使用できます。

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
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmenuitems-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getmenuitems-uogetmenuitemscaption--uogetmenuitemsany"></a>
#### `UO.GetMenuItems(caption)` — `UO.GetMenuItems(Any)`

**引数:** `caption` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-6d2cfed2c462cfe9).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](JA-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), false))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](JA-Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmenuitemsex"></a>
## UO.GetMenuItemsEx

[Українська](UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Русский](RU-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [English](EN-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Français](FR-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Español](ES-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [日本語](JA-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [한국어](KO-UO-Topic-menus-context-menus#uo-getmenuitemsex)

<a name="uo-getmenuitemsex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetMenuItemsEx(object? caption);
```

すでに開いている古いサーバーメニューの項目を読み取ります。

<a name="uo-getmenuitemsex-引数"></a>
### 引数

- `caption` — 古いサーバー メニューのタイトルの部分文字列。 OrdinalIgnoreCase を検索してください。空の行は任意のヘッダーと一致します。

<a name="uo-getmenuitemsex-戻り値"></a>
### 戻り値

文字列の配列。文字列 graphicHex|hueHex|インデックス|名前、たとえば、0x0001|0x0000|1|選択。適切なメニューが見つからない場合は、空の配列が返されます。

<a name="uo-getmenuitemsex-動作"></a>
### 動作

- 一致するタイトル部分文字列を持つ最後の非廃棄メニューが選択されます。このコマンドはメニューを開いたり、フックを配置したり、項目を選択したりしません。これはコンテキスト メニューや通常のサーバー ガンプではありません。
- 次数はモデルの点に対応します。リストはスナップショットです。その後メニューを変更しても、保存された配列は更新されません。

<a name="uo-getmenuitemsex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getmenuitemsex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetMenuItemsEx("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitemsex-1すべての項目を表示---直接スクリプト"></a>
#### 1。すべての項目を表示 - 直接スクリプト

**引数と実行の流れ：**

- 空の配列はループセーフです。

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitemsex-2最初のポイントはスクリプト機能です"></a>
#### 2。最初のポイントはスクリプト機能です

**引数と実行の流れ：**

- インデックス 0 は、サイズを確認した後にのみ読み取られます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitemsex-3閉じる前にスナップショットを保存---スクリプト-クラス"></a>
#### 3。閉じる前にスナップショットを保存 - スクリプト クラス

**引数と実行の流れ：**

- サーバー メニューをキャンセルした後も、アレイは引き続き使用できます。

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmenuitemsex-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getmenuitemsex-uogetmenuitemsexcaption--uogetmenuitemsexany"></a>
#### `UO.GetMenuItemsEx(caption)` — `UO.GetMenuItemsEx(Any)`

**引数:** `caption` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-fba3d54c9d334e2a).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](JA-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), true))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](JA-Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-menuhookpresent"></a>
## UO.MenuHookPresent

[Українська](UO-Topic-menus-context-menus#uo-menuhookpresent) · [Русский](RU-UO-Topic-menus-context-menus#uo-menuhookpresent) · [English](EN-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Français](FR-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Italiano](IT-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Español](ES-UO-Topic-menus-context-menus#uo-menuhookpresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-menuhookpresent) · [日本語](JA-UO-Topic-menus-context-menus#uo-menuhookpresent) · [한국어](KO-UO-Topic-menus-context-menus#uo-menuhookpresent)

<a name="uo-menuhookpresent-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.MenuHookPresent();
```

登録されているメニューフックの有無を読み取ります。

<a name="uo-menuhookpresent-引数"></a>
### 引数

パラメータはありません。

<a name="uo-menuhookpresent-戻り値"></a>
### 戻り値

数値フラグ int: 1 - _manager.HasMenuHooks、0 - フックなし。メニュー自体がまだ存在しない可能性があります。

<a name="uo-menuhookpresent-動作"></a>
### 動作

- 登録されているメニューフックの有無を読み取ります。メニューを待たず、サーバーのガンプをチェックせず、フックも消費しません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="uo-menuhookpresent-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-menuhookpresent-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menuhookpresent-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 登録されているメニューフックの有無を読み取ります。

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="uo-menuhookpresent-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 登録されているメニューフックの有無を読み取ります。メニューを待たず、サーバーのガンプをチェックせず、フックも消費しません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
```

<a name="uo-menuhookpresent-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-menuhookpresent-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-menuhookpresent-uomenuhookpresent--uomenuhookpresent"></a>
#### `UO.MenuHookPresent()` — `UO.MenuHookPresent()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-0f0f8a149464c280).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](JA-Runtime-Helpers-5#helper-5cac47b67425f76b): `bridge.MenuHookPresent()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-menupresent"></a>
## UO.MenuPresent

[Українська](UO-Topic-menus-context-menus#uo-menupresent) · [Русский](RU-UO-Topic-menus-context-menus#uo-menupresent) · [English](EN-UO-Topic-menus-context-menus#uo-menupresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-menupresent) · [Français](FR-UO-Topic-menus-context-menus#uo-menupresent) · [Italiano](IT-UO-Topic-menus-context-menus#uo-menupresent) · [Español](ES-UO-Topic-menus-context-menus#uo-menupresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-menupresent) · [日本語](JA-UO-Topic-menus-context-menus#uo-menupresent) · [한국어](KO-UO-Topic-menus-context-menus#uo-menupresent)

<a name="uo-menupresent-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.MenuPresent();
```

MenuPresent は WaitingMenu を直接呼び出します。

<a name="uo-menupresent-引数"></a>
### 引数

パラメータはありません。

<a name="uo-menupresent-戻り値"></a>
### 戻り値

数値フラグ int: 1 - サーバーメニューがあります。 0 - いいえ。

<a name="uo-menupresent-動作"></a>
### 動作

- MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または登録されたフックはチェックしません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="uo-menupresent-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-menupresent-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menupresent-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- MenuPresent は WaitingMenu を直接呼び出します。

```csharp
UO.Print(UO.MenuPresent());
```

<a name="uo-menupresent-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または登録されたフックはチェックしません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-menupresent-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-menupresent-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-menupresent-uomenupresent--uomenupresent"></a>
#### `UO.MenuPresent()` — `UO.MenuPresent()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-d6f4fb62dbe5bb03).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](JA-Runtime-Helpers-0#helper-076caedfd3dc2711): `bridge.MenuPresent()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-requestcontextmenu"></a>
## UO.RequestContextMenu

[Українська](UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-requestcontextmenu)

<a name="uo-requestcontextmenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RequestContextMenu(object? objID);
```

オブジェクトのコンテキスト メニューを要求します。

<a name="uo-requestcontextmenu-引数"></a>
### 引数

- `objID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

<a name="uo-requestcontextmenu-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-requestcontextmenu-動作"></a>
### 動作

- スクリプトの明示的な要求に Shift は不要で、GUI の HoldShiftForContext 設定には依存しません。応答は GetContextMenu で別途読み取ります。項目は選択しません。通常の GUI クリックでは Shift の確認を維持します。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="uo-requestcontextmenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-requestcontextmenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="uo-requestcontextmenu-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- オブジェクトのコンテキスト メニューを要求します。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- スクリプトの明示的な要求に Shift は不要で、GUI の HoldShiftForContext 設定には依存しません。応答は GetContextMenu で別途読み取ります。項目は選択しません。通常の GUI クリックでは Shift の確認を維持します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-requestcontextmenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-requestcontextmenu-uorequestcontextmenuobjid--uorequestcontextmenuany"></a>
#### `UO.RequestContextMenu(objID)` — `UO.RequestContextMenu(Any)`

**引数:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-64030c7faa9d8334).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](JA-Runtime-Helpers-D#helper-d8aa8bddee0bd98d): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setcontextmenuhook"></a>
## UO.SetContextMenuHook

[Українська](UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Русский](RU-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [English](EN-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Français](FR-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Italiano](IT-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Español](ES-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [日本語](JA-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [한국어](KO-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

<a name="uo-setcontextmenuhook-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetContextMenuHook(object? menuID, object? entryNumber);
```

コンテキスト メニュー項目の 1 回限りの選択を登録します。

<a name="uo-setcontextmenuhook-引数"></a>
### 引数

- `menuID` — メニューオブジェクトのシリアル。uint に縮小されます。 0 はすべての serial に適合します。これはサーバーガンプIDではありません。
- `entryNumber` — ゼロ点インデックス。負の値を指定すると、保留中のコンテキスト フックが無効になります。 0..GetArrayLength(UO.GetContextMenu())-1。

<a name="uo-setcontextmenuhook-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-setcontextmenuhook-動作"></a>
### 動作

- Bridge はデータを _manager.SetContextMenuHook に渡します。ここには、_contextMenuSerial/_contextMenuEntry が保存されます。 ProcessMenuHooks ハンドラーは、既存の一致するコンテキスト メニューを待ちます。
- SelectBadNewbieItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこのセッターによって要求されません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

<a name="uo-setcontextmenuhook-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setcontextmenuhook-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- コンテキスト メニュー項目の 1 回限りの選択を登録します。

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge はデータを _manager.SetContextMenuHook に渡します。ここには、_contextMenuSerial/_contextMenuEntry が保存されます。 ProcessMenuHooks ハンドラーは、既存の一致するコンテキスト メニューを待ちます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="uo-setcontextmenuhook-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- SelectBadNewbieItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこのセッターによって要求されません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setcontextmenuhook-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-setcontextmenuhook-uosetcontextmenuhookmenuid-entrynumber--uosetcontextmenuhookanyany"></a>
#### `UO.SetContextMenuHook(menuID, entryNumber)` — `UO.SetContextMenuHook(Any,Any)`

**引数:** `menuID` (Any), `entryNumber` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-74c7c5f8331e76b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](JA-Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitmenu"></a>
## UO.WaitMenu

[Українська](UO-Topic-menus-context-menus#uo-waitmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitmenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitmenu)

<a name="uo-waitmenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.WaitMenu(object? menuCaption, object? elementCaption);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2, object? prompt3, object? choice3);
```

ワンタイムメニューフックを3つまで登録できます。

<a name="uo-waitmenu-引数"></a>
### 引数

- `menuCaption / prompt1 / prompt2 / prompt3` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `menuCaption` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `prompt1` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `prompt2` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `prompt3` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `elementCaption / choice1 / choice2 / choice3` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。
- `elementCaption` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。
- `choice1` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。
- `choice2` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。
- `choice3` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。

<a name="uo-waitmenu-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-waitmenu-動作"></a>
### 動作

- 各ペアは _manager.AddMenuHook(prompt、choice、false) に渡されます。登録されている形式は、2/4/6 引数です。 false は 1 回限りのフックを示します。 AutoMenu/2 つの引数 VendorMenu は定数フックを使用します。
- メニューが表示されるまでスクリプトをブロックしません。フックは、メニューが適切な場合にマネージャーによって消費されます。サーバーによる実行結果は返されません。メニューの場合は WaitingMenu、フックの場合は MenuHookPresent を使用します。
- メニュー/選択フォームの場合、マネージャーはタイトルにプロンプ​​トが含​​まれる最初のメニューを選択します (大文字と小文字は区別されません)。 SessionMenu は、名前に選択肢が含まれる最初の項目を選択します。これも大文字と小文字は区別されません。 Blank text is suitable for anyone;数値テキストは名前の一部であり、インデックスではありません。選択が成功すると、応答が送信され、ローカル メニューが閉じます。ワンタイムフックは、選択が成功した後にのみ削除されます。 a permanent hook remains.

<a name="uo-waitmenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-waitmenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ワンタイムメニューフックを3つまで登録できます。

```csharp
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 各ペアは _manager.AddMenuHook(prompt、choice、false) に渡されます。登録されている形式は、2/4/6 引数です。 false は 1 回限りのフックを示します。 AutoMenu/2 つの引数 VendorMenu は定数フックを使用します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

<a name="uo-waitmenu-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- メニューが表示されるまでスクリプトをブロックしません。フックは、メニューが適切な場合にマネージャーによって消費されます。サーバーによる実行結果は返されません。メニューの場合は WaitingMenu、フックの場合は MenuHookPresent を使用します。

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitmenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenuanyany"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(Any,Any)`

**引数:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-ca2bf5c629352996).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](JA-Runtime-Helpers-4#helper-4f492f6405e8fa07): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a name="uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenustringstring"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(String,String)`

**引数:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](JA-Runtime-Helpers-1#helper-1dd638591e5553ef).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a name="uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2--uowaitmenustringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2)` — `UO.WaitMenu(String,String,String,String)`

**引数:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](JA-Runtime-Helpers-2#helper-20cd9b71fe8a3996).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a name="uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2-prompt3-choice3--uowaitmenustringstringstringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3)` — `UO.WaitMenu(String,String,String,String,String,String)`

**引数:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String), `prompt3` (String), `choice3` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](JA-Runtime-Helpers-5#helper-54212fbd911f8ed9).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittextentry"></a>
## UO.WaitTextEntry

[Українська](UO-Topic-menus-context-menus#uo-waittextentry) · [Русский](RU-UO-Topic-menus-context-menus#uo-waittextentry) · [English](EN-UO-Topic-menus-context-menus#uo-waittextentry) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waittextentry) · [Français](FR-UO-Topic-menus-context-menus#uo-waittextentry) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waittextentry) · [Español](ES-UO-Topic-menus-context-menus#uo-waittextentry) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waittextentry) · [日本語](JA-UO-Topic-menus-context-menus#uo-waittextentry) · [한국어](KO-UO-Topic-menus-context-menus#uo-waittextentry)

<a name="uo-waittextentry-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.WaitTextEntry(object? value);
```

現在のガンプの textentry にテキストを書き込もうとします。

<a name="uo-waittextentry-引数"></a>
### 引数

- `value` — テキスト経由 ToString;送信済みとして保存されます。

<a name="uo-waittextentry-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-waittextentry-動作"></a>
### 動作

- ExecuteClientApiCompatibility は SetGumpValue(-1, "textentry", -1, Text(0)) を呼び出します。 key=-1 は通常の null インデックスではありません。書き込みは、gump 実装で既存のフィールドがそのような ID にマップされる場合にのみ可能です。
- 将来のガンプを待たず、プロンプトも開かず、フックも登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index とともに SetGump を使用します。

<a name="uo-waittextentry-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-waittextentry-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.WaitTextEntry");
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在のガンプの textentry にテキストを書き込もうとします。

```csharp
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteClientApiCompatibility は SetGumpValue(-1, "textentry", -1, Text(0)) を呼び出します。 key=-1 は通常の null インデックスではありません。書き込みは、gump 実装で既存のフィールドがそのような ID にマップされる場合にのみ可能です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittextentry-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 将来のガンプを待たず、プロンプトも開かず、フックも登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index とともに SetGump を使用します。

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittextentry-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-waittextentry-uowaittextentryvalue--uowaittextentryany"></a>
#### `UO.WaitTextEntry(value)` — `UO.WaitTextEntry(Any)`

**引数:** `value` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-b7165142cbef3cf4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](JA-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", -1, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "waittextentry": bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitingformenu"></a>
## UO.WaitingForMenu

[Українська](UO-Topic-menus-context-menus#uo-waitingformenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitingformenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitingformenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitingformenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitingformenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitingformenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitingformenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitingformenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitingformenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitingformenu)

<a name="uo-waitingformenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.WaitingForMenu(object? delay);
int UO.WaitingForMenu(object? delay, object? menuCount);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu, object? menuName);
int UO.WaitingForMenu(object? delayValue, object? menuCountValue, object? blockMenuValue, object? menuNameValue, object? skillOrSerial);
```

必要なサーバー メニューの表示数には制限があります。

<a name="uo-waitingformenu-引数"></a>
### 引数

- `delay` — ミリ秒単位の int タイムアウト、負の場合は 0 になります。 0 でもチェックは 1 つ行われます。
- `delayValue` — ミリ秒単位の int タイムアウト、負の場合は 0 になります。 0 でもチェックは 1 つ行われます。
- `menuCount` — オプションの出現数、最小 1;デフォルトは 1 です。メニューの品数ではありません。
- `menuCountValue` — オプションの出現数、最小 1;デフォルトは 1 です。メニューの品数ではありません。
- `blockMenu` — オプションのゼロ以外の数値は、条件が満たされたときにメニューを閉じます。 0 は彼から離れます。
- `blockMenuValue` — オプションのゼロ以外の数値は、条件が満たされたときにメニューを閉じます。 0 は彼から離れます。
- `menuName` - オプションの正確なタイトル、大文字と小文字が区別されます。空の場合は誰でも許可されます。
- `menuNameValue` - オプションの正確なタイトル、大文字と小文字が区別されます。空の場合は誰でも許可されます。
- `skillOrSerial` - オプションの最後の引数: TriggerWaitAction は、最初に serial という名前のスキルまたはオブジェクトを使用できます。デフォルトでは、0 はアクションを実行しません。

<a name="uo-waitingformenu-戻り値"></a>
### 戻り値

数値フラグ int: 1 - 少なくとも menuCount の異なる出現が認識され、最後のものには目的のタイトルが付けられます。 0 - タイムアウト。既存のメニューをすぐにカウントできます。

<a name="uo-waitingformenu-動作"></a>
### 動作

- TriggerWaitAction が GetLastMenuIdentity を読み取った後。新しいアイデンティティによりカウンターが増加します。空の ID は前の ID のメモリをリセットするため、閉じたり再度開いたりした後に同じメニューを再度カウントできます。
- カウント境界は、新しい ID を使用してのみチェックされます。と が一致する場合、blockMenu はメニューを閉じます。チェック間 UO.Wait から 25 ミリ秒。ヘッダーは部分文字列ではなく序数によってチェックされます。

<a name="uo-waitingformenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-waitingformenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.WaitingForMenu(3000);
UO.Print("WaitingForMenu: " + Convert.ToString(result));
```

<a name="uo-waitingformenu-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 必要なサーバー メニューの表示数には制限があります。

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

<a name="uo-waitingformenu-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- TriggerWaitAction が GetLastMenuIdentity を読み取った後。新しいアイデンティティによりカウンターが増加します。空の ID は前の ID のメモリをリセットするため、閉じたり再度開いたりした後に同じメニューを再度カウントできます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

<a name="uo-waitingformenu-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- カウント境界は、新しい ID を使用してのみチェックされます。と が一致する場合、blockMenu はメニューを閉じます。チェック間 UO.Wait から 25 ミリ秒。ヘッダーは部分文字列ではなく序数によってチェックされます。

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitingformenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-waitingformenu-uowaitingformenudelay--uowaitingformenuany"></a>
#### `UO.WaitingForMenu(delay)` — `UO.WaitingForMenu(Any)`

**引数:** `delay` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-C#helper-c266c0e309441c25).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay) => WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount--uowaitingformenuanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount)` — `UO.WaitingForMenu(Any,Any)`

**引数:** `delay` (Any), `menuCount` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-1#helper-1d8ff5e268bceb82).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount) => WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount-blockmenu--uowaitingformenuanyanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount, blockMenu)` — `UO.WaitingForMenu(Any,Any,Any)`

**引数:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-4#helper-4e33d14c3de6e531).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount-blockmenu-menuname--uowaitingformenuanyanyanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount, blockMenu, menuName)` — `UO.WaitingForMenu(Any,Any,Any,Any)`

**引数:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any), `menuName` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-1#helper-16bd62baa91c74d2).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName) => WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelayvalue-menucountvalue-blockmenuvalue-menunamevalue-skillorserial--uowaitingformenuanyanyanyanyany"></a>
#### `UO.WaitingForMenu(delayValue, menuCountValue, blockMenuValue, menuNameValue, skillOrSerial)` — `UO.WaitingForMenu(Any,Any,Any,Any,Any)`

**引数:** `delayValue` (Any), `menuCountValue` (Any), `blockMenuValue` (Any), `menuNameValue` (Any), `skillOrSerial` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-6#helper-60bebe6b17e89fb4).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(delayValue)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `menuNameValue.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](JA-Runtime-Helpers-4#helper-4b34b4cd7f79f627): `TriggerWaitAction(skillOrSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`](JA-Runtime-Helpers-B#helper-b1dc7714eb69ca02): `bridge.GetLastMenuIdentity()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`](JA-Runtime-Helpers-D#helper-de73435894a0a88c): `bridge.GetLastMenuCaption()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](JA-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](JA-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(Math.Min(25, Math.Max(1, delay)))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)

        {

            int delay = Math.Max(0, NumberConversions.ToInt(delayValue));

            int requiredMenuCount = Math.Max(1, NumberConversions.ToInt(menuCountValue));

            bool blockMenu = NumberConversions.ToInt(blockMenuValue) != 0;

            string expectedName = menuNameValue.ToString() ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(delay);

            string previousIdentity = string.Empty;

            int observedMenuCount = 0;



            TriggerWaitAction(skillOrSerial);



            do

            {

                string identity = bridge.GetLastMenuIdentity() ?? string.Empty;

                if (identity.Length == 0)

                {

                    // Reset between server menus so an identical menu opened again

                    // still counts as a new appearance.

                    previousIdentity = string.Empty;

                }

                else if (!identity.Equals(previousIdentity, StringComparison.Ordinal))

                {

                    previousIdentity = identity;

                    observedMenuCount++;

                    string caption = bridge.GetLastMenuCaption() ?? string.Empty;

                    bool nameMatches = expectedName.Length == 0

                        || caption.Equals(expectedName, StringComparison.Ordinal);

                    if (observedMenuCount >= requiredMenuCount && nameMatches)

                    {

                        if (blockMenu)

                            bridge.CloseMenu();

                        return 1;

                    }

                }



                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, delay)));

            }

            while (true);



            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitingmenu"></a>
## UO.WaitingMenu

[Українська](UO-Topic-menus-context-menus#uo-waitingmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitingmenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitingmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitingmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitingmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitingmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitingmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitingmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitingmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitingmenu)

<a name="uo-waitingmenu-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.WaitingMenu();
```

_world.ServerMenus.Snapshot().Length != 0 を読み取ります。

<a name="uo-waitingmenu-引数"></a>
### 引数

パラメータはありません。

<a name="uo-waitingmenu-戻り値"></a>
### 戻り値

数値フラグ int: 1 - ServerMenus には少なくとも 1 つのメニューがありますが、0 - はありません。これはスクリプトを待つのではなく、メニューを持っています。

<a name="uo-waitingmenu-動作"></a>
### 動作

- _world.ServerMenus.Snapshot().Length != 0 を読み取ります。レガシー サーバー メニューは、通常のサーバー ガンプおよびコンテキスト メニューとは別のものです。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="uo-waitingmenu-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-waitingmenu-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.WaitingMenu();
UO.Print("WaitingMenu: " + Convert.ToString(result));
```

<a name="uo-waitingmenu-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- _world.ServerMenus.Snapshot().Length != 0 を読み取ります。

```csharp
UO.Print(UO.WaitingMenu());
```

<a name="uo-waitingmenu-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- _world.ServerMenus.Snapshot().Length != 0 を読み取ります。レガシー サーバー メニューは、通常のサーバー ガンプおよびコンテキスト メニューとは別のものです。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitingmenu-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitingmenu-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-waitingmenu-uowaitingmenu--uowaitingmenu"></a>
#### `UO.WaitingMenu()` — `UO.WaitingMenu()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingMenu`](JA-Runtime-Helpers-6#helper-65f2988ae4ec998c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`](JA-Runtime-Helpers-A#helper-aaf35b54c1fdea1d): `bridge.WaitingMenu()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => bridge.WaitingMenu();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
