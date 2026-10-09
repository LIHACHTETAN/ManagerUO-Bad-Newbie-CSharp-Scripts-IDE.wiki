# UO.Dress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保存済みの名前付き衣服セットを復元します。

## 正確な構文

```text
UO.Dress(name:String) -> Unit
```

## パラメーター

- `name` — "travel"、"battle" などの String 名。大文字小文字は区別せず、衣服と武器の保存先は別です。IDやファイル名ではありません。SetDress だけは名前省略で DressSavedSet/EquipDressSet 用の独立した既定セットを保存します。

## 戻り値

Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

## 動作

- 衣服: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器: 1、2。髪、ひげ、バックパック、騎乗、銀行は対象外。
- 自分が現在装備している読み込み済み serial を記録します。同名は上書き。空として保存した部位は復元時に実際のバックパックへ外され、全空セットなら対象装備が外れます。
- セットは runtime 状態に保存。ファイルを作らず、別プロファイルや新 runtime への移行を保証しません。クライアント全状態の保存は別機構です。
- 一致する ID は use/pickup なしで省略。消失品を類似 type で置換しません。失敗しても前の操作は戻さず、残りを試します。接続、読み込み済み品、取り外し用の実際のバックパックが必要です。
- UO.Set("equipfordress", 0): アイテム使用、初期モード。非ゼロ: pickup/equip。両方とも装備可能部位を確認し、既存装備を再使用で切り替えません。受付後 DressSpeed、取り外しには DropDelay も適用。
- Dress/Arm は拒否時も Unit。受付表示はサーバー確認ではありません。完了に依存する処理では部位を有限時間で確認してください。
- [UO.SetDress](API-UO-SetDress-ja) · [UO.Dress](API-UO-Dress-ja) · [UO.DressSavedSet](API-UO-DressSavedSet-ja) · [UO.SetArm](API-UO-SetArm-ja) · [UO.Arm](API-UO-Arm-ja) · [UO.DressSpeed](API-UO-DressSpeed-ja)

### 内部関数：呼び出しから結果まで

SetEquip は GetEquips を読みスナップショットを保存。Equip は部位を比較し EquipSavedItem または正確な serial の UnequipItem で結果を取得、拒否を集計します。送信はサーバー確認ではありません。

#### 1. Equip

保存済みの名前付き衣服セットを復元します。

実際は Integer Boolean: 1 = TRUE は全要求のローカル受付または既に一致、0 = FALSE はセットなし、未接続、いずれかの拒否。登録 Any はこの Integer を許可します。ID、個数、サーバー確認ではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `Equip`.

#### 2. EquipSavedItem

UO.Set("equipfordress", 0): アイテム使用、初期モード。非ゼロ: pickup/equip。両方とも装備可能部位を確認し、既存装備を再使用で切り替えません。受付後 DressSpeed、取り外しには DropDelay も適用。

Integer Boolean。1 = TRUE はローカルで受付、0 = FALSE は拒否。サーバー確認、ID、個数ではありません。後で拒否される場合があるため、応答後に実際の装備を確認します。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `EquipSavedItem`.

#### 3. UnequipItem

一致する ID は use/pickup なしで省略。消失品を類似 type で置換しません。失敗しても前の操作は戻さず、残りを試します。接続、読み込み済み品、取り外し用の実際のバックパックが必要です。

Integer Boolean。1 = TRUE はローカルで受付、0 = FALSE は拒否。サーバー確認、ID、個数ではありません。後で拒否される場合があるため、応答後に実際の装備を確認します。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `UnequipItem`.




## 使用例

### 直接使用

```vb
# 直接使用
#
# 保存済みの名前付き衣服セットを復元します。
#
# Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

SUB Main()
    # 同じ runtime で事前に保存します。毎回復元直前に保存すると目標を現在装備で上書きします。

    UO.Dress("travel")
END SUB
```

**パラメーターと実行の説明:**

- 同じ runtime で事前に保存します。毎回復元直前に保存すると目標を現在装備で上書きします。

### 名前と要求モード

```vb
# 名前と要求モード
#
# 保存済みの名前付き衣服セットを復元します。
#
# Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

SUB Main()
    # 非ゼロ equipfordress は pickup/equip、350 は DressSpeed のミリ秒。設定は残り、サーバーが最終判断します。

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    UO.Dress("travel")
END SUB
```

**パラメーターと実行の説明:**

- 非ゼロ equipfordress は pickup/equip、350 は DressSpeed のミリ秒。設定は残り、サーバーが最終判断します。

### 完全な補助処理

```vb
# 完全な補助処理
#
# 保存済みの名前付き衣服セットを復元します。
#
# Unit: 戻り値なし。単独で呼び、代入や TRUE 比較をしません。保存/削除は記録を変え、装備を変えません。

SUB Main()
    # lasttarget は保存セットに含む品。3は靴、1は右手。AwaitSlot は100ms間隔で最大20回確認し、要求を繰り返しません。この一品のみの確認です。

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    UO.Dress("travel")
    RETURN AwaitSlot(3, expected)
END SUB

FUNCTION AwaitSlot(layer, expected)
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = expected THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**パラメーターと実行の説明:**

- lasttarget は保存セットに含む品。3は靴、1は右手。AwaitSlot は100ms間隔で最大20回確認し、要求を繰り返しません。この一品のみの確認です。

---

[ru](API-UO-Dress) · [en](API-UO-Dress-en) · [uk](API-UO-Dress-uk) · [de](API-UO-Dress-de) · [fr](API-UO-Dress-fr) · [it](API-UO-Dress-it) · [es](API-UO-Dress-es) · [zh-tw](API-UO-Dress-zh-tw) · [ja](API-UO-Dress-ja) · [ko](API-UO-Dress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
