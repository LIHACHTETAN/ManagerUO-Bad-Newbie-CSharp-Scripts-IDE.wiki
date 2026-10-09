# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在地面/世界中搜尋給定 graphic 的物件並立即引發其應用。通常用於附近的物體，例如打開背包。這個runtime的重要特點：搜尋是基於FindType，也可以找到mobile這樣的body；這並不是嚴格意義上的 item-only 樣本。對於具有明確半徑和最接近選擇的項目，請使用 UseType(..., ground, ...)。

## 完整語法

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## 參數

- `type` — 強制 graphic。例如0x0E75是背包。數字或數字hex-字串；負數/0xFFFF - 任何 graphic。 0x0190（男）、0x0191（女）等身材數值可以選擇mobile；請勿用它們取代 type 項目。這種形式不會同時傳輸兩種類型。
- `color` — 可選hue，預設-1（任意）。負數/0xFFFF - 任意，0 - 僅hue 0。沒有其他參數：container、distance、nearest 和 maxZ 不加入到該指令中。

## 傳回值

Integer - 找到的第一個物件的 serial，傳遞給 UseObject 或 0。這不是物體的數量，不是 graphic 也不是 TRUE/FALSE。可能會找到該對象，但伺服器可能不允許使用它。分別查看id <> 0 和預期的遊戲效果。

## 行為

- 使用目前的FindDistance和FindVertical，考慮到Ignore。搜尋容器固定為ground，不遍歷巢狀內容。 Mobiles 不包括 self；對壽命/能見度/notoriety沒有單獨的限制。
- 使用所有搜尋匹配項更新 FindItem/FindCount/GetFoundItems，但僅套用第一個結果。不保證最接近的；世界項目在 mobiles 之前檢查。
- 不拾取背包中的物品，不移動角色，不等待伺服器回應或 target 結束。如果沒有匹配，則列印一條訊息。若要不執行任何操作進行搜索，請使用 [UO.FindType](API-UO-FindType-zh-tw)。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. UseFromGround

將 type、color、ground=1、default range 和 recursive=false 傳送到 bridge.FindType。

對於非零，serial 呼叫 UseObject 並傳回此 serial。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

重置 Find*，遍歷世界對象，然後使用相同的過濾器 mobiles。

記錄所有符合並傳回第一個 ID。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

以下幫助程式暫時更改搜尋設定並將其恢復為 Finally。


## 範例

### 打開臥式標準型背包

```vb
# 打開臥式標準型背包
#
# 在地面/世界中搜尋給定 graphic 的物件並立即引發其應用。通常
# 用於附近的物體，例如打開背包。重要特點
# 這個runtime：以FindType為基礎進行搜索，用這個body也可以找到mobile；這不是
# 嚴格item-only樣品。對於具有明確半徑和最接近選擇的項目，請使用
# UseType(..., ground, ...).
#
# Integer - 找到的第一個物件的 serial，傳遞給 UseObject 或 0。這不是一個數字
# 對象，不是 graphic 也不是 TRUE/FALSE。可能會找到該對象，但伺服器可能會拒絕它
# 應用程式。分別檢查id <> 0 和預期的遊戲效果。

SUB Main()
    # 僅限type；任 hue。目前使用的是FindDistance/FindVertical。 bag - ID 第一
    # 結果，而且不一定是最接近的結果。只有當伺服器允許時，內容才會開啟。

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**參數與執行說明:**

- 僅限type；任 hue。目前使用的是FindDistance/FindVertical。第一個結果的 bag - ID，而且不一定是最接近的。只有當伺服器允許時，內容才會開啟。

### 將所需顏色的背包放置在其旁邊相同高度

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044 是一個特定的 hue，而不是數量或距離。
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**參數與執行說明:**

- 搜尋僅限於兩個小區且相同的 Z。以顏色 0x0044 為例：將其替換為您商品的 hue。即使出現錯誤，設定也會恢復。

### 具有明確搜尋半徑的完整功能

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # 查看後拆下此背包的窗口，而不是另一個容器。
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**參數與執行說明:**

- radius 指定 FindDistance，而不是第三個參數 UseFromGround。 3000 ms - 查看範例的時間，不是確認開啟；窗型 3 - 貨櫃。此搜尋的結果保留在 Find* 中。

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
