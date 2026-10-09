# UO.UpdateFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

取代現有本地地圖圖形的描述。

## 完整語法

```text
UO.UpdateFigure(FigureID:Any, figure:Any) -> Any
```

## 參數

- `FigureID` — Integer ID 到 state.MapFigures，由 AddFigure 產生。未知的 ID 給出 0。
- `figure` — Array 或一行 |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]。至少第一個 9 數字欄位； worldNum 預設當前地圖， text 預設為空。
- `figure[0] (kind)` — kind 必須是 0..4，coord 是 0..1，FigureID 必須大於 0。不符合時 WorldMapGump.SetYokoMapFigure 傳回 0。
- `figure[1] (coord)` — kind 必須是 0..4，coord 是 0..1，FigureID 必須大於 0。不符合時 WorldMapGump.SetYokoMapFigure 傳回 0。

## 傳回值

Integer Boolean：1 - 解析成功，bridge.SetMapFigure返回非零結果，之後記錄被更新；0 - 無 ID、結構/數位文字欄位錯誤或 bridge 失敗。

## 行為

- TryMapFigureArg 接受 Array 或 |String。第一個9欄位被轉換；數字文字由 TryStr2Int 檢查。不支援的視圖/簡短符號 - 0，其他視圖轉換錯誤可能會中斷腳本。
- 如果 bridge 失敗，則不會取代現有的 runtime 記錄。如果成功，SerializeMapFigure 將與 10 數位欄位和文字一起保存。該圖僅是本地的，不是伺服器專案。
- kind：0 線、1 橢圓（32 段輪廓）、2 矩形輪廓、3 箭頭、4 文字。coord=0 將世界座標轉成地圖位置；coord=1 使用相對繪圖區域的像素。x1/y1、x2/y2 是端點或邊界；世界箭頭 x2=y2=0 時，由 Player 指向 x1/y1。color 是 0x00BBGGRR（低位元組為紅色），用於輪廓。brushColor/brushStyle 只儲存、不參與渲染，沒有填色。worldNum<0 在所有地圖顯示，否則只顯示於指定地圖。文字使用地圖字型畫在第一點（非文字圖形偏移 3 像素），不使用輪廓顏色。
- WorldMapGump 將圖形存在行程內的靜態字典。同一世界/設定檔的腳本、聊天與巨集共用 GetPersistentState 及 ID 計數器；不同 Manager 行程不共用圖形。World.Clear/YokoScripts.Clear 與載入設定檔狀態不清除或還原此字典（僅還原 UserStatics）。因此圖形可能在同一行程切換世界/設定檔後保留，並依 worldNum 篩選；新狀態可能重用既有圖形 ID。ClearFigures 明確清除圖形與目前狀態的記錄。成功表示資料已儲存或刪除，不代表已畫在地圖上。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

取代現有本地地圖圖形的描述。

TryMapFigureArg 接受 Array 或 |String。第一個9欄位被轉換；數字文字由 TryStr2Int 檢查。不支援的視圖/簡短符號 - 0，其他視圖轉換錯誤可能會中斷腳本。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. TryMapFigureArg

TryMapFigureArg 接受 Array 或 |String。第一個9欄位被轉換；數字文字由 TryStr2Int 檢查。不支援的視圖/簡短符號 - 0，其他視圖轉換錯誤可能會中斷腳本。

如果 bridge 失敗，則不會取代現有的 runtime 記錄。如果成功，SerializeMapFigure 將與 10 數位欄位和文字一起保存。該圖僅是本地的，不是伺服器專案。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TryMapFigureArg`.

#### 3. SetMapFigure

如果 bridge 失敗，則不會取代現有的 runtime 記錄。如果成功，SerializeMapFigure 將與 10 數位欄位和文字一起保存。該圖僅是本地的，不是伺服器專案。

Integer Boolean：1 - 解析成功，bridge.SetMapFigure返回非零結果，之後記錄被更新；0 - 無 ID、結構/數位文字欄位錯誤或 bridge 失敗。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetMapFigure`.

#### 4. DrawYokoMapFigures

kind：0 線、1 橢圓（32 段輪廓）、2 矩形輪廓、3 箭頭、4 文字。coord=0 將世界座標轉成地圖位置；coord=1 使用相對繪圖區域的像素。x1/y1、x2/y2 是端點或邊界；世界箭頭 x2=y2=0 時，由 Player 指向 x1/y1。color 是 0x00BBGGRR（低位元組為紅色），用於輪廓。brushColor/brushStyle 只儲存、不參與渲染，沒有填色。worldNum<0 在所有地圖顯示，否則只顯示於指定地圖。文字使用地圖字型畫在第一點（非文字圖形偏移 3 像素），不使用輪廓顏色。

kind：0 線、1 橢圓（32 段輪廓）、2 矩形輪廓、3 箭頭、4 文字。coord=0 將世界座標轉成地圖位置；coord=1 使用相對繪圖區域的像素。x1/y1、x2/y2 是端點或邊界；世界箭頭 x2=y2=0 時，由 Player 指向 x1/y1。color 是 0x00BBGGRR（低位元組為紅色），用於輪廓。brushColor/brushStyle 只儲存、不參與渲染，沒有填色。worldNum<0 在所有地圖顯示，否則只顯示於指定地圖。文字使用地圖字型畫在第一點（非文字圖形偏移 3 像素），不使用輪廓顏色。

專案來源: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 功能 `DrawYokoMapFigures`.

#### 5. YokoFigureColor

kind：0 線、1 橢圓（32 段輪廓）、2 矩形輪廓、3 箭頭、4 文字。coord=0 將世界座標轉成地圖位置；coord=1 使用相對繪圖區域的像素。x1/y1、x2/y2 是端點或邊界；世界箭頭 x2=y2=0 時，由 Player 指向 x1/y1。color 是 0x00BBGGRR（低位元組為紅色），用於輪廓。brushColor/brushStyle 只儲存、不參與渲染，沒有填色。worldNum<0 在所有地圖顯示，否則只顯示於指定地圖。文字使用地圖字型畫在第一點（非文字圖形偏移 3 像素），不使用輪廓顏色。

kind：0 線、1 橢圓（32 段輪廓）、2 矩形輪廓、3 箭頭、4 文字。coord=0 將世界座標轉成地圖位置；coord=1 使用相對繪圖區域的像素。x1/y1、x2/y2 是端點或邊界；世界箭頭 x2=y2=0 時，由 Player 指向 x1/y1。color 是 0x00BBGGRR（低位元組為紅色），用於輪廓。brushColor/brushStyle 只儲存、不參與渲染，沒有填色。worldNum<0 在所有地圖顯示，否則只顯示於指定地圖。文字使用地圖字型畫在第一點（非文字圖形偏移 3 像素），不使用輪廓顏色。

專案來源: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 功能 `YokoFigureColor`.

#### 6. GetPersistentState

WorldMapGump 將圖形存在行程內的靜態字典。同一世界/設定檔的腳本、聊天與巨集共用 GetPersistentState 及 ID 計數器；不同 Manager 行程不共用圖形。World.Clear/YokoScripts.Clear 與載入設定檔狀態不清除或還原此字典（僅還原 UserStatics）。因此圖形可能在同一行程切換世界/設定檔後保留，並依 worldNum 篩選；新狀態可能重用既有圖形 ID。ClearFigures 明確清除圖形與目前狀態的記錄。成功表示資料已儲存或刪除，不代表已畫在地圖上。

WorldMapGump 將圖形存在行程內的靜態字典。同一世界/設定檔的腳本、聊天與巨集共用 GetPersistentState 及 ID 計數器；不同 Manager 行程不共用圖形。World.Clear/YokoScripts.Clear 與載入設定檔狀態不清除或還原此字典（僅還原 UserStatics）。因此圖形可能在同一行程切換世界/設定檔後保留，並依 worldNum 篩選；新狀態可能重用既有圖形 ID。ClearFigures 明確清除圖形與目前狀態的記錄。成功表示資料已儲存或刪除，不代表已畫在地圖上。

專案來源: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 功能 `GetPersistentState`.

#### 7. SetYokoMapFigure

kind 必須是 0..4，coord 是 0..1，FigureID 必須大於 0。不符合時 WorldMapGump.SetYokoMapFigure 傳回 0。

kind 必須是 0..4，coord 是 0..1，FigureID 必須大於 0。不符合時 WorldMapGump.SetYokoMapFigure 傳回 0。

專案來源: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 功能 `SetYokoMapFigure`.

如果 bridge 失敗，則不會取代現有的 runtime 記錄。如果成功，SerializeMapFigure 將與 10 數位欄位和文字一起保存。該圖僅是本地的，不是伺服器專案。


## 範例

### 直接來電

```vb
# 直接來電
#
# 取代現有本地地圖圖形的描述。
#
# Integer Boolean：1 - 解析成功且bridge.SetMapFigure傳回非零結果，之後
# 為什麼該條目已更新； 0 - 無 ID、結構/數字文字欄位錯誤或 bridge
# 拒絕了。

Sub Main()
    # 取代現有本地地圖圖形的描述。

    # 取代現有本地地圖圖形的描述。
    Dim figure(8)
    figure[0] = 0
    figure[1] = 0
    figure[2] = 100
    figure[3] = 100
    figure[4] = 101
    figure[5] = 101
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**參數與執行說明:**

- 取代現有本地地圖圖形的描述。

### 顯式選項

```vb
# 顯式選項
#
# 取代現有本地地圖圖形的描述。
#
# Integer Boolean：1 - 解析成功且bridge.SetMapFigure傳回非零結果，之後
# 為什麼該條目已更新； 0 - 無 ID、結構/數字文字欄位錯誤或 bridge
# 拒絕了。

Sub Main()
    # TryMapFigureArg 接受 Array 或 |String。第一個9欄位被轉換；數位文字
    # TryStr2Int 已檢查。不支援的視圖/短條目 - 0，轉換錯誤
    # 其他類型可以中斷腳本。

    # TryMapFigureArg 接受 Array 或 |String。第一個9欄位被轉換；數字文字由 TryStr2Int 檢查。不支援的視圖/簡短符號 - 0，其他視圖轉換錯誤可能會中斷腳本。
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.UpdateFigure(id, figure))
        UO.RemoveFigure(id)
    End If
End Sub
```

**參數與執行說明:**

- TryMapFigureArg 接受 Array 或 |String。第一個9欄位被轉換；數字文字由 TryStr2Int 檢查。不支援的視圖/簡短符號 - 0，其他視圖轉換錯誤可能會中斷腳本。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 取代現有本地地圖圖形的描述。
#
# Integer Boolean：1 - 解析成功且bridge.SetMapFigure傳回非零結果，之後
# 為什麼該條目已更新； 0 - 無 ID、結構/數字文字欄位錯誤或 bridge
# 拒絕了。

Sub Main()
    # 如果 bridge 失敗，則不會取代現有的 runtime 記錄。如果成功則保存
    # SerializeMapFigure 與 10 數位欄位和文字。該圖只是本地的，不是伺服器端的
    # 主題。

    # 如果 bridge 失敗，則不會取代現有的 runtime 記錄。如果成功，SerializeMapFigure 將與 10 數位欄位和文字一起保存。該圖僅是本地的，不是伺服器專案。
    Dim figure = "0|0|100|100|101|101|0|0|0"
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**參數與執行說明:**

- 如果 bridge 失敗，則不會取代現有的 runtime 記錄。如果成功，SerializeMapFigure 將與 10 數位欄位和文字一起保存。該圖僅是本地的，不是伺服器專案。

---

[ru](API-UO-UpdateFigure) · [en](API-UO-UpdateFigure-en) · [uk](API-UO-UpdateFigure-uk) · [de](API-UO-UpdateFigure-de) · [fr](API-UO-UpdateFigure-fr) · [it](API-UO-UpdateFigure-it) · [es](API-UO-UpdateFigure-es) · [zh-tw](API-UO-UpdateFigure-zh-tw) · [ja](API-UO-UpdateFigure-ja) · [ko](API-UO-UpdateFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
