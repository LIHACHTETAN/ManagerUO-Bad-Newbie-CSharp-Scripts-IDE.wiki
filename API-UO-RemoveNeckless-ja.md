# UO.RemoveNeckless

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

レイヤー Neck からのアイテムの削除をリクエストします。

## 正確な構文

```text
UO.RemoveNeckless() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は Unequip("Neck") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。
- legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後の ObjAtLayer チェックでは、ローカル状態のみが読み取られます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

レイヤー Neck からのアイテムの削除をリクエストします。

ExecuteLegacyManualAlias は Unequip("Neck") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias は Unequip("Neck") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。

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
# レイヤー Neck からのアイテムの削除をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # レイヤー Neck からのアイテムの削除をリクエストします。

    # レイヤー Neck からのアイテムの削除をリクエストします。
    UO.RemoveNeckless()
End Sub
```

**パラメーターと実行の説明:**

- レイヤー Neck からのアイテムの削除をリクエストします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# レイヤー Neck からのアイテムの削除をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は Unequip("Neck") を呼び出します。 ConvertLayer は番号レイヤーを選択します。
    # bridge.Unequip はバックパックへの転送を要求します。

    # ExecuteLegacyManualAlias は Unequip("Neck") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。
    UO.Print(UO.ObjAtLayer("Neck"))
    UO.RemoveNeckless()
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は Unequip("Neck") を呼び出します。 ConvertLayer は数値レイヤーを選択し、bridge.Unequip はバックパックへの転送を要求します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# レイヤー Neck からのアイテムの削除をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別途電話する
    # ライン。アイテム/バックパックがない場合、リクエストは実行されない場合があります。 ObjAtLayerを確認後
    # この呼び出しはローカル状態を読み取るだけです。

    # legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後の ObjAtLayer チェックでは、ローカル状態のみが読み取られます。
    UO.RemoveNeckless()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Neck"))
End Sub
```

**パラメーターと実行の説明:**

- legacy コマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後の ObjAtLayer チェックでは、ローカル状態のみが読み取られます。

---

[ru](API-UO-RemoveNeckless) · [en](API-UO-RemoveNeckless-en) · [uk](API-UO-RemoveNeckless-uk) · [de](API-UO-RemoveNeckless-de) · [fr](API-UO-RemoveNeckless-fr) · [it](API-UO-RemoveNeckless-it) · [es](API-UO-RemoveNeckless-es) · [zh-tw](API-UO-RemoveNeckless-zh-tw) · [ja](API-UO-RemoveNeckless-ja) · [ko](API-UO-RemoveNeckless-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
