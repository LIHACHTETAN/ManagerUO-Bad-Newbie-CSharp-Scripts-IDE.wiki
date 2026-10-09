# UO.Equip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したアイテムを自分の指定装備スロットに装備します。

## 正確な構文

```text
UO.Equip(Layer:Any, ObjID:Any) -> Any
UO.Equip(layer:String, id:Integer) -> Integer
UO.Equip(layer:String, id:String) -> Integer
```

## パラメーター

- `layer` — スロット番号。1は右手、2は左手。Equip/Unequip は "Rhand" などの名前も受け付け、WearItem は数値です。アイテムの装着可能スロットと一致する必要があり、graphic や ID ではありません。
- `Layer` — スロット番号。1は右手、2は左手。Equip/Unequip は "Rhand" などの名前も受け付け、WearItem は数値です。アイテムの装着可能スロットと一致する必要があり、graphic や ID ではありません。
- `id` — 読み込み済みアイテムの ID。整数、16進文字列、"lasttarget"、AddObject 名。type ではありません。例は graphic 0x0F5E を検索し、その ID を使います。
- `ObjID` — 読み込み済みアイテムの ID。整数、16進文字列、"lasttarget"、AddObject 名。type ではありません。例は graphic 0x0F5E を検索し、その ID を使います。

## 戻り値

Integer Boolean。1 = TRUE はローカルで受付、0 = FALSE は拒否。サーバー確認、ID、個数ではありません。後で拒否される場合があるため、応答後に実際の装備を確認します。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- アイテムの読み込みと空のドラッグ手が必要です。外す際は自分の本当のバックパックが必要で、GrabBag に代替しません。不明、破棄済み、不適切な品は失敗します。UnequipItems は他人の装備を外しません。バッチは原子的な取引ではありません。
- EquipItems/UnequipItems は受付後、次の要素前に DressSpeed を適用。Disarm/Undress は占有スロットごとに適用。受け付けた取り外しは DropDelay も守ります。他の runtime は不変で、間隔短縮はサーバー制限を解除しません。
- 引数数の誤り、不明なスロット名、変換できない値は0ではなくスクリプトエラーになる場合があります。装備スナップショットは読み込み済みデータのみです。ChangeAndConfirm の layer=1 は右手で、他の品には実際のスロットを渡します。
- [UO.EquipItems](API-UO-EquipItems-ja) · [UO.UnequipItems](API-UO-UnequipItems-ja) · [UO.DressSpeed](API-UO-DressSpeed-ja) · [UO.DropDelay](API-UO-DropDelay-ja) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-ja)

### 内部関数：呼び出しから結果まで

Runtime が ID を解決して bridge を呼びます。品、スロット、所有者の検証と送信はゲームスレッド上です。EquipItem は ItemData.Layer を読み、GetLayer は現在のスロットのままです。UnequipExpected は self の正確な serial とバックパックを確認します。PickUp 失敗で別の保持品を落としません。

#### 1. Equip

選択したアイテムを自分の指定装備スロットに装備します。

Integer Boolean。1 = TRUE はローカルで受付、0 = FALSE は拒否。サーバー確認、ID、個数ではありません。後で拒否される場合があるため、応答後に実際の装備を確認します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `Equip`.

#### 2. TryEquipItem

Runtime が ID を解決して bridge を呼びます。品、スロット、所有者の検証と送信はゲームスレッド上です。EquipItem は ItemData.Layer を読み、GetLayer は現在のスロットのままです。UnequipExpected は self の正確な serial とバックパックを確認します。PickUp 失敗で別の保持品を落としません。

Integer Boolean。1 = TRUE はローカルで受付、0 = FALSE は拒否。サーバー確認、ID、個数ではありません。後で拒否される場合があるため、応答後に実際の装備を確認します。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `TryEquipItem`.

#### 3. PickUp

この経路の PickUp は全数量を受け取り、ドラッグ中の手、キャラクター状態、アイテムを確認して拾得要求を送ります。一般的なマウス経路ではスタック分割画面を開く場合もあります。

C# bool: true はローカル受付（マウス経路では分割画面表示の場合もある）、false は拒否です。サーバー確認ではありません。

プロジェクトのソース: `src/ClassicUO.Client/Game/GameActions.cs`; 関数 `PickUp`.

#### 4. Equip

Equip は保持中の装備可能品を確認し、装備要求を送って ItemHold.Dropped を設定します。TryEquipItem がこのフラグを読み、UO コマンドの結果を作ります。

C# void: 戻り値なし。

プロジェクトのソース: `src/ClassicUO.Client/Game/GameActions.cs`; 関数 `Equip`.




## 使用例

### Equip — 単一の品またはスロット

```vb
# Equip — 単一の品またはスロット
#
# 選択したアイテムを自分の指定装備スロットに装備します。
#
# Integer Boolean。1 = TRUE はローカルで受付、0 = FALSE
# は拒否。サーバー確認、ID、個数ではありません。後で拒否される場合があるため、応答後に実際の装備を確認します。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # 先に適切な品をゲーム内で選びます。lasttarget がその ID。Equip/WearItem の1は右手武器が必要です。Unequip(1) は右手、Disarm/Undress
    # は固定スロットを外します。拒否時の自動再試行はありません。

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.Equip(1, item)
END SUB
```

**パラメーターと実行の説明:**

- 先に適切な品をゲーム内で選びます。lasttarget がその ID。Equip/WearItem の1は右手武器が必要です。Unequip(1) は右手、Disarm/Undress は固定スロットを外します。拒否時の自動再試行はありません。

### Equip — 2つの品と保存した ID

```vb
# Equip — 2つの品と保存した ID
#
# 選択したアイテムを自分の指定装備スロットに装備します。
#
# Integer Boolean。1 = TRUE はローカルで受付、0 = FALSE
# は拒否。サーバー確認、ID、個数ではありません。後で拒否される場合があるため、応答後に実際の装備を確認します。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # 0x0F5E は剣、0x1B76 は盾の例です。FindType は読み込み済みバックパックを検索し、ASC が16進 ID
    # を変換します。取り外しは自分の現在のスロットを読みます。必要な品がなければ終了。配列は2つの ID を持ち、各品を全体で移動します。

    VAR first = ASC(UO.FindType(0x0F5E, -1, "backpack"), 0)
    VAR second = ASC(UO.FindType(0x1B76, -1, "backpack"), 0)
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    VAR firstOk = UO.Equip(1, first)
    VAR secondOk = UO.Equip(2, second)
    RETURN firstOk AndAlso secondOk
END SUB
```

**パラメーターと実行の説明:**

- 0x0F5E は剣、0x1B76 は盾の例です。FindType は読み込み済みバックパックを検索し、ASC が16進 ID を変換します。取り外しは自分の現在のスロットを読みます。必要な品がなければ終了。配列は2つの ID を持ち、各品を全体で移動します。

### Equip — 待機上限付きの完全な補助関数

```vb
# Equip — 待機上限付きの完全な補助関数
#
# 選択したアイテムを自分の指定装備スロットに装備します。
#
# Integer Boolean。1 = TRUE はローカルで受付、0 = FALSE
# は拒否。サーバー確認、ID、個数ではありません。後で拒否される場合があるため、応答後に実際の装備を確認します。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # ChangeAndConfirm
    # は命令を1回呼び、100ミリ秒の待機で最大20回実際の状態を確認します。1は期待状態を観測、0は拒否またはタイムアウト。補助関数の結果であり、新しい組み込み命令ではありません。操作呼び出し自体にも時間がかかる場合があります。

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.Equip(layer, item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = item THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**パラメーターと実行の説明:**

- ChangeAndConfirm は命令を1回呼び、100ミリ秒の待機で最大20回実際の状態を確認します。1は期待状態を観測、0は拒否またはタイムアウト。補助関数の結果であり、新しい組み込み命令ではありません。操作呼び出し自体にも時間がかかる場合があります。

---

[ru](API-UO-Equip) · [en](API-UO-Equip-en) · [uk](API-UO-Equip-uk) · [de](API-UO-Equip-de) · [fr](API-UO-Equip-fr) · [it](API-UO-Equip-it) · [es](API-UO-Equip-es) · [zh-tw](API-UO-Equip-zh-tw) · [ja](API-UO-Equip-ja) · [ko](API-UO-Equip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
