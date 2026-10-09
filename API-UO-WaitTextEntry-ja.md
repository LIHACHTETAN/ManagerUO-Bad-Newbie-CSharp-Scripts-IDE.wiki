# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在の gump の textentry にテキストを書き込もうとします。

## 正確な構文

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## パラメーター

- `Value` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteClientApiCompatibility は SetGumpValue(-1、"textentry"、-1、Text(0)) を呼び出します。 key=-1 は通常の null インデックスではありません。書き込みは、既存のフィールドが gump 実装でそのような ID にマップされる場合にのみ可能です。
- 将来の gump は待機せず、prompt をオープンせず、hook を登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index を指定して SetGump を使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

現在の gump の textentry にテキストを書き込もうとします。

ExecuteClientApiCompatibility は SetGumpValue(-1、"textentry"、-1、Text(0)) を呼び出します。 key=-1 は通常の null インデックスではありません。書き込みは、既存のフィールドが gump 実装でそのような ID にマップされる場合にのみ可能です。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility は SetGumpValue(-1、"textentry"、-1、Text(0)) を呼び出します。 key=-1 は通常の null インデックスではありません。書き込みは、既存のフィールドが gump 実装でそのような ID にマップされる場合にのみ可能です。

将来の gump は待機せず、prompt をオープンせず、hook を登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index を指定して SetGump を使用します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

将来の gump は待機せず、prompt をオープンせず、hook を登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index を指定して SetGump を使用します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TrySetGumpValueUnsafe`.

将来の gump は待機せず、prompt をオープンせず、hook を登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index を指定して SetGump を使用します。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 現在の gump の textentry にテキストを書き込もうとします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 現在の gump の textentry にテキストを書き込もうとします。

    # 現在の gump の textentry にテキストを書き込もうとします。
    UO.WaitTextEntry("Example")
End Sub
```

**パラメーターと実行の説明:**

- 現在の gump の textentry にテキストを書き込もうとします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 現在の gump の textentry にテキストを書き込もうとします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteClientApiCompatibility は SetGumpValue(-1、"textentry"、-1、Text(0)) を呼び出します。 key=-1ではありません
    # は通常のゼロインデックスです: 既存のフィールドが存在する場合にのみ書き込みが可能です
    # gump 実装では、そのような ID にマップされます。

    # ExecuteClientApiCompatibility は SetGumpValue(-1、"textentry"、-1、Text(0)) を呼び出します。 key=-1 は通常の null インデックスではありません。書き込みは、既存のフィールドが gump 実装でそのような ID にマップされる場合にのみ可能です。
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**パラメーターと実行の説明:**

- ExecuteClientApiCompatibility は SetGumpValue(-1、"textentry"、-1、Text(0)) を呼び出します。 key=-1 は通常の null インデックスではありません。書き込みは、既存のフィールドが gump 実装でそのような ID にマップされる場合にのみ可能です。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 現在の gump の textentry にテキストを書き込もうとします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 将来の gump は待機せず、prompt をオープンせず、hook を登録しません。該当するフィールドがない場合は、
    # SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index を指定して SetGump を使用します。

    # 将来の gump は待機せず、prompt をオープンせず、hook を登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index を指定して SetGump を使用します。
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**パラメーターと実行の説明:**

- 将来の gump は待機せず、prompt をオープンせず、hook を登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index を指定して SetGump を使用します。

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
