# UO.GetPathArray3D

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用高度控制和附加濾波器計算世界上兩點之間的完整路徑的陣列。

## 完整語法

```text
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```

## 參數

- `startX` — 初始世界X，0..65535。
- `startY` — 初始世界Y，0..65535。
- `startZ` — 初始高度 -128..127。
- `finishX` — 目標世界X、0..65535。
- `finishY` — 目標世界Y、0..65535。
- `finishZ` — 目標高度 -128..127。
- `map` — 目前載入的地圖編號，例如UO.WorldNum()。另一個映射給出一個空數組，包括匹配的 X/Y/Z。
- `accuracyXY` — 單元格中 X 和 Y 的公差：兩個偏差都必須在其範圍內。值限制在 0..20範圍內；0 需要精確的 X/Y。
- `accuracyZ` — 高度公差：abs（實際Z - 要求Z），受0..255限制。零需要精確的高度；255實際上解除了Z的限制。
- `run` — 強制兼容運行標誌。該請求不會移動任何東西；在這種形式中，Optimized 始終是 TRUE，因此 run 不會改變單元的順序或步數。
- `maxSteps` — 路徑邊數的可選限制，沒有起點。 0/負/缺席使用通用限值4096。此處對細胞進行計數，與 NewMoveXY 中觀察到的變化形成對比。
- `maxDistance` — 到目標的初始距離 max(abs(dx),abs(dy)) 的可選限制。 0/缺席會停用它。這不是遍歷過程中允許的偏差，也不是找到的路徑的長度。
- `avoidMobiles` — TRUE 不包括 X/Y 載入的字符，self 除外，透過呼叫開始時的快照；不考慮該過濾器的高度。預設FALSE。正常的客戶許可檢查仍然適用。
- `avoidStatics` — TRUE 排除具有任何 static 條目的儲存格，即使是可通過或處於不同高度的儲存格。預設FALSE。這是嚴格的過濾，而不僅僅是禁止不可逾越的圍牆。
- `allowDoors` — 即使關閉的門未通過正常檢查，TRUE 也允許透過找到的門磚進行試探性路徑。預設為 FALSE。門打不開；必須再次檢查執行期間的訪問、Z 和通暢性。
- `allowDiagonal` — TRUE/缺席允許八個方向帶角度檢查；FALSE - 只有四個前進方向。

## 傳回值

Array來自`[x,y,z]`記錄，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於 GetArrayLength(path)-1。空的 `[]` 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

## 行為

- 團隊只計算路線；它不會開始移動或打開門。使用 NewMoveXY/MoveXYZ 執行並檢查它們自己的結果。
- 搜尋透過考慮相鄰移動具有相同的成本來避免障礙；在恆定地圖上，尋找步數最少的路徑。檢查每根肋骨的實際通暢情況，包括客戶對角線的高度和限制。
- 開啟的節點不超過 4096，步數不超過 4096。即使路徑又長又複雜，工作限制也可能導致陣列為空；將長路線分成幾段。
- 在客戶端中，計算被分割成最多 32 節點的部分，節點之間的預算檢查約為 1 毫秒。兩次服務之間會檢查取消情況。讀取卡片仍保留在遊戲線程中；它不承諾固定的單一磁碟讀取時間。
- 驗證後地圖可能會發生變化：角色移動、門關閉、伺服器修正情況。產生的陣列是可用本地資料的計劃，而不是伺服器確認。
- SetBadLocation 排除單元格，SetBadObject 排除適當載入的世界物件周圍的區域。使用請求時您的 runtime 清單的快照；其他發射的禁令不會被繼承。不檢查起始單元格的狀態：它由呼叫程式碼指定。您不能使用牆內的任一 Z 作為有效的起始位置。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Register

使用高度控制和附加濾波器計算世界上兩點之間的完整路徑的陣列。團隊只計算路線；它不會開始移動或打開門。使用 NewMoveXY/MoveXYZ 執行並檢查它們自己的結果。搜尋透過考慮相鄰移動具有相同的成本來避免障礙；在恆定地圖上，尋找步數最少的路徑。檢查每根肋骨的實際通暢情況，包括客戶對角線的高度和限制。開啟的節點不超過 4096，步數不超過 4096。即使路徑又長又複雜，工作限制也可能導致陣列為空；將長路線分成幾段。在客戶端中，計算被分割為最多 32 節點的部分，節點之間的預算檢查約為 1 毫秒。兩次服務之間會檢查取消情況。讀取卡片仍保留在遊戲線程中；它不承諾固定的單一磁碟讀取時間。驗證後地圖可能會發生變化：角色移動、門關閉、伺服器修正情況。產生的陣列是可用本地資料的計劃，而不是伺服器確認。 SetBadLocation 排除單元格，SetBadObject 排除適當載入的世界物件周圍的區域。使用請求時您的 runtime 清單的快照；其他發射的禁令不會被繼承。不檢查起始單元格的狀態：它由呼叫程式碼指定。您不能使用牆內的任一 Z 作為有效的起始位置。

```csharp
                string[] names = { "startX", "startY", "startZ", "finishX", "finishY", "finishZ", "map", "accuracyXY", "accuracyZ", "run", "maxSteps", "maxDistance", "avoidMobiles", "avoidStatics", "allowDoors", "allowDiagonal" };
                metadata.Add(new NativeSubrutineDefinition("UO.GetPathArray3D", capturedArity,
                    values => CompactGetPathArray3D(values),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactGetPathArray3D", names, capturedArity,
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

外部指令的結果是`[x,y,z]`記錄中的Array，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於 GetArrayLength(path)-1。空的 `[]` 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。


## 範例

### 相同高度的路徑，具有精確的公差

```vb
# 相同高度的路徑，具有精確的公差
#
# 使用高度控制和附加濾波器計算世界上兩點之間的完整路徑的陣列。
#
# Array來自`[x,y,z]`記錄，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於
# GetArrayLength(path)-1。空的 `[]`
# 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

SUB Main()
    # 前三個值是原來的X/Y/Z；接下來的三個是目的。
    # map=WorldNum()、accuracyXY=0、accuracyZ=0 要求精確位置。 run=FALSE 不會觸發行走。

    # 前三個值是原來的X/Y/Z；接下來的三個是目的。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, FALSE)
    IF GetArrayLength(path) > 0 THEN
        UO.Print('Steps: ' + STR(GetArrayLength(path) - 1))
    END IF
END SUB
```

**參數與執行說明:**

- 前三個值是原來的X/Y/Z；接下來的三個是目的。
- map=WorldNum()、accuracyXY=0、accuracyZ=0 要求精確位置。 run=FALSE 不會觸發行走。

### 所有參數均附過濾器

```vb
# 所有參數均附過濾器
#
# 使用高度控制和附加濾波器計算世界上兩點之間的完整路徑的陣列。
#
# Array來自`[x,y,z]`記錄，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於
# GetArrayLength(path)-1。空的 `[]`
# 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

SUB Main()
    # 目標1445/1690/20; accuracyXY=1，accuracyZ=2;run=TRUE 仍然是相容性標誌。
    # maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE,
    # allowDiagonal=FALSE。數組可能為空。
    # 門間隙是一個規劃假設；不保證開放和通過。

    # 目標1445/1690/20; accuracyXY=1，accuracyZ=2;run=TRUE 仍然是相容性標誌。
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, TRUE, 80, 30, TRUE, FALSE, TRUE, FALSE)
    UO.Print('Points: ' + STR(GetArrayLength(path)))
END SUB
```

**參數與執行說明:**

- 目標1445/1690/20; accuracyXY=1，accuracyZ=2;run=TRUE 仍然是相容性標誌。
- maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE, allowDiagonal=FALSE。數組可能為空。
- 門間隙是一個規劃假設；不保證開放和通過。

### 讀取最後到達的點

```vb
# 讀取最後到達的點
#
# 使用高度控制和附加濾波器計算世界上兩點之間的完整路徑的陣列。
#
# Array來自`[x,y,z]`記錄，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於
# GetArrayLength(path)-1。空的 `[]`
# 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

SUB Main()
    # accuracyXY=2/accuracyZ=5 解析最近的合適點；maxSteps=100。
    # last 是計劃的最後一個條目，而不是角色的當前位置。球隊沒有動他。

    # accuracyXY=2/accuracyZ=5 解析最近的合適點；maxSteps=100。
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, FALSE, 100)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        VAR last = path[count - 1]
        UO.Print('X=' + STR(last[0]) + ' Y=' + STR(last[1]) + ' Z=' + STR(last[2]))
    END IF
END SUB
```

**參數與執行說明:**

- accuracyXY=2/accuracyZ=5 解析最近的合適點；maxSteps=100。
- last 是計劃的最後一個條目，而不是角色的當前位置。球隊沒有動他。

---

[ru](API-UO-GetPathArray3D) · [en](API-UO-GetPathArray3D-en) · [uk](API-UO-GetPathArray3D-uk) · [de](API-UO-GetPathArray3D-de) · [fr](API-UO-GetPathArray3D-fr) · [it](API-UO-GetPathArray3D-it) · [es](API-UO-GetPathArray3D-es) · [zh-tw](API-UO-GetPathArray3D-zh-tw) · [ja](API-UO-GetPathArray3D-ja) · [ko](API-UO-GetPathArray3D-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
