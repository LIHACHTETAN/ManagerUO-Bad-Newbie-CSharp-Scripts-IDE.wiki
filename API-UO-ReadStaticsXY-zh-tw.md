# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取儲存格中目前卡片的平面 static 記錄。

## 完整語法

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## 參數

- `X` — Integer 單元格的世界座標。
- `Y` — Integer 單元格的世界座標。
- `WorldNum` — Integer 目前卡號。另一個地圖未載入並給出一個空數組。

## 傳回值

Array Integer，三元組 [graphic、Z、hue、graphic、Z、hue，...]。無卡/不匹配 WorldNum 是一個空數組。

## 行為

- Bridge.GetStaticTiles包括來自該單元的TNext鏈的Static、Multi和Item；Land 除外。這不是 Pascal 記錄或巢狀三元素記錄的陣列。
- 記錄數 = GetArrayLength(result)/3。只讀取下載的資料；沒有向伺服器發送未知幾何圖形的請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取儲存格中目前卡片的平面 static 記錄。

Bridge.GetStaticTiles包括來自該單元的TNext鏈的Static、Multi和Item；Land 除外。這不是 Pascal 記錄或巢狀三元素記錄的陣列。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles包括來自該單元的TNext鏈的Static、Multi和Item；Land 除外。這不是 Pascal 記錄或巢狀三元素記錄的陣列。

Array Integer，三元組 [graphic、Z、hue、graphic、Z、hue，...]。無卡/不匹配 WorldNum 是一個空數組。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetStaticTiles`.

記錄數 = GetArrayLength(result)/3。只讀取下載的資料；沒有向伺服器發送未知幾何圖形的請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取儲存格中目前卡片的平面 static 記錄。
#
# Array Integer，三元組 [graphic、Z、hue、graphic、Z、hue，...]。卡片遺失/不匹配
# WorldNum 是一個空數組。

Sub Main()
    # 讀取儲存格中目前卡片的平面 static 記錄。

    # 讀取儲存格中目前卡片的平面 static 記錄。
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**參數與執行說明:**

- 讀取儲存格中目前卡片的平面 static 記錄。

### 顯式選項

```vb
# 顯式選項
#
# 讀取儲存格中目前卡片的平面 static 記錄。
#
# Array Integer，三元組 [graphic、Z、hue、graphic、Z、hue，...]。卡片遺失/不匹配
# WorldNum 是一個空數組。

Sub Main()
    # Bridge.GetStaticTiles包括來自該單元的TNext鏈的Static、Multi和Item；Land 除外。
    # 這不是 Pascal 記錄或巢狀三元素記錄的陣列。

    # Bridge.GetStaticTiles包括來自該單元的TNext鏈的Static、Multi和Item；Land 除外。這不是 Pascal 記錄或巢狀三元素記錄的陣列。
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**參數與執行說明:**

- Bridge.GetStaticTiles包括來自該單元的TNext鏈的Static、Multi和Item；Land 除外。這不是 Pascal 記錄或巢狀三元素記錄的陣列。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取儲存格中目前卡片的平面 static 記錄。
#
# Array Integer，三元組 [graphic、Z、hue、graphic、Z、hue，...]。卡片遺失/不匹配
# WorldNum 是一個空數組。

Sub Main()
    # 記錄數 = GetArrayLength(result)/3。只讀取下載的資料；不
    # 向伺服器發出未知幾何形狀的請求。

    # 記錄數 = GetArrayLength(result)/3。只讀取下載的資料；沒有向伺服器發送未知幾何圖形的請求。
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**參數與執行說明:**

- 記錄數 = GetArrayLength(result)/3。只讀取下載的資料；沒有向伺服器發送未知幾何圖形的請求。

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
