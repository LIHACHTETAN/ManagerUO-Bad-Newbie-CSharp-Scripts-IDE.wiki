# UO.GetQuestArrow

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取伺服器任務箭頭的座標，不是Track的本機箭頭。

## 完整語法

```text
UO.GetQuestArrow() -> Array
UO.GetQuestArrow(point:Any) -> Array
```

## 參數

- `point` — 可省略的舊參數。UO.GetQuestArrow(point)不讀写point。請用UO.GetQuestArrow()和回傳陣列。

## 傳回值

Array [exists,x,y]，三個整數。[0]存在為1/true，否則0/false；[1]為X、[2]為Y。無箭頭為[0,0,0]。只有[0]是邏輯旗標，整個陣列不是。多箭頭時讀第一個保存的，無ID選擇。

## 行為

- Track(0)不刪除伺服器箭頭。無圖形也保存，開啟時顯示。關閉圖形保留、斷線清除。伺服器可移動或移除自己的箭頭。座標不代表可抵達。
- 目前地圖的格子座標，不是像素。無Z或地圖參數。請選有效地點；不檢查通行、路徑或追隨移動目標。
- 可省略的舊參數。UO.GetQuestArrow(point)不讀写point。請用UO.GetQuestArrow()和回傳陣列。

### 內部函式：從呼叫到結果

SessionCharacterPanels檢查完整封包並在工作階段執行緒保存。bridge無圖形也可讀取。GetProfile傳送0xB8，每25ms等待，最多3秒。Track更新獨立標記。ProfileGump/QuestArrowGump顯示相同記錄；箭頭不列入GetGumpsCount。

#### 1. GetQuestArrow

讀取伺服器任務箭頭的座標，不是Track的本機箭頭。

Array [exists,x,y]，三個整數。[0]存在為1/true，否則0/false；[1]為X、[2]為Y。無箭頭為[0,0,0]。只有[0]是邏輯旗標，整個陣列不是。多箭頭時讀第一個保存的，無ID選擇。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `GetQuestArrow`.

#### 2. SessionCharacterPanels

Track(0)不刪除伺服器箭頭。無圖形也保存，開啟時顯示。關閉圖形保留、斷線清除。伺服器可移動或移除自己的箭頭。座標不代表可抵達。

SessionCharacterPanels檢查完整封包並在工作階段執行緒保存。bridge無圖形也可讀取。GetProfile傳送0xB8，每25ms等待，最多3秒。Track更新獨立標記。ProfileGump/QuestArrowGump顯示相同記錄；箭頭不列入GetGumpsCount。

專案原始碼: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; 函式 `SessionCharacterPanels`.

Array [exists,x,y]，三個整數。[0]存在為1/true，否則0/false；[1]為X、[2]為Y。無箭頭為[0,0,0]。只有[0]是邏輯旗標，整個陣列不是。多箭頭時讀第一個保存的，無ID選擇。


## 範例

### 直接使用

```vb
# 直接使用
#
# 讀取伺服器任務箭頭的座標，不是Track的本機箭頭。
#
# Array
# [exists,x,y]，三個整數。[0]存在為1/true，否則0/false；[1]為X、[2]為Y。無箭頭為[0,0,0]。只有[0]是邏輯旗標，整個陣列不是。多箭頭時讀第一個保存的，無ID選擇。

SUB Main()
    # 先查[0]，再用[1]/[2]作X/Y。陣列不是serial或Boolean。

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = TRUE THEN
        UO.Print(CStr(arrow[1]) + ", " + CStr(arrow[2]))
    END IF
END SUB
```

**參數與執行說明:**

- 先查[0]，再用[1]/[2]作X/Y。陣列不是serial或Boolean。

### 遊戲條件

```vb
# 遊戲條件
#
# 讀取伺服器任務箭頭的座標，不是Track的本機箭頭。
#
# Array
# [exists,x,y]，三個整數。[0]存在為1/true，否則0/false；[1]為X、[2]為Y。無箭頭為[0,0,0]。只有[0]是邏輯旗標，整個陣列不是。多箭頭時讀第一個保存的，無ID選擇。

SUB Main()
    # 只把伺服器地點複製到Track，不移動，也不自動跟隨後續變更。

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 1 THEN
        UO.Track(1, arrow[1], arrow[2])
    END IF
END SUB
```

**參數與執行說明:**

- 只把伺服器地點複製到Track，不移動，也不自動跟隨後續變更。

### 完整輔助函式

```vb
# 完整輔助函式
#
# 讀取伺服器任務箭頭的座標，不是Track的本機箭頭。
#
# Array
# [exists,x,y]，三個整數。[0]存在為1/true，否則0/false；[1]為X、[2]為Y。無箭頭為[0,0,0]。只有[0]是邏輯旗標，整個陣列不是。多箭頭時讀第一個保存的，無ID選擇。

SUB Main()
    # ArrowDistance回GetDistance(x,y)，無箭頭回−1。兩格內只移除本機Track。

    VAR distance = ArrowDistance()
    IF distance >= 0 AND distance <= 2 THEN
        UO.Track(0)
    END IF
END SUB

FUNCTION ArrowDistance()
    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(arrow[1], arrow[2])
END FUNCTION
```

**參數與執行說明:**

- ArrowDistance回GetDistance(x,y)，無箭頭回−1。兩格內只移除本機Track。

[Русский](API-UO-GetQuestArrow) · [English](API-UO-GetQuestArrow-en) · [Українська](API-UO-GetQuestArrow-uk) · [Deutsch](API-UO-GetQuestArrow-de) · [Français](API-UO-GetQuestArrow-fr) · [Italiano](API-UO-GetQuestArrow-it) · [Español](API-UO-GetQuestArrow-es) · [繁體中文](API-UO-GetQuestArrow-zh-tw) · [日本語](API-UO-GetQuestArrow-ja) · [한국어](API-UO-GetQuestArrow-ko)
