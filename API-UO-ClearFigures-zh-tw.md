# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除所有自訂地圖形狀及其 runtime 條目。

## 完整語法

```text
UO.ClearFigures() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 清除 WorldMapGump.ClearYokoMapFigures 和 state.MapFigures。底圖和UserStatics沒有改變。
- ClearYokoMapFigures在此過程中清除靜態集合WorldMapGump，然後該指令清除其runtime state的MapFigures。此清理範圍由整個客戶端集合決定，而不僅僅是呼叫腳本的名稱。
- 一般使用者地圖標記（userMarkers.usr）會保留。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除所有自訂地圖形狀及其 runtime 條目。此階段稱為`ClearMapFigures`。 `MapFigures` 的狀態被讀取或改變。清潔 WorldMapGump.ClearYokoMapFigures 和 state.MapFigures。底圖和UserStatics沒有改變。 一般使用者地圖標記（userMarkers.usr）會保留。

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

`ClearMapFigures` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClearMapFigures`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 清除狀態

```vb
# 清除狀態
#
# 刪除所有自訂地圖形狀及其 runtime 條目。
#
# Unit - 沒有回傳值。

SUB Main()
    # 刪除所有自訂地圖形狀及其 runtime 條目。

    # 刪除所有自訂地圖形狀及其 runtime 條目。
    UO.ClearFigures()
END SUB
```

**參數與執行說明:**

- 刪除所有自訂地圖形狀及其 runtime 條目。

### 設定後清除

```vb
# 設定後清除
#
# 刪除所有自訂地圖形狀及其 runtime 條目。
#
# Unit - 沒有回傳值。

SUB Main()
    # 為目前地圖建立本機形狀，然後刪除所有自訂形狀。

    # 為目前地圖建立本機形狀，然後刪除所有自訂形狀。
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**參數與執行說明:**

- 為目前地圖建立本機形狀，然後刪除所有自訂形狀。

### 重新清洗

```vb
# 重新清洗
#
# 刪除所有自訂地圖形狀及其 runtime 條目。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除空集是可以接受的，並且不會建立新設定。

    # 清除空集是可以接受的，並且不會建立新設定。
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**參數與執行說明:**

- 清除空集是可以接受的，並且不會建立新設定。

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
