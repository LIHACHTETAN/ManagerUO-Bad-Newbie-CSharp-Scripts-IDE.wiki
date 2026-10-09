# UO.WaitMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ワンタイムmenu hooksを3つまで登録できます。

## 正確な構文

```text
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
UO.WaitMenu(prompt:String, choice:String) -> Unit
```

## パラメーター

- `prompt` — ヘッダー テンプレート行 server menu。ペアはヘッダー、要素の順に渡されます。
- `MenuCaption` — ヘッダー テンプレート行 server menu。ペアはヘッダー、要素の順に渡されます。
- `prompt1` — ヘッダー テンプレート行 server menu。ペアはヘッダー、要素の順に渡されます。
- `prompt2` — ヘッダー テンプレート行 server menu。ペアはヘッダー、要素の順に渡されます。
- `prompt3` — ヘッダー テンプレート行 server menu。ペアはヘッダー、要素の順に渡されます。
- `choice` — 対応するヘッダーの要素選択行。通常のgumpのIDボタンではありません。
- `ElementCaption` — 対応するヘッダーの要素選択行。通常のgumpのIDボタンではありません。
- `choice1` — 対応するヘッダーの要素選択行。通常のgumpのIDボタンではありません。
- `choice2` — 対応するヘッダーの要素選択行。通常のgumpのIDボタンではありません。
- `choice3` — 対応するヘッダーの要素選択行。通常のgumpのIDボタンではありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 各ペアは _manager.AddMenuHook(prompt、choice、false) として送信されます。登録されている形式は 2/4/6 引数です。 false は使い捨て hook を示します。 AutoMenu/2 引数 VendorMenu は定数 hook を使用します。
- メニューが表示されるまでスクリプトをブロックしません。 Hook はマネージャーによって適切なメニューに費やされます。サーバーによる実行結果は返されません。メニューを表示するには、hooks ～ MenuHookPresent の場合は WaitingMenu を使用します。
- menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitMenu

ワンタイムmenu hooksを3つまで登録できます。

各ペアは _manager.AddMenuHook(prompt、choice、false) として送信されます。登録されている形式は 2/4/6 引数です。 false は使い捨て hook を示します。 AutoMenu/2 引数 VendorMenu は定数 hook を使用します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitMenu`.

#### 2. WaitMenu

各ペアは _manager.AddMenuHook(prompt、choice、false) として送信されます。登録されている形式は 2/4/6 引数です。 false は使い捨て hook を示します。 AutoMenu/2 引数 VendorMenu は定数 hook を使用します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitMenu`.

#### 3. ProcessMenuHooks

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 機能 `ProcessMenuHooks`.

#### 4. TrySelectYokoItem

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 機能 `TrySelectYokoItem`.

#### 5. Select

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 機能 `Select`.

メニューが表示されるまでスクリプトをブロックしません。 Hook はマネージャーによって適切なメニューに費やされます。サーバーによる実行結果は返されません。メニューを表示するには、hooks ～ MenuHookPresent の場合は WaitingMenu を使用します。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ワンタイムmenu hooksを3つまで登録できます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ワンタイムmenu hooksを3つまで登録できます。

    # ワンタイムmenu hooksを3つまで登録できます。
    UO.WaitMenu("Craft", "Tools")
End Sub
```

**パラメーターと実行の説明:**

- ワンタイムmenu hooksを3つまで登録できます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ワンタイムmenu hooksを3つまで登録できます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 各ペアは _manager.AddMenuHook(prompt、choice、false) として送信されます。登録フォーム -
    # 2/4/6 引数。 false は 1 回限りの hook を表します。 AutoMenu/2 引数 VendorMenu
    # 定数 hook を使用します。

    # 各ペアは _manager.AddMenuHook(prompt、choice、false) として送信されます。登録されている形式は 2/4/6 引数です。 false は使い捨て hook を示します。 AutoMenu/2 引数 VendorMenu は定数 hook を使用します。
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel")
End Sub
```

**パラメーターと実行の説明:**

- 各ペアは _manager.AddMenuHook(prompt、choice、false) として送信されます。登録されている形式は 2/4/6 引数です。 false は使い捨て hook を示します。 AutoMenu/2 引数 VendorMenu は定数 hook を使用します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ワンタイムmenu hooksを3つまで登録できます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # メニューが表示されるまでスクリプトをブロックしません。 Hook はマネージャーによって適切なメニューに費やされます。
    # サーバーによる実行結果は返されません。メニューを表示するには、WaitingMenu を使用します。
    # hooks — MenuHookPresent.

    # メニューが表示されるまでスクリプトをブロックしません。 Hook はマネージャーによって適切なメニューに費やされます。サーバーによる実行結果は返されません。メニューを表示するには、hooks ～ MenuHookPresent の場合は WaitingMenu を使用します。
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**パラメーターと実行の説明:**

- メニューが表示されるまでスクリプトをブロックしません。 Hook はマネージャーによって適切なメニューに費やされます。サーバーによる実行結果は返されません。メニューを表示するには、hooks ～ MenuHookPresent の場合は WaitingMenu を使用します。

---

[ru](API-UO-WaitMenu) · [en](API-UO-WaitMenu-en) · [uk](API-UO-WaitMenu-uk) · [de](API-UO-WaitMenu-de) · [fr](API-UO-WaitMenu-fr) · [it](API-UO-WaitMenu-it) · [es](API-UO-WaitMenu-es) · [zh-tw](API-UO-WaitMenu-zh-tw) · [ja](API-UO-WaitMenu-ja) · [ko](API-UO-WaitMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
