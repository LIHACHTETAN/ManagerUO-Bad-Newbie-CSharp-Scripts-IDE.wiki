# UO.DressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取或設定此 runtime 的穿脫裝備間隔，以配合伺服器動作速度限制。

## 完整語法

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```

## 參數

- `value` — 可省略的毫秒數。不傳參數為讀取；傳入時限制於 10..10000。新 runtime 尚未設定時可能讀到 0，但此命令不能寫入 0。

## 傳回值

無參數：Integer，目前毫秒數。有參數：Unit，無回傳值；之後另讀 UO.DressSpeed()。不是 Boolean。

## 行為

- EquipItems/UnequipItems 在接受操作後、下一元素前套用 DressSpeed；Disarm/Undress 在每個已佔用部位後套用。接受的卸裝還遵守 DropDelay。其他 runtime 不變；縮短間隔不會繞過伺服器規則。
- [UO.EquipItems](API-UO-EquipItems-zh-tw) · [UO.UnequipItems](API-UO-UnequipItems-zh-tw) · [UO.DressSpeed](API-UO-DressSpeed-zh-tw) · [UO.DropDelay](API-UO-DropDelay-zh-tw) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-zh-tw)

### 內部函式：從呼叫到結果

EquipItems/UnequipItems 在接受操作後、下一元素前套用 DressSpeed；Disarm/Undress 在每個已佔用部位後套用。接受的卸裝還遵守 DropDelay。其他 runtime 不變；縮短間隔不會繞過伺服器規則。

#### 1. SetDressSpeed

可省略的毫秒數。不傳參數為讀取；傳入時限制於 10..10000。新 runtime 尚未設定時可能讀到 0，但此命令不能寫入 0。

C# void：沒有回傳值。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `SetDressSpeed`.




## 範例

### DressSpeed — 1

```vb
# DressSpeed — 1
#
# 讀取或設定此 runtime 的穿脫裝備間隔，以配合伺服器動作速度限制。
#
# 無參數：Integer，目前毫秒數。有參數：Unit，無回傳值；之後另讀 UO.DressSpeed()。不是 Boolean。

SUB Main()
    # 讀目前間隔並為下一組選擇最小值；0 表示尚未設定。

    VAR delay = UO.DressSpeed()
    IF delay < 350 THEN
        UO.DressSpeed(350)
    END IF
    RETURN UO.DressSpeed()
END SUB
```

**參數與執行說明:**

- 讀目前間隔並為下一組選擇最小值；0 表示尚未設定。

### DressSpeed — 2

```vb
# DressSpeed — 2
#
# 讀取或設定此 runtime 的穿脫裝備間隔，以配合伺服器動作速度限制。
#
# 無參數：Integer，目前毫秒數。有參數：Unit，無回傳值；之後另讀 UO.DressSpeed()。不是 Boolean。

SUB Main()
    # 設定 350 毫秒後另行讀回。Setter 回傳 Unit，不能把結果指定給變數。

    UO.DressSpeed(350)
    RETURN UO.DressSpeed()
END SUB
```

**參數與執行說明:**

- 設定 350 毫秒後另行讀回。Setter 回傳 Unit，不能把結果指定給變數。

### DressSpeed — 3

```vb
# DressSpeed — 3
#
# 讀取或設定此 runtime 的穿脫裝備間隔，以配合伺服器動作速度限制。
#
# 無參數：Integer，目前毫秒數。有參數：Unit，無回傳值；之後另讀 UO.DressSpeed()。不是 Boolean。

SUB Main()
    # ConfigureDressDelay 接受腳本設定，15000 會限制為 10000 毫秒，輔助函式回傳實際保存值。

    RETURN ConfigureDressDelay(15000)
END SUB

FUNCTION ConfigureDressDelay(requested)
    UO.DressSpeed(requested)
    RETURN UO.DressSpeed()
END FUNCTION
```

**參數與執行說明:**

- ConfigureDressDelay 接受腳本設定，15000 會限制為 10000 毫秒，輔助函式回傳實際保存值。

---

[ru](API-UO-DressSpeed) · [en](API-UO-DressSpeed-en) · [uk](API-UO-DressSpeed-uk) · [de](API-UO-DressSpeed-de) · [fr](API-UO-DressSpeed-fr) · [it](API-UO-DressSpeed-it) · [es](API-UO-DressSpeed-es) · [zh-tw](API-UO-DressSpeed-zh-tw) · [ja](API-UO-DressSpeed-ja) · [ko](API-UO-DressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
