# UO.CancelAllMenuHooks

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

登録されているすべての自動 hooks 古いクライアント サーバー メニューを削除します。

## 正確な構文

```text
UO.CancelAllMenuHooks() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- ClearMenuHooks マネージャーを呼び出します。 AutoMenu および WaitMenu を含む、ワンタイムおよび永続的な選択ルールを削除します。このコマンドは、すでに開いているメニューを閉じません。これにはCloseMenuが使用されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

登録されているすべての自動 hooks 古いクライアント サーバー メニューを削除します。この段階で、`ClearMenuHooks` が呼び出されます。 ClearMenuHooks マネージャーを呼び出します。 AutoMenu および WaitMenu を含む、ワンタイムおよび永続的な選択ルールを削除します。このコマンドは、すでに開いているメニューを閉じません。これにはCloseMenuが使用されます。

```csharp
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ClearMenuHooks

`ClearMenuHooks` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClearMenuHooks`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### hooks をすべて削除します

```vb
# hooks をすべて削除します
#
# 登録されているすべての自動 hooks 古いクライアント サーバー メニューを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 削除はクライアント セット menu hooks 全体に適用されます。

    # 削除はクライアント セット menu hooks 全体に適用されます。
    UO.CancelAllMenuHooks()
END SUB
```

**パラメーターと実行の説明:**

- 削除はクライアント セット menu hooks 全体に適用されます。

### アクションを制限 AutoMenu

```vb
# アクションを制限 AutoMenu
#
# 登録されているすべての自動 hooks 古いクライアント サーバー メニューを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # Hook はすぐに削除されます。今後、一致するメニューは自動的に選択されなくなります。

    # Hook はすぐに削除されます。今後、一致するメニューは自動的に選択されなくなります。
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelAllMenuHooks()
END SUB
```

**パラメーターと実行の説明:**

- Hook はすぐに削除されます。今後、一致するメニューは自動的に選択されなくなります。

### 自動選択を停止してメニューを閉じる

```vb
# 自動選択を停止してメニューを閉じる
#
# 登録されているすべての自動 hooks 古いクライアント サーバー メニューを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 最初のコマンドは hooks を削除します。 2 つ目は、開いている古いメニューを個別にキャンセルします。

    # 最初のコマンドは hooks を削除します。 2 つ目は、開いている古いメニューを個別にキャンセルします。
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**パラメーターと実行の説明:**

- 最初のコマンドは hooks を削除します。 2 つ目は、開いている古いメニューを個別にキャンセルします。

---

[ru](API-UO-CancelAllMenuHooks) · [en](API-UO-CancelAllMenuHooks-en) · [uk](API-UO-CancelAllMenuHooks-uk) · [de](API-UO-CancelAllMenuHooks-de) · [fr](API-UO-CancelAllMenuHooks-fr) · [it](API-UO-CancelAllMenuHooks-it) · [es](API-UO-CancelAllMenuHooks-es) · [zh-tw](API-UO-CancelAllMenuHooks-zh-tw) · [ja](API-UO-CancelAllMenuHooks-ja) · [ko](API-UO-CancelAllMenuHooks-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
