# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

既存のサーバー gump のフィールドを変更します。

## 正確な構文

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## パラメーター

- `gumpId` — 4 つの引数形式のみ: serial/id またはゼロ インデックス gump。 -1 - 選択/最後の gump を 3 つ使用するフォーム。
- `identifier` — 文字列 "checkbox"、"radio"、または "textentry"、大文字と小文字は重要ではありません。サポートされていない名前を指定してもフィールドは変更されません。
- `key` — Integer: 最初の LocalSerial/ID 要素、次に指定されたタイプの要素間のゼロ インデックス。要素がありません - エラー メッセージ。
- `stateValue` — checkbox/radio の場合: "checked"、"true" は大文字と小文字が区別されない、またはゼロ以外が認識されます Integer には以下が含まれます。もう一方はオフになります。 textentry の場合 - すべてのテキストは ToString 経由で送信されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- SetGumpValue は TrySetGumpValue を呼び出します。 0 がメッセージを表示するとき。既存の gump のローカル フィールドを変更し、新しいウィンドウを待機する hook を登録しません。
- checkbox/textentry を変更しても、それ自体はサーバーに応答を送信しません。応答するには、SendGumpSelect/WaitGump 経由でボタンを選択します。ラジオ ボタンは別のビューで処理されます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SetGump

既存のサーバー gump のフィールドを変更します。

SetGumpValue は TrySetGumpValue を呼び出します。 0 がメッセージを表示するとき。既存の gump のローカル フィールドを変更し、新しいウィンドウを待機する hook を登録しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SetGump`.

#### 2. SetGumpValue

SetGumpValue は TrySetGumpValue を呼び出します。 0 がメッセージを表示するとき。既存の gump のローカル フィールドを変更し、新しいウィンドウを待機する hook を登録しません。

checkbox/textentry を変更しても、それ自体はサーバーに応答を送信しません。応答するには、SendGumpSelect/WaitGump 経由でボタンを選択します。ラジオ ボタンは別のビューで処理されます。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

checkbox/textentry を変更しても、それ自体はサーバーに応答を送信しません。応答するには、SendGumpSelect/WaitGump 経由でボタンを選択します。ラジオ ボタンは別のビューで処理されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TrySetGumpValueUnsafe`.

checkbox/textentry を変更しても、それ自体はサーバーに応答を送信しません。応答するには、SendGumpSelect/WaitGump 経由でボタンを選択します。ラジオ ボタンは別のビューで処理されます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 既存のサーバー gump のフィールドを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 既存のサーバー gump のフィールドを変更します。

    # 既存のサーバー gump のフィールドを変更します。
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 既存のサーバー gump のフィールドを変更します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 既存のサーバー gump のフィールドを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # SetGumpValue は TrySetGumpValue を呼び出します。 0 がメッセージを表示するとき。すでにローカルフィールドを変更しています
    # 既存の gump は登録されず、新しいウィンドウを待機している hook は登録されません。

    # SetGumpValue は TrySetGumpValue を呼び出します。 0 がメッセージを表示するとき。既存の gump のローカル フィールドを変更し、新しいウィンドウを待機する hook を登録しません。
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**パラメーターと実行の説明:**

- SetGumpValue は TrySetGumpValue を呼び出します。 0 がメッセージを表示するとき。既存の gump のローカル フィールドを変更し、新しいウィンドウを待機する hook を登録しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 既存のサーバー gump のフィールドを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # checkbox/textentry を変更しても、それ自体はサーバーに応答を送信しません。答えるには、選択してください
    # SendGumpSelect/WaitGump経由のボタン。ラジオ ボタンは別のビューで処理されます。

    # checkbox/textentry を変更しても、それ自体はサーバーに応答を送信しません。応答するには、SendGumpSelect/WaitGump 経由でボタンを選択します。ラジオ ボタンは別のビューで処理されます。
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**パラメーターと実行の説明:**

- checkbox/textentry を変更しても、それ自体はサーバーに応答を送信しません。応答するには、SendGumpSelect/WaitGump 経由でボタンを選択します。ラジオ ボタンは別のビューで処理されます。

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
