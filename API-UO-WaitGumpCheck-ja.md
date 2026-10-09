# UO.WaitGumpCheck

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在の gump の最大 3 つの checkbox フィールドを変更します。

## 正確な構文

```text
UO.WaitGumpCheck(index:Any, state:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any, index3:Any, state3:Any) -> Unit
```

## パラメーター

- `index` — Integer ID 要素またはゼロインデックス (SetGump と同様)。引数は selector、value のペアで指定します。
- `index2` — Integer ID 要素またはゼロインデックス (SetGump と同様)。引数は selector、value のペアで指定します。
- `index3` — Integer ID 要素またはゼロインデックス (SetGump と同様)。引数は selector、value のペアで指定します。
- `state` — ToString 経由のフィールド値。 Checkbox には、"checked"/"true"/ゼロ以外の数値が含まれます。 textentry はテキストを受け入れます。
- `text` — ToString 経由のフィールド値。 Checkbox には、"checked"/"true"/ゼロ以外の数値が含まれます。 textentry はテキストを受け入れます。
- `state2` — ToString 経由のフィールド値。 Checkbox には、"checked"/"true"/ゼロ以外の数値が含まれます。 textentry はテキストを受け入れます。
- `text2` — ToString 経由のフィールド値。 Checkbox には、"checked"/"true"/ゼロ以外の数値が含まれます。 textentry はテキストを受け入れます。
- `state3` — ToString 経由のフィールド値。 Checkbox には、"checked"/"true"/ゼロ以外の数値が含まれます。 textentry はテキストを受け入れます。
- `text3` — ToString 経由のフィールド値。 Checkbox には、"checked"/"true"/ゼロ以外の数値が含まれます。 textentry はテキストを受け入れます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は、引数をペアで処理し、それぞれに対して SetGumpValue(-1、"checkbox"、selector、value) を呼び出します。登録されたすべてのフォームは、2、4、または 6 引数です。
- Wait という名前は待機を意味するものではありません。将来の gump に対するブロックやキューはありません。フィールドが欠落している場合は、エラーが表示されます。ボタンの応答は送信されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

現在の gump の最大 3 つの checkbox フィールドを変更します。

ExecuteLegacyManualAlias は、引数をペアで処理し、それぞれに対して SetGumpValue(-1、"checkbox"、selector、value) を呼び出します。登録されたすべてのフォームは、2、4、または 6 引数です。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias は、引数をペアで処理し、それぞれに対して SetGumpValue(-1、"checkbox"、selector、value) を呼び出します。登録されたすべてのフォームは、2、4、または 6 引数です。

Wait という名前は待機を意味するものではありません。将来の gump に対するブロックやキューはありません。フィールドが欠落している場合は、エラーが表示されます。ボタンの応答は送信されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Wait という名前は待機を意味するものではありません。将来の gump に対するブロックやキューはありません。フィールドが欠落している場合は、エラーが表示されます。ボタンの応答は送信されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TrySetGumpValueUnsafe`.

Wait という名前は待機を意味するものではありません。将来の gump に対するブロックやキューはありません。フィールドが欠落している場合は、エラーが表示されます。ボタンの応答は送信されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 現在の gump の最大 3 つの checkbox フィールドを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 現在の gump の最大 3 つの checkbox フィールドを変更します。

    # 現在の gump の最大 3 つの checkbox フィールドを変更します。
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 現在の gump の最大 3 つの checkbox フィールドを変更します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 現在の gump の最大 3 つの checkbox フィールドを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は引数をペアにして呼び出し、SetGumpValue(-1,
    # "checkbox"、selector、value）。登録されたすべてのフォームは、2、4、または 6 引数です。

    # ExecuteLegacyManualAlias は、引数をペアで処理し、それぞれに対して SetGumpValue(-1、"checkbox"、selector、value) を呼び出します。登録されたすべてのフォームは、2、4、または 6 引数です。
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1, 1, 0)
    End If
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は、引数をペアで処理し、それぞれに対して SetGumpValue(-1、"checkbox"、selector、value) を呼び出します。登録されたすべてのフォームは、2、4、または 6 引数です。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 現在の gump の最大 3 つの checkbox フィールドを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Wait という名前は待機を意味するものではありません。将来の gump に対するブロックやキューはありません。いつ
    # フィールドがない場合は、エラーが表示されます。ボタンの応答は送信されません。

    # Wait という名前は待機を意味するものではありません。将来の gump に対するブロックやキューはありません。フィールドが欠落している場合は、エラーが表示されます。ボタンの応答は送信されません。
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1, 1, 0, 2, 1)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Wait という名前は待機を意味するものではありません。将来の gump に対するブロックやキューはありません。フィールドが欠落している場合は、エラーが表示されます。ボタンの応答は送信されません。

---

[ru](API-UO-WaitGumpCheck) · [en](API-UO-WaitGumpCheck-en) · [uk](API-UO-WaitGumpCheck-uk) · [de](API-UO-WaitGumpCheck-de) · [fr](API-UO-WaitGumpCheck-fr) · [it](API-UO-WaitGumpCheck-it) · [es](API-UO-WaitGumpCheck-es) · [zh-tw](API-UO-WaitGumpCheck-zh-tw) · [ja](API-UO-WaitGumpCheck-ja) · [ko](API-UO-WaitGumpCheck-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
