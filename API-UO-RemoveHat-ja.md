# UO.RemoveHat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

レイヤー Hat からのアイテムの削除をリクエストします。

## 正確な構文

```text
UO.RemoveHat() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は Unequip("Hat") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。
- legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後の ObjAtLayer チェックでは、ローカル状態のみが読み取られます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

レイヤー Hat からのアイテムの削除をリクエストします。

ExecuteLegacyManualAlias は Unequip("Hat") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias は Unequip("Hat") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。

legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後の ObjAtLayer チェックでは、ローカル状態のみが読み取られます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Unequip`.

#### 3. Unequip

legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後の ObjAtLayer チェックでは、ローカル状態のみが読み取られます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Unequip`.

legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後の ObjAtLayer チェックでは、ローカル状態のみが読み取られます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# レイヤー Hat からのアイテムの削除をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # レイヤー Hat からのアイテムの削除をリクエストします。

    # レイヤー Hat からのアイテムの削除をリクエストします。
    UO.RemoveHat()
End Sub
```

**パラメーターと実行の説明:**

- レイヤー Hat からのアイテムの削除をリクエストします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# レイヤー Hat からのアイテムの削除をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は Unequip("Hat") を呼び出します。 ConvertLayer は番号レイヤーを選択します。
    # bridge.Unequip はバックパックへの転送を要求します。

    # ExecuteLegacyManualAlias は Unequip("Hat") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。
    UO.Print(UO.ObjAtLayer("Hat"))
    UO.RemoveHat()
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は Unequip("Hat") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# レイヤー Hat からのアイテムの削除をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別途電話する
    # ライン。アイテム/バックパックがない場合、リクエストは実行されない場合があります。 ObjAtLayerを確認後
    # この呼び出しはローカル状態を読み取るだけです。

    # legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後の ObjAtLayer チェックでは、ローカル状態のみが読み取られます。
    UO.RemoveHat()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Hat"))
End Sub
```

**パラメーターと実行の説明:**

- legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後の ObjAtLayer チェックでは、ローカル状態のみが読み取られます。

---

[ru](API-UO-RemoveHat) · [en](API-UO-RemoveHat-en) · [uk](API-UO-RemoveHat-uk) · [de](API-UO-RemoveHat-de) · [fr](API-UO-RemoveHat-fr) · [it](API-UO-RemoveHat-it) · [es](API-UO-RemoveHat-es) · [zh-tw](API-UO-RemoveHat-zh-tw) · [ja](API-UO-RemoveHat-ja) · [ko](API-UO-RemoveHat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
