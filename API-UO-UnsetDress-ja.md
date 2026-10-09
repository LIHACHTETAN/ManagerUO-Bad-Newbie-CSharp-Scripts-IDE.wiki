# UO.UnsetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

衣服を脱がずに保存記録を削除します。

## 正確な構文

```text
UO.UnsetDress(name:String) -> Unit
```

## パラメーター

- `name` — "travel"、"battle" などの String 名。大文字小文字は区別せず、衣服と武器の保存先は別です。IDやファイル名ではありません。SetDress だけは名前省略で DressSavedSet/EquipDressSet 用の独立した既定セットを保存します。

## 戻り値

Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

## 動作

- 衣服: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器: 1、2。髪、ひげ、バックパック、騎乗、銀行は対象外。
- 自分が現在装備している読み込み済み serial を記録します。同名は上書き。空として保存した部位は復元時に実際のバックパックへ外され、全空セットなら対象装備が外れます。
- セットは runtime 状態に保存。ファイルを作らず、別プロファイルや新 runtime への移行を保証しません。クライアント全状態の保存は別機構です。
- 指定記録だけ削除。装備、別名、別種類のセットは維持。存在しない記録の再削除も可能。両 Unset は名前必須。
- [UO.SetDress](API-UO-SetDress-ja) · [UO.Dress](API-UO-Dress-ja) · [UO.DressSavedSet](API-UO-DressSavedSet-ja) · [UO.SetArm](API-UO-SetArm-ja) · [UO.Arm](API-UO-Arm-ja) · [UO.DressSpeed](API-UO-DressSpeed-ja)
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数：呼び出しから結果まで

SetEquip は GetEquips を読みスナップショットを保存。Equip は部位を比較し EquipSavedItem または正確な serial の UnequipItem で結果を取得、拒否を集計します。送信はサーバー確認ではありません。

#### 1. UnsetDress

衣服を脱がずに保存記録を削除します。

C# void

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `UnsetDress`.




## 使用例

### 直接使用

```vb
# 直接使用
#
# 衣服を脱がずに保存記録を削除します。
#
# Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

SUB Main()
    # 記録を削除し、装備は維持。

    UO.UnsetDress("travel")
END SUB
```

**パラメーターと実行の説明:**

- 記録を削除し、装備は維持。

### 名前と要求モード

```vb
# 名前と要求モード
#
# 衣服を脱がずに保存記録を削除します。
#
# Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

SUB Main()
    # travel と battle を別々に削除。別種類のセットは維持。

    UO.UnsetDress("travel")
    UO.UnsetDress("battle")
END SUB
```

**パラメーターと実行の説明:**

- travel と battle を別々に削除。別種類のセットは維持。

### 完全な補助処理

```vb
# 完全な補助処理
#
# 衣服を脱がずに保存記録を削除します。
#
# Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

SUB Main()
    # 完全な CleanupSets は自分の2名称を削除。prefix は記録名でファイルパスではありません。

    CleanupSets("mine_")
END SUB

SUB CleanupSets(prefix)
    UO.UnsetDress(prefix + "travel")
    UO.UnsetDress(prefix + "battle")
END SUB
```

**パラメーターと実行の説明:**

- 完全な CleanupSets は自分の2名称を削除。prefix は記録名でファイルパスではありません。

---

[ru](API-UO-UnsetDress) · [en](API-UO-UnsetDress-en) · [uk](API-UO-UnsetDress-uk) · [de](API-UO-UnsetDress-de) · [fr](API-UO-UnsetDress-fr) · [it](API-UO-UnsetDress-it) · [es](API-UO-UnsetDress-es) · [zh-tw](API-UO-UnsetDress-zh-tw) · [ja](API-UO-UnsetDress-ja) · [ko](API-UO-UnsetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
