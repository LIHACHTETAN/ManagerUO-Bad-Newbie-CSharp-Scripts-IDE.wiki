# UO.SetBadLocation

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將 X/Y 加入以下路線 MoveXY、NewMoveXY、MoveXYZ、PMove 的禁止小區清單中，並要求 GetPathArray/GetPathArray3D。

## 完整語法

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

## 參數

- `X` — 世界X排除細胞。
- `Y` — 世界Y排除細胞。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

## 行為

- 鑰匙由X/Y（無卡）和Z組成。座標必須是0..65535以內的整數；超出範圍會導致腳本錯誤。
- 禁止適用於呼叫腳本的 runtime。新的路由或請求會收到它的快照。已運行的路線會保存其快照，包括內部重新計算。更改清單後，開始新的路線。
- 這不是地圖更改：正常手動移動和其他 runtime 的路線不會受到此禁令。你可以離開原來的方塊，即使它被標記為禁止。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

將 X/Y 加入以下路線 MoveXY、NewMoveXY、MoveXYZ、PMove 的禁止小區清單中，並要求 GetPathArray/GetPathArray3D。

報名表：
```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

鑰匙由X/Y（無卡）和Z組成。座標必須是0..65535以內的整數；超出範圍會導致腳本錯誤。

測試片段C#：
```csharp
case "setbadlocation":
                {
                    int x = Arg(0), y = Arg(1);
                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");
                    state.BadLocations.Add(x + "," + y);
                    return InjectionValue.Unit;
                }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。


## 範例

### 從計算中排除相鄰單元格

```vb
# 從計算中排除相鄰單元格
#
# 將 X/Y 加入以下路線 MoveXY、NewMoveXY、MoveXYZ 的禁止小區清單中，
# PMove 並請求 GetPathArray/GetPathArray3D。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # X/Y - 角色東邊的儲存格。
    # 如果可以遍歷，則返回另一個完整路徑；角色不動。

    UO.SetBadLocation(UO.GetX() + 1, UO.GetY())
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**參數與執行說明:**

- X/Y - 角色東邊的儲存格。
- 如果可以遍歷，則返回另一個完整路徑；角色不動。

### 新增兩個單元格

```vb
# 新增兩個單元格
#
# 將 X/Y 加入以下路線 MoveXY、NewMoveXY、MoveXYZ 的禁止小區清單中，
# PMove 並請求 GetPathArray/GetPathArray3D。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # 每次呼叫都會新增一對 X/Y。
    # 重複一對不會產生第二個單獨的禁令； Z 不是參數。

    UO.SetBadLocation(1445, 1690)
    UO.SetBadLocation(1445, 1691)
END SUB
```

**參數與執行說明:**

- 每次呼叫都會新增一對 X/Y。
- 重複一對不會產生第二個單獨的禁令； Z 不是參數。

### 在新路線之前清除應用程式禁令

```vb
# 在新路線之前清除應用程式禁令
#
# 將 X/Y 加入以下路線 MoveXY、NewMoveXY、MoveXYZ 的禁止小區清單中，
# PMove 並請求 GetPathArray/GetPathArray3D。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # ClearBadLocationList 刪除所有已儲存的物件。
    # 仍考慮自然地圖障礙。

    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**參數與執行說明:**

- ClearBadLocationList 刪除所有已儲存的物件。
- 仍考慮自然地圖障礙。

---

[ru](API-UO-SetBadLocation) · [en](API-UO-SetBadLocation-en) · [uk](API-UO-SetBadLocation-uk) · [de](API-UO-SetBadLocation-de) · [fr](API-UO-SetBadLocation-fr) · [it](API-UO-SetBadLocation-it) · [es](API-UO-SetBadLocation-es) · [zh-tw](API-UO-SetBadLocation-zh-tw) · [ja](API-UO-SetBadLocation-ja) · [ko](API-UO-SetBadLocation-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
