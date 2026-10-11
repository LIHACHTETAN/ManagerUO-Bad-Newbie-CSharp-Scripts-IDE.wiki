[Українська](API-UO-WaitMenu) · [Русский](RU-API-UO-WaitMenu) · [English](EN-API-UO-WaitMenu) · [Deutsch](DE-API-UO-WaitMenu) · [Français](FR-API-UO-WaitMenu) · [Italiano](IT-API-UO-WaitMenu) · [Español](ES-API-UO-WaitMenu) · [繁體中文](ZH-TW-API-UO-WaitMenu) · [日本語](JA-API-UO-WaitMenu) · [한국어](KO-API-UO-WaitMenu)

# UO.WaitMenu

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

ワンタイムメニューフックを3つまで登録できます。

## 引数

- `prompt` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `MenuCaption` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `prompt1` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `prompt2` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `prompt3` — サーバーメニューのタイトルテンプレート文字列。ペアはヘッダー、要素の順に渡されます。
- `choice` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。
- `ElementCaption` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。
- `choice1` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。
- `choice2` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。
- `choice3` — 対応するヘッダーの要素を選択するための行。 ID 通常のガンプ ボタンではありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 各ペアは _manager.AddMenuHook(prompt、choice、false) に渡されます。登録されている形式は、2/4/6 引数です。 false は 1 回限りのフックを示します。 AutoMenu/2 つの引数 VendorMenu は定数フックを使用します。
- メニューが表示されるまでスクリプトをブロックしません。フックは、メニューが適切な場合にマネージャーによって消費されます。サーバーによる実行結果は返されません。メニューの場合は WaitingMenu、フックの場合は MenuHookPresent を使用します。
- メニュー/選択フォームの場合、マネージャーはタイトルにプロンプ​​トが含​​まれる最初のメニューを選択します (大文字と小文字は区別されません)。 SessionMenu は、名前に選択肢が含まれる最初の項目を選択します。これも大文字と小文字は区別されません。 Blank text is suitable for anyone;数値テキストは名前の一部であり、インデックスではありません。選択が成功すると、応答が送信され、ローカル メニューが閉じます。ワンタイムフックは、選択が成功した後にのみ削除されます。 a permanent hook remains.

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ワンタイムメニューフックを3つまで登録できます。

```csharp
UO.WaitMenu("Craft", "Tools");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 各ペアは _manager.AddMenuHook(prompt、choice、false) に渡されます。登録されている形式は、2/4/6 引数です。 false は 1 回限りのフックを示します。 AutoMenu/2 つの引数 VendorMenu は定数フックを使用します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- メニューが表示されるまでスクリプトをブロックしません。フックは、メニューが適切な場合にマネージャーによって消費されます。サーバーによる実行結果は返されません。メニューの場合は WaitingMenu、フックの場合は MenuHookPresent を使用します。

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```
