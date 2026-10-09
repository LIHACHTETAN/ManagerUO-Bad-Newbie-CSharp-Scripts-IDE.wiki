# UO.GetStaticArt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從已安裝的圖形檔案 Ultima Online 中取得一張 Graphic 的圖像，並以 BMP 格式將其返回到記憶體中。對於檢查遊戲資源、圖示大小、讀取像素顏色以及比較項目的彩色版本非常有用。該命令本身不會打開視窗、儲存檔案或搜尋世界中的項目。

## 完整語法

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```

## 參數

- `ObjType` — static art 部分中的強制 Graphic/type：整數 0..65535，具有相同數字或儲存名稱 AddType 的字串。例如0x0EED就是疊金藝術。這不是物品的serial，不是map/tile座標，也不是身體的動畫編號。要獲得已載入物品的藝術效果，請傳遞 UO.GetType(item)，其中 item 是其 serial。當數值type超出範圍時，得到空數組；未知的字串名稱會導致轉換錯誤。
- `Hue` — 強制整數顏色值：0－藝術品的原始顏色；客戶端檔案中的正值是 hue。數字字串是可接受的，包括結果 UO.GetColor(item)。該值限制在 0..65535 範圍內：負數變為 0，太大 - 變為 65535。這裡的-1並不代表任何顏色。 PartialHue 旗幟藝術採用局部著色；對於其他人 - 完成。特定 hue 的結果取決於載入的顏色表。

## 傳回值

Array 是一個一維數組 Integer，每個元素 0..255 代表完整 BMP 檔案的一個位元組，從檔案頭開始。使用 0 進行索引。它不是 Boolean，不是 ID，不是路徑，不是 Bitmap 對象，也不是 RGB 顏色陣列。空數組意味著數字 type 無效、美術遺失或未載入所需的遊戲檔案。看標題前先檢查GetArrayLength；空數組不等於數字 0。

## 行為

- 恰好需要兩個參數。讀取是從客戶端的本機資源執行的，無需向伺服器發出請求。世界上某個物體的存在並不是必需的。對於mobile，GetType中的數字表示body；這裡，相同的編號涉及不同的資源部分，並且不提供角色動畫的圖像。
- 結果格式：未壓縮 24-bit BMP。位元組[0]=66 和 [1]=77 — BM; [2..5] — 整個檔案的大小； [10..13] - 像素開始，現在 54; [14..17] - 尺寸 DIB- 標題，現在 40; [18..21] - 寬度; [22..25]——正高度； [26..27] — 1 飛機; [28..29] — 24 蝙蝠。寫入的多位元組數字 little-endian.
- 每個像素佔用三個字節，順序為B、G、R。這些行從下到上，並用零位元組填滿到 4 的倍數。字串長度 = Int((width * 3 + 3) / 4) * 4。對於從左上角開始的座標 x、y，偏移量 = 54 + (height - 1 - y) * stride + x * 3。訪問之前檢查數組的邊界和大小。
- 未保留原始藝術的透明度：此處 BMP 不包含 alpha。透明背景變成黑色，透過結果無法將其與原來的黑色像素區分開來。不涉及截圖、遊戲視窗縮放、光線、可見範圍和物件座標。
- 對於每次調用，都會產生一個圖像數組。如果您多次需要藝術，請將結果保存到變數中並再次處理。不要為循環內的每個像素呼叫載入/著色。相同的參數和未更改的檔案給出相同的結果；不同的hue不需要改變每個像素，尤其是PartialHue。
- 真正的 .bmp 需要精確位元組的二進位輸出，而不需要文字編碼。常規 File.WriteLine 或 JsonSave 不會建立 BMP。下面的範例處理記憶體中的數組，並不保證不存在的 File.WriteBytes 的存在。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

透過數值轉換將 ObjType 轉換為 ResolveType、Hue。調用bridge.GetStaticArt。

每個 byte 結果都會變成 BASIC Array 內的 Integer。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticArt

在遊戲流上，它檢查 type 和資源載入。新增分區偏移量 static art，然後讀取 ArtInfo。

如果沒有像素，則傳回空的 int[]。正 width/height 用於 BMP 標頭。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

#### 3. GetStaticArt

形成 54 位元組的標頭；限制 hue，考慮 PartialHue。它以相反的順序遍歷各行並對齊寫入 BGR。

返回完整的 24-bit BMP 作為 int[]；像素透明度不會傳輸到輸出格式。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

這是資源到位元組數組的本地轉換。顯示視窗和儲存到磁碟都不是該命令的一部分。


## 範例

### 在自己處理之前檢查圖示大小

```vb
FUNCTION ArtSizeField(bytes, offset)
    # Little-endian DWORD；僅呼叫已檢查的標頭。
    RETURN bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216
END FUNCTION

SUB Main()
    # 0x0EED - Graphic 金； 0 - 原色。
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    IF GetArrayLength(bmp) < 54 THEN
        UO.Print("Gold art is unavailable")
        RETURN
    END IF
    VAR width = ArtSizeField(bmp, 18)
    VAR height = ArtSizeField(bmp, 22)
    # 例如，您的網格設計為可容納最大 64x64 的圖像。
    IF width > 64 OR height > 64 THEN
        UO.Print("Use a larger cell for this icon")
        RETURN
    END IF
    UO.Print("Icon fits: " + CStr(width) + " x " + CStr(height))
END SUB
```

**參數與執行說明:**

- ObjType=0x0EED 選擇資源，Hue=0 保留原始色彩。在讀取偏移量 18 和 22 之前檢查陣列。 64 是範例本身的限制，而不是指令限制。
- ArtSizeField 是使用者函數 BASIC，而不是指令 UO。增加四個字節，權重為 1、256、65536、16777216。該腳本可以幫助您選擇單元格的大小；不會自動建立一個 Gump。

### 考慮反轉行 BMP 計算 RGB 像素

```vb
FUNCTION ArtPixelRGB(bmp, x, y)
    IF GetArrayLength(bmp) < 54 THEN
        RETURN -1
    END IF
    VAR width = bmp[18] + bmp[19]*256 + bmp[20]*65536 + bmp[21]*16777216
    VAR height = bmp[22] + bmp[23]*256 + bmp[24]*65536 + bmp[25]*16777216
    IF x < 0 OR y < 0 OR x >= width OR y >= height THEN
        RETURN -1
    END IF
    # Int 向下取整；該行被填滿為 4 位元組的倍數。
    VAR stride = Int((width * 3 + 3) / 4) * 4
    VAR offset = 54 + (height - 1 - y) * stride + x * 3
    IF offset + 2 >= GetArrayLength(bmp) THEN
        RETURN -1
    END IF
    # 在BMP中，順序是BGR，函數的結果是數字0xRRGGBB。
    RETURN bmp[offset+2]*65536 + bmp[offset+1]*256 + bmp[offset]
END FUNCTION

SUB Main()
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    VAR rgb = ArtPixelRGB(bmp, 0, 0)
    IF rgb < 0 THEN
        UO.Print("No pixel at this position")
        RETURN
    END IF
    IF rgb = 0 THEN
        UO.Print("Black pixel: may also be the original transparent background")
    END IF
END SUB
```

**參數與執行說明:**

- GetStaticArt 傳回 BMP； ArtPixelRGB 是此格式的一個單獨的範例函數。 x=0,y=0 表示影像的左上角像素，而不是世界座標。由於線路從下到上的順序，需要更換 height-1-y。
- 此函數傳回 RGB Integer 0..16777215，並僅使用 -1 作為缺少像素的指示符。黑色 0 是有效顏色，而不是 False，也不是錯誤。因此，檢查 IF rgb < 0 與 IF rgb = 0 分開。

### 比較同一藝術品的原作和彩繪版本

```vb
SUB Main()
    # 我們一次載入兩個數組，而不是在循環內。
    VAR original = UO.GetStaticArt(0x1F03, 0)
    VAR colored = UO.GetStaticArt(0x1F03, 0x0044)
    VAR size = GetArrayLength(original)
    IF size < 54 OR size <> GetArrayLength(colored) THEN
        UO.Print("Cannot compare these art resources")
        RETURN
    END IF
    VAR changed = 0
    # 我們跳過標題；比較圖像資料。
    FOR offset = 54 TO size - 1
        IF original[offset] <> colored[offset] THEN
            changed = changed + 1
        END IF
    NEXT
    IF changed = 0 THEN
        UO.Print("This hue did not change the exported bytes")
    ELSE
        UO.Print("Changed color bytes: " + CStr(changed))
    END IF
END SUB
```

**參數與執行說明:**

- 0x1F03 - Graphic 長袍；0 和 0x0044 - 原廠和精選 hue。相同的Graphic給出相同的尺寸。如果結果為空，則不開始比較。
- changed 計算顏色通道的不同位元組，而不是物件或像素數。一個像素最多可以改變三個位元組。 PartialHue，色表和原始顏色可能會使影像部分或全部相同；這並不是團隊錯誤的證據。

---

[ru](API-UO-GetStaticArt) · [en](API-UO-GetStaticArt-en) · [uk](API-UO-GetStaticArt-uk) · [de](API-UO-GetStaticArt-de) · [fr](API-UO-GetStaticArt-fr) · [it](API-UO-GetStaticArt-it) · [es](API-UO-GetStaticArt-es) · [zh-tw](API-UO-GetStaticArt-zh-tw) · [ja](API-UO-GetStaticArt-ja) · [ko](API-UO-GetStaticArt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
