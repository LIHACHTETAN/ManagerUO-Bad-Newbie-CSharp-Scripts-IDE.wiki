# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

コンテキスト メニュー項目の 1 回限りの選択を登録します。

## 正確な構文

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## パラメーター

- `MenuID` — Serial メニュー オブジェクト、uint にキャスト。 0 はあらゆる serial に適合します。これはserver gump IDではありません。
- `EntryNumber` — 0 から始まる項目の添字です。負数は保留中の context hook を無効にします。 0..GetArrayLength(UO.GetContextMenu())-1.

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge は、_contextMenuSerial/_contextMenuEntry が格納される _manager.SetContextMenuHook にデータを送信します。 ProcessMenuHooks ハンドラーは、既存の一致する context menu を待機しています。
- SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこの setter によって要求されていません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

コンテキスト メニュー項目の 1 回限りの選択を登録します。

Bridge は、_contextMenuSerial/_contextMenuEntry が格納される _manager.SetContextMenuHook にデータを送信します。 ProcessMenuHooks ハンドラーは、既存の一致する context menu を待機しています。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge は、_contextMenuSerial/_contextMenuEntry が格納される _manager.SetContextMenuHook にデータを送信します。 ProcessMenuHooks ハンドラーは、既存の一致する context menu を待機しています。

SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこの setter によって要求されていません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetContextMenuHook`.

#### 3. SetContextMenuHook

SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこの setter によって要求されていません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこの setter によって要求されていません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 機能 `SetContextMenuHook`.

#### 4. ProcessMenuHooks

SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこの setter によって要求されていません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 機能 `ProcessMenuHooks`.

SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこの setter によって要求されていません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# コンテキスト メニュー項目の 1 回限りの選択を登録します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # コンテキスト メニュー項目の 1 回限りの選択を登録します。

    # コンテキスト メニュー項目の 1 回限りの選択を登録します。
    UO.SetContextMenuHook(0, 0)
End Sub
```

**パラメーターと実行の説明:**

- コンテキスト メニュー項目の 1 回限りの選択を登録します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# コンテキスト メニュー項目の 1 回限りの選択を登録します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はデータを _manager.SetContextMenuHook に送信し、そこに保存されます
    # _contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks ハンドラーは既存の一致を待機しています
    # context menu.

    # Bridge は、_contextMenuSerial/_contextMenuEntry が格納される _manager.SetContextMenuHook にデータを送信します。 ProcessMenuHooks ハンドラーは、既存の一致する context menu を待機しています。
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**パラメーターと実行の説明:**

- Bridge は、_contextMenuSerial/_contextMenuEntry が格納される _manager.SetContextMenuHook にデータを送信します。 ProcessMenuHooks ハンドラーは、既存の一致する context menu を待機しています。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# コンテキスト メニュー項目の 1 回限りの選択を登録します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこの setter によって要求されていません:
    # RequestContextMenuを別途使用してください。呼び出し自体はサーバーをブロックしたり確認したりしません
    # アクション。

    # SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこの setter によって要求されていません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**パラメーターと実行の説明:**

- SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこの setter によって要求されていません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
