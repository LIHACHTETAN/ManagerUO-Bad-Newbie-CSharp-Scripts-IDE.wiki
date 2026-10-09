# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

## 正確な構文

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## パラメーター

- `Value` — 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- PartyCanLoot は Party.CanLoot をローカルに設定し、RequestPartyLootState(enabled) を呼び出します。ゼロ以外の Value はオンになり、0 はオフになります。サーバーは引き続きルールをチェックします。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

PartyCanLoot は Party.CanLoot をローカルに設定し、RequestPartyLootState(enabled) を呼び出します。ゼロ以外の Value はオンになり、0 はオフになります。サーバーは引き続きルールをチェックします。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot は Party.CanLoot をローカルに設定し、RequestPartyLootState(enabled) を呼び出します。ゼロ以外の Value はオンになり、0 はオフになります。サーバーは引き続きルールをチェックします。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PartyCanLoot`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

    # パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。
    UO.PartyCanLootMe(1)
End Sub
```

**パラメーターと実行の説明:**

- パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # PartyCanLoot は Party.CanLoot をローカルに設定し、RequestPartyLootState(enabled) を呼び出します。
    # ゼロ以外の Value はオンになり、0 はオフになります。サーバーは引き続きルールをチェックします。

    # PartyCanLoot は Party.CanLoot をローカルに設定し、RequestPartyLootState(enabled) を呼び出します。ゼロ以外の Value はオンになり、0 はオフになります。サーバーは引き続きルールをチェックします。
    UO.PartyCanLootMe(0)
End Sub
```

**パラメーターと実行の説明:**

- PartyCanLoot は Party.CanLoot をローカルに設定し、RequestPartyLootState(enabled) を呼び出します。ゼロ以外の Value はオンになり、0 はオフになります。サーバーは引き続きルールをチェックします。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode は別の引数として渡されます
    UO.PartyCanLootMe(mode)
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
