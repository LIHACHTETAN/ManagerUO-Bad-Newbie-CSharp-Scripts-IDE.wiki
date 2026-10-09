# UO.AutoMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

永続的な menu hook を登録します。適切な署名を持つサーバー メニューが表示されると、クライアントは適切な項目を選択します。この呼び出しではメニューは開かず、メニューを同期的に待機しません。

## 正確な構文

```text
UO.AutoMenu(prompt:Any, choice:Any) -> Unit
```

## パラメーター

- `prompt` — サーバーメニュータイトルの部分文字列。
- `choice` — メニュー項目署名の部分文字列。

## 戻り値

`Unit`。この呼び出しでは、hook が記録されるだけで、メニューが見つかったかどうか、または項目が正常に選択されたかどうかは報告されません。

## 動作

- クライアントが更新されるたびに、hook はまだ閉じられていない、タイトルに `prompt` が含まれるサーバー メニューを探します。署名に `choice` が含まれるアイテムが見つかった場合、クライアントはそれを選択します。 Hook は選択後も登録されたままとなるため、以降の一致メニューでも機能します。 hooks から `UO.CancelMenu()` まで削除できます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

永続的な menu hook を登録します。適切な署名を持つサーバー メニューが表示されると、クライアントは適切な項目を選択します。この呼び出しではメニューは開かず、メニューを同期的に待機しません。この段階で、`AddMenuHook` が呼び出されます。クライアントが更新されるたびに、hook は、タイトルに `prompt` が含まれる、まだ閉じられていないサーバー メニューを探します。署名に `choice` が含まれる項目が見つかった場合、クライアントはそれを選択します。 Hook は選択後も登録されたままとなるため、以降の適切なメニューで動作します。 hooks から `UO.CancelMenu()` まで削除できます。

```csharp
case "automenu":
                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

`AddMenuHook` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`AddMenuHook` が呼び出されます。

```csharp
public void AddMenuHook(string caption, string item, bool persistent) => Invoke(() => _manager.AddMenuHook(caption, item, persistent));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `AddMenuHook`.

外部コマンド結果: `Unit`。この呼び出しでは、hook が記録されるだけで、メニューが見つかったかどうか、または項目が正常に選択されたかどうかは報告されません。


## 使用例

### タイトル "Choose material" のメニューが表示されるまで待ち、テキスト "Copper" の項目を選択します。

```vb
# タイトル "Choose material" のメニューが表示されるまで待ち、テキスト "Copper" の項目を選択します。
#
# 永続的な menu hook を登録します。適切な署名を持つサーバー
# メニューが表示されると、クライアントは適切な項目を選択します。この呼び出しではメニューは開かず、メニューを同期的に待機しません。
#
# `Unit`。この呼び出しでは、hook が記録されるだけで、メニューが見つかったかどうか、または項目が正常に選択されたかどうかは報告されません。

SUB Main()
    # タイトル "Choose material" のメニューが表示されるまで待ち、テキスト "Copper" の項目を選択します。

    # タイトル "Choose material" のメニューが表示されるまで待ち、テキスト "Copper" の項目を選択します。
    UO.AutoMenu('Choose material', 'Copper')
END SUB
```

**パラメーターと実行の説明:**

- タイトル "Choose material" のメニューが表示されるまで待ち、テキスト "Copper" の項目を選択します。

### 部分文字列は大文字と小文字を区別せずに比較されます。 hook は、後続の一致するメニューにも適用されます。

```vb
# 部分文字列は大文字と小文字を区別せずに比較されます。 hook は、後続の一致するメニューにも適用されます。
#
# 永続的な menu hook を登録します。適切な署名を持つサーバー
# メニューが表示されると、クライアントは適切な項目を選択します。この呼び出しではメニューは開かず、メニューを同期的に待機しません。
#
# `Unit`。この呼び出しでは、hook が記録されるだけで、メニューが見つかったかどうか、または項目が正常に選択されたかどうかは報告されません。

SUB Main()
    # 部分文字列は大文字と小文字を区別せずに比較されます。 hook は、後続の一致するメニューにも適用されます。

    # 部分文字列は大文字と小文字を区別せずに比較されます。 hook は、後続の一致するメニューにも適用されます。
    VAR menuCaption = 'choose color'
    VAR itemCaption = 'blue'
    UO.AutoMenu(menuCaption, itemCaption)
END SUB
```

**パラメーターと実行の説明:**

- 部分文字列は大文字と小文字を区別せずに比較されます。 hook は、後続の一致するメニューにも適用されます。

### このタスクの期間中 hook を登録し、その後、このクライアントのすべての hooks を削除します。

```vb
# このタスクの期間中 hook を登録し、その後、このクライアントのすべての hooks を削除します。
#
# 永続的な menu hook を登録します。適切な署名を持つサーバー
# メニューが表示されると、クライアントは適切な項目を選択します。この呼び出しではメニューは開かず、メニューを同期的に待機しません。
#
# `Unit`。この呼び出しでは、hook が記録されるだけで、メニューが見つかったかどうか、または項目が正常に選択されたかどうかは報告されません。

SUB Main()
    # このタスクの期間中 hook を登録し、その後、このクライアントのすべての hooks を削除します。
    # メニューが表示される前に、他のスクリプト アクションを実行できます。

    # このタスクの期間中 hook を登録し、その後、このクライアントのすべての hooks を削除します。
    UO.AutoMenu('Choose material', 'Iron')
    # メニューが表示される前に、他のスクリプト アクションを実行できます。
    UO.CancelMenu()
END SUB
```

**パラメーターと実行の説明:**

- このタスクの期間中 hook を登録し、その後、このクライアントのすべての hooks を削除します。
- メニューが表示される前に、他のスクリプト アクションを実行できます。

---

[ru](API-UO-AutoMenu) · [en](API-UO-AutoMenu-en) · [uk](API-UO-AutoMenu-uk) · [de](API-UO-AutoMenu-de) · [fr](API-UO-AutoMenu-fr) · [it](API-UO-AutoMenu-it) · [es](API-UO-AutoMenu-es) · [zh-tw](API-UO-AutoMenu-zh-tw) · [ja](API-UO-AutoMenu-ja) · [ko](API-UO-AutoMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
