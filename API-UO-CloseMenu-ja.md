# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

CancelForYoko を介して、アクティブな古いサーバー メニューをすべてキャンセルします。

## 正確な構文

```text
UO.CloseMenu() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- スナップショット ServerMenus を反復処理し、各モデルを破棄します。自動 menu hooks は削除されず、ランダムな gump/interface ウィンドウは閉じられません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

CancelForYoko を介して、アクティブな古いサーバー メニューをすべてキャンセルします。この段階で、`CloseMenu` が呼び出されます。スナップショット ServerMenus を反復処理し、各モデルを破棄します。自動 menu hooks は削除されず、ランダムな gump/interface ウィンドウは閉じられません。

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

`CloseMenu` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CloseMenu`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 開いているメニューをキャンセルする

```vb
# 開いているメニューをキャンセルする
#
# CancelForYoko を介して、アクティブな古いサーバー メニューをすべてキャンセルします。
#
# Unit - 戻り値はありません。

SUB Main()
    # キャンセルは旧MenuGump/サーバーメニューに適用されます。

    # キャンセルは旧MenuGump/サーバーメニューに適用されます。
    UO.CloseMenu()
END SUB
```

**パラメーターと実行の説明:**

- キャンセルは旧MenuGump/サーバーメニューに適用されます。

### hooks を削除し、メニューをキャンセルします

```vb
# hooks を削除し、メニューをキャンセルします
#
# CancelForYoko を介して、アクティブな古いサーバー メニューをすべてキャンセルします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 自動選択と開いたメニューは別のコマンドで処理されます。

    # 自動選択と開いたメニューは別のコマンドで処理されます。
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**パラメーターと実行の説明:**

- 自動選択と開いたメニューは別のコマンドで処理されます。

### 閲覧後のキャンセル

```vb
# 閲覧後のキャンセル
#
# CancelForYoko を介して、アクティブな古いサーバー メニューをすべてキャンセルします。
#
# Unit - 戻り値はありません。

SUB Main()
    # メニューをキャンセルした後でも、リストのスナップショットは items に保存されます。

    # メニューをキャンセルした後でも、リストのスナップショットは items に保存されます。
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**パラメーターと実行の説明:**

- メニューをキャンセルした後でも、リストのスナップショットは items に保存されます。

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
