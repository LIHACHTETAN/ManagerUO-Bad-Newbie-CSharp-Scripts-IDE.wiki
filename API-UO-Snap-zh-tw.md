# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

儲存客戶端圖形視窗的快照。

## 完整語法

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## 參數

- `name` — 可選檔案名稱。 .jpg/.jpeg 選擇 JPEG，其他/無 – PNG。名稱中的目錄被刪除；僅使用基本名稱。
- `file` — 可選檔案名稱。 .jpg/.jpeg 選擇 JPEG，其他/無 – PNG。名稱中的目錄被刪除；僅使用基本名稱。
- `quality` — 可選Integer，預設100，僅限1..100。影響JPEG；PNG 不使用 lossy quality。
- `includeUI` — 可選Boolean，預設TRUE。 FALSE 在沒有 UI 的情況下繪製世界/照明。

## 傳回值

Integer Boolean：1 - 影像檔案已儲存，0 - 擷取/寫入錯誤。如果沒有圖形窗口，RequireGameView 會在 TakeScreenshot 之前拋出錯誤。

## 行為

- TakeScreenshot 寫入 ExecutablePath/Data/Client/Screenshots，清除無效的名稱字符，如果為空則自動按日期選擇名稱，如果存在現有文件則添加 _2/_3。不使用任意絕對路徑。
- 從UI讀取backbuffer；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG 暫時設定 FNA_GRAPHICS_JPEG_SAVE_QUALITY 帶恢復；PNG SaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Snap

儲存客戶端圖形視窗的快照。

TakeScreenshot 寫入 ExecutablePath/Data/Client/Screenshots，清除無效的名稱字符，如果為空則自動按日期選擇名稱，如果存在現有文件則添加 _2/_3。不使用任意絕對路徑。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Snap`.

#### 2. Snap

TakeScreenshot 寫入 ExecutablePath/Data/Client/Screenshots，清除無效的名稱字符，如果為空則自動按日期選擇名稱，如果存在現有文件則添加 _2/_3。不使用任意絕對路徑。

從UI讀取backbuffer；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG 暫時設定 FNA_GRAPHICS_JPEG_SAVE_QUALITY 帶恢復；PNG SaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Snap`.

#### 3. TakeScreenshot

從UI讀取backbuffer；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG 暫時設定 FNA_GRAPHICS_JPEG_SAVE_QUALITY 帶恢復；PNG SaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。

Integer Boolean：1 - 影像檔案已儲存，0 - 擷取/寫入錯誤。如果沒有圖形窗口，RequireGameView 會在 TakeScreenshot 之前拋出錯誤。

專案來源: `src/ClassicUO.Client/GameController.cs`; 功能 `TakeScreenshot`.

從UI讀取backbuffer；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG 暫時設定 FNA_GRAPHICS_JPEG_SAVE_QUALITY 帶恢復；PNG SaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。


## 範例

### 直接來電

```vb
# 直接來電
#
# 儲存客戶端圖形視窗的快照。
#
# Integer Boolean：1 - 影像檔案已儲存，0 - 擷取/寫入錯誤。無圖形視窗
# RequireGameView 在 TakeScreenshot 之前拋出錯誤。

Sub Main()
    # 儲存客戶端圖形視窗的快照。

    # 儲存客戶端圖形視窗的快照。
    UO.Print(UO.Snap())
End Sub
```

**參數與執行說明:**

- 儲存客戶端圖形視窗的快照。

### 顯式選項

```vb
# 顯式選項
#
# 儲存客戶端圖形視窗的快照。
#
# Integer Boolean：1 - 影像檔案已儲存，0 - 擷取/寫入錯誤。無圖形視窗
# RequireGameView 在 TakeScreenshot 之前拋出錯誤。

Sub Main()
    # TakeScreenshot寫入ExecutablePath/Data/Client/Screenshots，清除無效字元
    # 名稱，如果為空白則自動按日期選擇名稱，如果存在檔案則新增 _2/_3。
    # 不使用任意絕對路徑。

    # TakeScreenshot 寫入 ExecutablePath/Data/Client/Screenshots，清除無效的名稱字符，如果為空則自動按日期選擇名稱，如果存在現有文件則添加 _2/_3。不使用任意絕對路徑。
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**參數與執行說明:**

- TakeScreenshot 寫入 ExecutablePath/Data/Client/Screenshots，清除無效的名稱字符，如果為空則自動按日期選擇名稱，如果存在現有文件則添加 _2/_3。不使用任意絕對路徑。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 儲存客戶端圖形視窗的快照。
#
# Integer Boolean：1 - 影像檔案已儲存，0 - 擷取/寫入錯誤。無圖形視窗
# RequireGameView 在 TakeScreenshot 之前拋出錯誤。

Sub Main()
    # 從UI讀取backbuffer；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG 暫時設定
    # FNA_GRAPHICS_JPEG_SAVE_QUALITY 帶恢復；PNG SaveAsPng。 TakeScreenshot 內部錯誤
    # 記錄並給出 0。

    # 從UI讀取backbuffer；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG 暫時設定 FNA_GRAPHICS_JPEG_SAVE_QUALITY 帶恢復；PNG SaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**參數與執行說明:**

- 從UI讀取backbuffer；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG 暫時設定 FNA_GRAPHICS_JPEG_SAVE_QUALITY 帶恢復；PNG SaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
