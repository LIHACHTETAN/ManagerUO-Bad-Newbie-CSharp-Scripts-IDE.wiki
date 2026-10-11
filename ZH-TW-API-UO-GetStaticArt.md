[Українська](API-UO-GetStaticArt) · [Русский](RU-API-UO-GetStaticArt) · [English](EN-API-UO-GetStaticArt) · [Deutsch](DE-API-UO-GetStaticArt) · [Français](FR-API-UO-GetStaticArt) · [Italiano](IT-API-UO-GetStaticArt) · [Español](ES-API-UO-GetStaticArt) · [繁體中文](ZH-TW-API-UO-GetStaticArt) · [日本語](JA-API-UO-GetStaticArt) · [한국어](KO-API-UO-GetStaticArt)

# UO.GetStaticArt

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

從已安裝的 Ultima Online 圖形檔案中取得單一圖形影像，並將其以 BMP 格式返回記憶體。對於檢查遊戲資源、圖示大小、讀取像素顏色以及比較項目的彩色版本非常有用。該命令本身不會打開視窗、儲存檔案或搜尋世界中的項目。

## 參數

- `ObjType` — 來自靜態藝術部分的強制圖形/type：整數0..65535、具有該數字的字串或儲存的名稱AddType。例如，0x0EED是一疊金子的藝術。這不是該項目的 serial、地圖/圖塊座標或主體動畫編號。要獲得加載項目的藝術，請傳遞UO.GetType(item)，其中項目是其serial。當數值type超出範圍時，結果為空數組；未知的字串名稱會導致轉換錯誤。
- `Hue` — 強制整數顏色值： 0 — 藝術作品的原始顏色；正值是來自客戶端檔案的hue。數字字串是可接受的，包括結果UO.GetColor(item)。該值限制在0..65535範圍內：負數變為0，太大則變為65535。這裡-1不代表任何顏色。 PartialHue旗幟藝術採用局部著色；對於其他人 - 完成。特定hue的結果取決於載入的顏色表。

## 傳回值

陣列是一個一維數組int，每個元素0..255代表完整的BMP檔案的一個位元組，從檔案頭開始。使用 0 進行索引。它不是bool，不是ID，不是路徑，不是Bitmap對象，也不是顏色數組RGB。空數組意味著數字 type 無效、美術遺失或未載入所需的遊戲檔案。看標題之前先看一下ArrayLength；空數組不等於數字0。

## 行為

- 恰好需要两个参数。读取是从客户端的本地资源执行的，无需向服务器发出请求。世界上某个物体的存在不是必需的。對於mobile，GetType中的數字意味著body；這裡，相同的編號涉及不同的資源部分，並且不提供角色動畫的圖像。
- 結果格式：未壓縮 24-bit BMP。位元組 [0]=66 和 [1]=77 — BM; [2..5] — 整個檔案的大小； [10..13] - 像素開始，現在 54; [14..17] - 尺寸 DIB- 標題，現在 40; [18..21] - 寬度; [22..25] ——正高度； [26..27] — 1 飛機; [28..29] — 24 蝙蝠。多位元組數字以小尾數法書寫。
- 每個像素按 B、G、R 的順序佔用三個位元組。這些行從下到上並用零位元組填充，最多為 4 的倍數。字串長度 = Int((寬度 * 3 + 3) / 4) * 4。對於從左上角開始的 x,y 座標，偏移量 = 54 + (高度 - 1 - y) * 步幅 + x * 3。訪問之前檢查數組的邊界和大小。
- 原始藝術的透明度未保留：BMP此處不包含alpha。透明背景變成黑色，透過結果無法將其與原來的黑色像素區分開來。不涉及截圖、遊戲視窗縮放、光線、可見範圍和物件座標。
- 對於每次調用，都會產生一個圖像數組。如果您多次需要藝術，請將結果保存到變數中並再次處理。不要為循環內的每個像素呼叫載入/著色。相同的參數和未更改的檔案給出相同的結果；不同的hue不需要改變每個像素，尤其是PartialHue。
- 真正的 .bmp 需要精確位元組的二進位輸出，而不需要文字編碼。常規 File.WriteLine 或 JsonSave 不會建立 BMP。下面的範例處理記憶體中的數組，並且不保證存在不存在的 File.WriteBytes。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。在自己處理之前檢查圖標大小 - 直接腳本

**參數與執行流程：**

- ObjType=0x0EED 選擇資源，Hue=0 保留原始顏色。在讀取偏移量18和22之前檢查陣列。 64 是範例自身的限制，而不是指令限制。
- ArtSizeField 是使用者定義函數C#，而不是UO 指令。新增權重為 1、256、65536、16777216 的四個位元組。該腳本可以幫助您選擇單元格的大小；不會自動建立一個 Gump。

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。考慮反轉線 BMP 計算像素的 RGB - 腳本函數

**參數與執行流程：**

- GetStaticArt 傳回BMP； ArtPixelRGB 是此格式的一個單獨的範例函數。 x=0,y=0表示影像的左上角像素，而非世界座標。由於線條從下到上的順序，需要替換高度-1-y。
- 此函數傳回 RGB int 0..16777215，並僅使用 -1 作為不存在像素的指示符。黑色0是有效顏色，不是false，也不是錯誤。因此， if rgb < 0 的測試與 if rgb = 0 的測試是分開的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。比較同一藝術的原始版本和彩色版本 - 腳本類

**參數與執行流程：**

- 0x1F03 — 圖案長袍； 0和0x0044是原始的和選擇的hue。相同的圖形具有相同的尺寸。如果結果為空，則不開始比較。
- 更改計算顏色通道的不同字節，而不是物件或像素數。一個像素最多可以改變三個位元組。 PartialHue，顏色表和原始顏色可能會導致影像部分或全部相同；這並不是團隊錯誤的證據。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
