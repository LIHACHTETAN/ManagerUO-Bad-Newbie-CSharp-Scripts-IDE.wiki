# UO.SetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在の衣服と防具を記録します。

## 正確な構文

```text
UO.SetDress() -> Unit
UO.SetDress(name:String) -> Unit
```

## パラメーター

- `name` — "travel"、"battle" などの String 名。大文字小文字は区別せず、衣服と武器の保存先は別です。IDやファイル名ではありません。SetDress だけは名前省略で DressSavedSet/EquipDressSet 用の独立した既定セットを保存します。

## 戻り値

Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

## 動作

- 衣服: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器: 1、2。髪、ひげ、バックパック、騎乗、銀行は対象外。
- 自分が現在装備している読み込み済み serial を記録します。同名は上書き。空として保存した部位は復元時に実際のバックパックへ外され、全空セットなら対象装備が外れます。
- セットは runtime 状態に保存。ファイルを作らず、別プロファイルや新 runtime への移行を保証しません。クライアント全状態の保存は別機構です。
- [UO.SetDress](API-UO-SetDress-ja) · [UO.Dress](API-UO-Dress-ja) · [UO.DressSavedSet](API-UO-DressSavedSet-ja) · [UO.SetArm](API-UO-SetArm-ja) · [UO.Arm](API-UO-Arm-ja) · [UO.DressSpeed](API-UO-DressSpeed-ja)
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数：呼び出しから結果まで

SetEquip は GetEquips を読みスナップショットを保存。Equip は部位を比較し EquipSavedItem または正確な serial の UnequipItem で結果を取得、拒否を集計します。送信はサーバー確認ではありません。

#### 1. SetEquip

現在の衣服と防具を記録します。

C# void

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `SetEquip`.




## 使用例

### 直接使用

```vb
# 直接使用
#
# 現在の衣服と防具を記録します。
#
# Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

SUB Main()
    # 必要な品を既に装備しておきます。バックパックから装備する呼び出しではありません。

    UO.SetDress("travel")
END SUB
```

**パラメーターと実行の説明:**

- 必要な品を既に装備しておきます。バックパックから装備する呼び出しではありません。

### 名前と要求モード

```vb
# 名前と要求モード
#
# 現在の衣服と防具を記録します。
#
# Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

SUB Main()
    # 同名を別の保存先で使用。SetDress() は別の既定セットを保存し、名前付きセットを選ぶ処理ではありません。

    UO.SetArm("battle")
    UO.SetDress("battle")
    UO.SetDress()
END SUB
```

**パラメーターと実行の説明:**

- 同名を別の保存先で使用。SetDress() は別の既定セットを保存し、名前付きセットを選ぶ処理ではありません。

### 完全な補助処理

```vb
# 完全な補助処理
#
# 現在の衣服と防具を記録します。
#
# Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

SUB Main()
    # SaveIfReady は部位3（靴）か1（右手）を確認。空なら上書きせず、1/0 は補助関数の戻り値です。

    RETURN SaveIfReady("travel")
END SUB

FUNCTION SaveIfReady(name)
    IF UO.ObjAtLayerEx(3, UO.Self()) = 0 THEN
        RETURN 0
    END IF
    UO.SetDress(name)
    RETURN 1
END FUNCTION
```

**パラメーターと実行の説明:**

- SaveIfReady は部位3（靴）か1（右手）を確認。空なら上書きせず、1/0 は補助関数の戻り値です。

---

[ru](API-UO-SetDress) · [en](API-UO-SetDress-en) · [uk](API-UO-SetDress-uk) · [de](API-UO-SetDress-de) · [fr](API-UO-SetDress-fr) · [it](API-UO-SetDress-it) · [es](API-UO-SetDress-es) · [zh-tw](API-UO-SetDress-zh-tw) · [ja](API-UO-SetDress-ja) · [ko](API-UO-SetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
