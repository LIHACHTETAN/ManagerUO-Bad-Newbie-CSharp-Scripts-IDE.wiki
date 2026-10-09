# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

`UO.GetGumpInfo` によって使用されるローカル除外リストに数値 ID gump を追加します。

## 正確な構文

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## パラメーター

- `ID` — 数値 ID gump。`UO.GetGumpInfo` を返します。

## 戻り値

`Unit`。 ID を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

## 動作

- リストは現在の状態 BASIC runtime に保存されます。現在の gump の ID が一致する場合、後続の `UO.GetGumpInfo(index)` は空の配列を返します。このコマンドは、gump を閉じたり、表示されるウィンドウのリストを変更したりしません。 `UO.ClearGumpsIgnore()` は、ID と serial の両方の例外をクリアします。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

`UO.GetGumpInfo` によって使用されるローカル除外リストに数値 ID gump を追加します。 `IgnoredGumpIds` のステータスが読み取られるか変更されます。リストは現在の状態 BASIC runtime に保存されます。現在の gump の ID が一致する場合、後続の `UO.GetGumpInfo(index)` は空の配列を返します。このコマンドは、gump を閉じず、表示されているウィンドウのリストを変更しません。 `UO.ClearGumpsIgnore()` は、ID と serial の両方の例外をクリアします。

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンド結果: `Unit`。 ID を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。


## 使用例

### UO.GetGumpInfoの結果からID 123を持つgumpを除外します。

```vb
# UO.GetGumpInfoの結果からID 123を持つgumpを除外します。
#
# `UO.GetGumpInfo` によって使用されるローカル除外リストに数値 ID gump を追加します。
#
# `Unit`。 ID を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

SUB Main()
    # UO.GetGumpInfoの結果からID 123を持つgumpを除外します。

    # UO.GetGumpInfoの結果からID 123を持つgumpを除外します。
    UO.AddGumpIgnoreByID(123)
END SUB
```

**パラメーターと実行の説明:**

- UO.GetGumpInfoの結果からID 123を持つgumpを除外します。

### 例外を追加する前に、ID を変数に格納します。

```vb
# 例外を追加する前に、ID を変数に格納します。
#
# `UO.GetGumpInfo` によって使用されるローカル除外リストに数値 ID gump を追加します。
#
# `Unit`。 ID を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

SUB Main()
    # 例外を追加する前に、ID を変数に格納します。

    # 例外を追加する前に、ID を変数に格納します。
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**パラメーターと実行の説明:**

- 例外を追加する前に、ID を変数に格納します。

### ID を追加します。各例外は GetGumpInfo に影響します。

```vb
# ID を追加します。各例外は GetGumpInfo に影響します。
#
# `UO.GetGumpInfo` によって使用されるローカル除外リストに数値 ID gump を追加します。
#
# `Unit`。 ID を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

SUB Main()
    # ID を追加します。各例外は GetGumpInfo に影響します。

    # ID を追加します。各例外は GetGumpInfo に影響します。
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**パラメーターと実行の説明:**

- ID を追加します。各例外は GetGumpInfo に影響します。

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
