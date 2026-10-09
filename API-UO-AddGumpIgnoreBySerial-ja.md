# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

`UO.GetGumpInfo` によって使用されるローカル除外リストに serial gump を追加します。

## 正確な構文

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## パラメーター

- `Serial` — 数値 serial gump。`UO.GetGumpInfo` を返します。

## 戻り値

`Unit`。 serial を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

## 動作

- リストは現在の状態 BASIC runtime に保存されます。現在の gump の serial が一致する場合、後続の `UO.GetGumpInfo(index)` は空の配列を返します。このコマンドは、gump を閉じたり、表示されるウィンドウのリストを変更したりしません。 `UO.ClearGumpsIgnore()` は、serial と ID の両方の例外をクリアします。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

`UO.GetGumpInfo` によって使用されるローカル除外リストに serial gump を追加します。 `IgnoredGumpSerials` のステータスが読み取られるか変更されます。リストは現在の状態 BASIC runtime に保存されます。現在の gump の serial が一致する場合、後続の `UO.GetGumpInfo(index)` は空の配列を返します。このコマンドは、gump を閉じず、表示されているウィンドウのリストを変更しません。 `UO.ClearGumpsIgnore()` は、serial と ID の両方の例外をクリアします。

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンド結果: `Unit`。 serial を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。


## 使用例

### UO.GetGumpInfoの結果からserial 1073741824を持つgumpを除外します。

```vb
# UO.GetGumpInfoの結果からserial 1073741824を持つgumpを除外します。
#
# `UO.GetGumpInfo` によって使用されるローカル除外リストに serial gump を追加します。
#
# `Unit`。 serial を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

SUB Main()
    # UO.GetGumpInfoの結果からserial 1073741824を持つgumpを除外します。

    # UO.GetGumpInfoの結果からserial 1073741824を持つgumpを除外します。
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**パラメーターと実行の説明:**

- UO.GetGumpInfoの結果からserial 1073741824を持つgumpを除外します。

### 変数からserialを渡します。

```vb
# 変数からserialを渡します。
#
# `UO.GetGumpInfo` によって使用されるローカル除外リストに serial gump を追加します。
#
# `Unit`。 serial を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

SUB Main()
    # 変数からserialを渡します。

    # 変数からserialを渡します。
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**パラメーターと実行の説明:**

- 変数からserialを渡します。

### GetGumpInfo の発行から 2 つの serial gump を除外します。

```vb
# GetGumpInfo の発行から 2 つの serial gump を除外します。
#
# `UO.GetGumpInfo` によって使用されるローカル除外リストに serial gump を追加します。
#
# `Unit`。 serial を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

SUB Main()
    # GetGumpInfo の発行から 2 つの serial gump を除外します。

    # GetGumpInfo の発行から 2 つの serial gump を除外します。
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**パラメーターと実行の説明:**

- GetGumpInfo の発行から 2 つの serial gump を除外します。

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
