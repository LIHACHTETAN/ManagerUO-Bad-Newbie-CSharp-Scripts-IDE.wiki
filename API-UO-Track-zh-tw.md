# UO.Track

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

顯示或移除本機方向箭頭以標示返回地點。不使用Tracking技能、不找生物也不移動角色。

## 完整語法

```text
UO.Track() -> Unit
UO.Track(flag:Any) -> Unit
UO.Track(flagRaw:Any, x:Any, y:Any) -> Unit
```

## 參數

- `flag` — 0移除本機箭頭，其他整數顯示。Track()/Track(1)標示目前X/Y，Track(1,x,y)指定地點，Track(0,x,y)忽略座標。未註冊兩參數形式。
- `flagRaw` — 0移除本機箭頭，其他整數顯示。Track()/Track(1)標示目前X/Y，Track(1,x,y)指定地點，Track(0,x,y)忽略座標。未註冊兩參數形式。
- `x` — 目前地圖的格子座標，不是像素。無Z或地圖參數。請選有效地點；不檢查通行、路徑或追隨移動目標。
- `y` — 目前地圖的格子座標，不是像素。無Z或地圖參數。請選有效地點；不檢查通行、路徑或追隨移動目標。

## 傳回值

Unit：無值、Boolean或移動成功結果。只變更本機標記。

## 行為

- Track(0)不刪除伺服器箭頭。無圖形也保存，開啟時顯示。關閉圖形保留、斷線清除。伺服器可移動或移除自己的箭頭。座標不代表可抵達。
- 目前地圖的格子座標，不是像素。無Z或地圖參數。請選有效地點；不檢查通行、路徑或追隨移動目標。
- 0移除本機箭頭，其他整數顯示。Track()/Track(1)標示目前X/Y，Track(1,x,y)指定地點，Track(0,x,y)忽略座標。未註冊兩參數形式。

### 內部函式：從呼叫到結果

SessionCharacterPanels檢查完整封包並在工作階段執行緒保存。bridge無圖形也可讀取。GetProfile傳送0xB8，每25ms等待，最多3秒。Track更新獨立標記。ProfileGump/QuestArrowGump顯示相同記錄；箭頭不列入GetGumpsCount。

#### 1. Track

顯示或移除本機方向箭頭以標示返回地點。不使用Tracking技能、不找生物也不移動角色。

Unit：無值、Boolean或移動成功結果。只變更本機標記。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `Track`.

#### 2. SessionCharacterPanels

Track(0)不刪除伺服器箭頭。無圖形也保存，開啟時顯示。關閉圖形保留、斷線清除。伺服器可移動或移除自己的箭頭。座標不代表可抵達。

SessionCharacterPanels檢查完整封包並在工作階段執行緒保存。bridge無圖形也可讀取。GetProfile傳送0xB8，每25ms等待，最多3秒。Track更新獨立標記。ProfileGump/QuestArrowGump顯示相同記錄；箭頭不列入GetGumpsCount。

專案原始碼: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; 函式 `SessionCharacterPanels`.

Unit：無值、Boolean或移動成功結果。只變更本機標記。


## 範例

### 直接使用

```vb
# 直接使用
#
# 顯示或移除本機方向箭頭以標示返回地點。不使用Tracking技能、不找生物也不移動角色。
#
# Unit：無值、Boolean或移動成功結果。只變更本機標記。

SUB Main()
    # Track()記住目前返回點，不跟隨角色。

    UO.Track()
END SUB
```

**參數與執行說明:**

- Track()記住目前返回點，不跟隨角色。

### 遊戲條件

```vb
# 遊戲條件
#
# 顯示或移除本機方向箭頭以標示返回地點。不使用Tracking技能、不找生物也不移動角色。
#
# Unit：無值、Boolean或移動成功結果。只變更本機標記。

SUB Main()
    # 標示1450,1690，一格內用Track(0)移除。請換自己的座標。

    VAR x = 1450
    VAR y = 1690
    UO.Track(1, x, y)
    IF UO.GetDistance(x, y) <= 1 THEN
        UO.Track(0)
    END IF
END SUB
```

**參數與執行說明:**

- 標示1450,1690，一格內用Track(0)移除。請換自己的座標。

### 完整輔助函式

```vb
# 完整輔助函式
#
# 顯示或移除本機方向箭頭以標示返回地點。不使用Tracking技能、不找生物也不移動角色。
#
# Unit：無值、Boolean或移動成功結果。只變更本機標記。

SUB Main()
    # MarkIfDistant超過兩格才標示，否則移除。不移動、不等待抵達。

    MarkIfDistant(1450, 1690)
END SUB

SUB MarkIfDistant(x, y)
    IF UO.GetDistance(x, y) > 2 THEN
        UO.Track(1, x, y)
    ELSE
        UO.Track(0)
    END IF
END SUB
```

**參數與執行說明:**

- MarkIfDistant超過兩格才標示，否則移除。不移動、不等待抵達。

---

[ru](API-UO-Track) · [en](API-UO-Track-en) · [uk](API-UO-Track-uk) · [de](API-UO-Track-de) · [fr](API-UO-Track-fr) · [it](API-UO-Track-it) · [es](API-UO-Track-es) · [zh-tw](API-UO-Track-zh-tw) · [ja](API-UO-Track-ja) · [ko](API-UO-Track-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
