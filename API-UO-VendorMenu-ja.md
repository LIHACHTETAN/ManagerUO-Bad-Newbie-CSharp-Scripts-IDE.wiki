# UO.VendorMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

販売者を使用するか、永久 menu hook を登録します。

## 正確な構文

```text
UO.VendorMenu(menu:Any, choice:Any) -> Unit
UO.VendorMenu(vendor:Any) -> Unit
```

## パラメーター

- `vendor` — 1 つの引数を持つ形式: serial/販売者オブジェクトのエイリアス。
- `menu` — 2 つの引数を持つフォーム: タイトルと要素 menu (両方ともテキスト)。これは別の操作です。最初の引数は serial ではありません。
- `choice` — 2 つの引数を持つフォーム: タイトルと要素 menu (両方ともテキスト)。これは別の操作です。最初の引数は serial ではありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 1 つの引数は bridge.UseObject を呼び出します。 2 つの引数は bridge.AddMenuHook(menu,choice,true) を呼び出します。ここで、true は hook 反復可能を意味します。
- 自動的に売買することはありません。メニューを開いて選択する方法はサーバーによって決定されます。登録されたhookはキャンセルされるまで以下の対象メニューに有効です。
- menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

販売者を使用するか、永久 menu hook を登録します。

1 つの引数は bridge.UseObject を呼び出します。 2 つの引数は bridge.AddMenuHook(menu,choice,true) を呼び出します。ここで、true は hook 反復可能を意味します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

1 つの引数は bridge.UseObject を呼び出します。 2 つの引数は bridge.AddMenuHook(menu,choice,true) を呼び出します。ここで、true は hook 反復可能を意味します。

自動的に売買することはありません。メニューを開いて選択する方法はサーバーによって決定されます。登録されたhookはキャンセルされるまで以下の対象メニューに有効です。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `AddMenuHook`.

#### 3. UseObject

自動的に売買することはありません。メニューを開いて選択する方法はサーバーによって決定されます。登録されたhookはキャンセルされるまで以下の対象メニューに有効です。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseObject`.

#### 4. ProcessMenuHooks

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 機能 `ProcessMenuHooks`.

#### 5. TrySelectYokoItem

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 機能 `TrySelectYokoItem`.

#### 6. Select

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

menu/choice 形式では、manager が大文字小文字を無視して prompt をタイトルに含む最初のメニューを選び、SessionMenu が同様に choice を名前に含む最初の項目を選びます。空文字はすべてに一致し、数値文字列は名前の一部で添字ではありません。成功時は応答を送りローカルメニューを閉じます。一回限りの hook は成功後だけ削除し、永続 hook は残します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 機能 `Select`.

自動的に売買することはありません。メニューを開いて選択する方法はサーバーによって決定されます。登録されたhookはキャンセルされるまで以下の対象メニューに有効です。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 販売者を使用するか、永久 menu hook を登録します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 販売者を使用するか、永久 menu hook を登録します。

    # 販売者を使用するか、永久 menu hook を登録します。
    If UO.Exists("lasttarget") Then
        UO.VendorMenu("lasttarget")
    End If
End Sub
```

**パラメーターと実行の説明:**

- 販売者を使用するか、永久 menu hook を登録します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 販売者を使用するか、永久 menu hook を登録します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 1 つの引数は bridge.UseObject を呼び出します。 2 つの引数が呼び出す
    # bridge.AddMenuHook(menu,choice,true)。ここで、true は反復可能な hook を意味します。

    # 1 つの引数は bridge.UseObject を呼び出します。 2 つの引数は bridge.AddMenuHook(menu,choice,true) を呼び出します。ここで、true は hook 反復可能を意味します。
    UO.VendorMenu("Vendor", "Buy")
End Sub
```

**パラメーターと実行の説明:**

- 1 つの引数は bridge.UseObject を呼び出します。 2 つの引数は bridge.AddMenuHook(menu,choice,true) を呼び出します。ここで、true は hook 反復可能を意味します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 販売者を使用するか、永久 menu hook を登録します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 自動的に売買することはありません。メニューを開いて選択する方法はサーバーによって決定されます。
    # 登録されたhookはキャンセルされるまで以下の対象メニューで有効となります。

    # 自動的に売買することはありません。メニューを開いて選択する方法はサーバーによって決定されます。登録されたhookはキャンセルされるまで以下の対象メニューに有効です。
    UO.VendorMenu("Vendor", "Buy")
    UO.Print(UO.MenuHookPresent())
    UO.CancelMenu()
End Sub
```

**パラメーターと実行の説明:**

- 自動的に売買することはありません。メニューを開いて選択する方法はサーバーによって決定されます。登録されたhookはキャンセルされるまで以下の対象メニューに有効です。

---

[ru](API-UO-VendorMenu) · [en](API-UO-VendorMenu-en) · [uk](API-UO-VendorMenu-uk) · [de](API-UO-VendorMenu-de) · [fr](API-UO-VendorMenu-fr) · [it](API-UO-VendorMenu-it) · [es](API-UO-VendorMenu-es) · [zh-tw](API-UO-VendorMenu-zh-tw) · [ja](API-UO-VendorMenu-ja) · [ko](API-UO-VendorMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
