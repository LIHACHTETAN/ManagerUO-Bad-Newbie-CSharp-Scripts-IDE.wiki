# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のローカル コンテキスト メニュー モデルを削除します。

## 正確な構文

```text
UO.ClearContextMenu() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- モデルがある場合は、ServerMenus.Context から Dispose を呼び出します。次のリクエストの後に新しいサーバー メニューが表示される場合があります。これはCloseMenuではありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

現在のローカル コンテキスト メニュー モデルを削除します。この段階で、`ClearContextMenu` が呼び出されます。モデルがある場合は、ServerMenus.Context から Dispose を呼び出します。次のリクエストの後に新しいサーバー メニューが表示される場合があります。これはCloseMenuではありません。

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

`ClearContextMenu` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClearContextMenu`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### クリア状態

```vb
# クリア状態
#
# 現在のローカル コンテキスト メニュー モデルを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 現在のローカル コンテキスト メニュー モデルを削除します。

    # 現在のローカル コンテキスト メニュー モデルを削除します。
    UO.ClearContextMenu()
END SUB
```

**パラメーターと実行の説明:**

- 現在のローカル コンテキスト メニュー モデルを削除します。

### セットアップ後クリア

```vb
# セットアップ後クリア
#
# 現在のローカル コンテキスト メニュー モデルを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # スナップショットの読み取り後にローカル コンテキスト メニューを削除します。

    # スナップショットの読み取り後にローカル コンテキスト メニューを削除します。
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**パラメーターと実行の説明:**

- スナップショットの読み取り後にローカル コンテキスト メニューを削除します。

### 再洗浄

```vb
# 再洗浄
#
# 現在のローカル コンテキスト メニュー モデルを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 空のセットをクリアすることは許容され、新しい設定は作成されません。

    # 空のセットをクリアすることは許容され、新しい設定は作成されません。
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**パラメーターと実行の説明:**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
