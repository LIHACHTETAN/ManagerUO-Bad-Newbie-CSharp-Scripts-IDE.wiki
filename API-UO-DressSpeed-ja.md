# UO.DressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

この runtime の装備操作間隔を読み取りまたは設定し、サーバーの操作速度制限に合わせます。

## 正確な構文

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```

## パラメーター

- `value` — 省略可能なミリ秒。省略時は読み取り、指定時は10..10000に制限。初回設定前は0の場合がありますが、この命令で0は書き込めません。

## 戻り値

引数なし：Integerの現在ミリ秒。引数あり：Unit、戻り値なし。後で UO.DressSpeed() を別に読みます。Boolean ではありません。

## 動作

- EquipItems/UnequipItems は受付後、次の要素前に DressSpeed を適用。Disarm/Undress は占有スロットごとに適用。受け付けた取り外しは DropDelay も守ります。他の runtime は不変で、間隔短縮はサーバー制限を解除しません。
- [UO.EquipItems](API-UO-EquipItems-ja) · [UO.UnequipItems](API-UO-UnequipItems-ja) · [UO.DressSpeed](API-UO-DressSpeed-ja) · [UO.DropDelay](API-UO-DropDelay-ja) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-ja)

### 内部関数：呼び出しから結果まで

EquipItems/UnequipItems は受付後、次の要素前に DressSpeed を適用。Disarm/Undress は占有スロットごとに適用。受け付けた取り外しは DropDelay も守ります。他の runtime は不変で、間隔短縮はサーバー制限を解除しません。

#### 1. SetDressSpeed

省略可能なミリ秒。省略時は読み取り、指定時は10..10000に制限。初回設定前は0の場合がありますが、この命令で0は書き込めません。

C# void: 戻り値なし。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `SetDressSpeed`.




## 使用例

### DressSpeed — 1

```vb
# DressSpeed — 1
#
# この runtime の装備操作間隔を読み取りまたは設定し、サーバーの操作速度制限に合わせます。
#
# 引数なし：Integerの現在ミリ秒。引数あり：Unit、戻り値なし。後で UO.DressSpeed() を別に読みます。Boolean ではありません。

SUB Main()
    # 現在の間隔を読み、次のセットの最小値を選びます。0は未設定です。

    VAR delay = UO.DressSpeed()
    IF delay < 350 THEN
        UO.DressSpeed(350)
    END IF
    RETURN UO.DressSpeed()
END SUB
```

**パラメーターと実行の説明:**

- 現在の間隔を読み、次のセットの最小値を選びます。0は未設定です。

### DressSpeed — 2

```vb
# DressSpeed — 2
#
# この runtime の装備操作間隔を読み取りまたは設定し、サーバーの操作速度制限に合わせます。
#
# 引数なし：Integerの現在ミリ秒。引数あり：Unit、戻り値なし。後で UO.DressSpeed() を別に読みます。Boolean ではありません。

SUB Main()
    # 350ミリ秒を設定して別に読み戻します。Setter は Unit で、結果を代入しません。

    UO.DressSpeed(350)
    RETURN UO.DressSpeed()
END SUB
```

**パラメーターと実行の説明:**

- 350ミリ秒を設定して別に読み戻します。Setter は Unit で、結果を代入しません。

### DressSpeed — 3

```vb
# DressSpeed — 3
#
# この runtime の装備操作間隔を読み取りまたは設定し、サーバーの操作速度制限に合わせます。
#
# 引数なし：Integerの現在ミリ秒。引数あり：Unit、戻り値なし。後で UO.DressSpeed() を別に読みます。Boolean ではありません。

SUB Main()
    # ConfigureDressDelay はスクリプト設定を受け取ります。15000は10000ミリ秒に制限され、実際の保存値を返します。

    RETURN ConfigureDressDelay(15000)
END SUB

FUNCTION ConfigureDressDelay(requested)
    UO.DressSpeed(requested)
    RETURN UO.DressSpeed()
END FUNCTION
```

**パラメーターと実行の説明:**

- ConfigureDressDelay はスクリプト設定を受け取ります。15000は10000ミリ秒に制限され、実際の保存値を返します。

---

[ru](API-UO-DressSpeed) · [en](API-UO-DressSpeed-en) · [uk](API-UO-DressSpeed-uk) · [de](API-UO-DressSpeed-de) · [fr](API-UO-DressSpeed-fr) · [it](API-UO-DressSpeed-it) · [es](API-UO-DressSpeed-es) · [zh-tw](API-UO-DressSpeed-zh-tw) · [ja](API-UO-DressSpeed-ja) · [ko](API-UO-DressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
