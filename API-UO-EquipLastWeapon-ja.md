# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後に保存した右手と左手のアイテムの再装備を要求します。

## 正確な構文

```text
UO.EquipLastWeapon() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- Bridge 店舗 _lastRightHand そして _lastLeftHand。ゼロ以外の右 serial 送信されました Equip(OneHanded)、ゼロ以外の左 - Equip(TwoHanded）。空のエントリはスキップされます。これらは 2 つの可能なリクエストであり、サーバーによるアトミックな確認されたリカバリではありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

最後に保存した右手と左手のアイテムの再装備を要求します。この段階では、彼らは次のように呼ばれます `EquipLastWeapon`. Bridge 店舗 _lastRightHand そして _lastLeftHand。ゼロ以外の右 serial 送信されました Equip(OneHanded)、ゼロ以外の左 - Equip(TwoHanded）。空のエントリはスキップされます。これらは 2 つの可能なリクエストであり、サーバーによるアトミックな確認されたリカバリではありません。

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

`EquipLastWeapon` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `EquipLastWeapon`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 武器を復元する

```vb
# 武器を復元する
#
# 最後に保存した右手と左手のアイテムの再装備を要求します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 保存された bridge serial ハンドのみが使用されます。

    # 保存された bridge serial ハンドのみが使用されます。
    UO.EquipLastWeapon()
END SUB
```

**パラメーターと実行の説明:**

- 保存された bridge serial ハンドのみが使用されます。

### 繋がりがあれば

```vb
# 繋がりがあれば
#
# 最後に保存した右手と左手のアイテムの再装備を要求します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 接続テストは、リクエストが送信される前に実行されます。

    # 接続テストは、リクエストが送信される前に実行されます。
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 接続テストは、リクエストが送信される前に実行されます。

### 回復手順

```vb
# 回復手順
#
# 最後に保存した右手と左手のアイテムの再装備を要求します。
#
# Unit - 戻り値はありません。

SUB RestoreWeapons()
    # 装備確認は返さない。
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # 完全に宣言された helper により、1 セットのハンドが復元されます。

    RestoreWeapons()
END SUB
```

**パラメーターと実行の説明:**

- 完全に宣言された helper により、1 セットのハンドが復元されます。

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
