# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

不含參數，開啟活動伺服器指南清單；有一個參數 - 所選阿甘的詳細檢查員。

## 完整語法

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

## 參數

- `gump` — 可選視窗選擇器。 Integer 或數字字串：首先搜尋 GumpID/serial 的精確匹配，然後搜尋與 0 的索引。 -1 是該腳本選擇的 Gump，如果它不存在，則它是目前清單中的最後一個。其他負Integer保留32位元ID。這是一個選擇器，與 NumGump* 中嚴格的 GumpIndex 相反。

## 傳回值

Unit - 不回傳任何內容。此結果不能解釋為伺服器或Boolean的確認。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 檢查器顯示 serial/GumpID、位置、尺寸、頁面、按鈕及其 ButtonID、開關、輸入欄位和控制樹。可以選擇和複製文字。
- 不帶參數的 InfoGump 使用所選/最後一個視窗。不含參數的InfoGumps顯示所有視窗的索引表和ID。這兩個指令的參數都會開啟一個視窗的詳細檢查器。
- 開啟詳細檢查器使被檢查的口令選擇為SendGumpSelect(buttonId)。如果沒有窗口，則顯示一則訊息；這不會傳回 Boolean。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. InfoGumps

不含參數，開啟活動伺服器指南清單；有一個參數 - 所選阿甘的詳細檢查員。

報名表：
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `InfoGumps`.

#### 2. InfoGumps

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

檢查器顯示 serial/GumpID、位置、尺寸、頁面、按鈕及其 ButtonID、開關、輸入欄位和控制樹。可以選擇和複製文字。

測試片段C#：
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `InfoGumps`.

#### 3. ShowGumpListInspector

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

不帶參數的 InfoGump 使用所選/最後一個視窗。不含參數的InfoGumps顯示所有視窗的索引表和ID。這兩個指令的參數都會開啟一個視窗的詳細檢查器。

測試片段C#：
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ShowGumpListInspector`.

Unit - 不回傳任何內容。此結果不能解釋為伺服器或Boolean的確認。


## 範例

### 打開檢查器

```vb
# 打開檢查器
#
# 不含參數，開啟活動伺服器指南清單；有參數 - 詳細檢查員
# 選擇了阿甘。
#
# Unit - 不回傳任何內容。結果不能被解釋為來自伺服器的確認或
# Boolean.

SUB Main()
    # 無參數：InfoGump 顯示所選/最後一個窗口，InfoGumps 顯示窗口列表。

    UO.InfoGumps()
END SUB
```

**參數與執行說明:**

- 無參數：InfoGump 顯示所選/最後一個窗口，InfoGumps 顯示窗口列表。

### 研究具體ID

```vb
# 研究具體ID
#
# 不含參數，開啟活動伺服器指南清單；有參數 - 詳細檢查員
# 選擇了阿甘。
#
# Unit - 不回傳任何內容。結果不能被解釋為來自伺服器的確認或
# Boolean.

SUB Main()
    # 0x87654321 是具有最高有效位元的 ID 的範例。精確比較，不被上一個替換
    # 視窗。

    UO.InfoGumps(0x87654321)
END SUB
```

**參數與執行說明:**

- 0x87654321 是具有最高有效位元的 ID 的範例。它被精確地比較並且不被最後一個視窗取代。

### 查看列表，然後查看特定窗口

```vb
# 查看列表，然後查看特定窗口
#
# 不含參數，開啟活動伺服器指南清單；有參數 - 詳細檢查員
# 選擇了阿甘。
#
# Unit - 不回傳任何內容。結果不能被解釋為來自伺服器的確認或
# Boolean.

SUB Main()
    # 第一次呼叫顯示列表。然後讀取第一個視窗的GumpID並詳細
    # 檢查員；如果ID相同，則選擇第一個匹配。

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**參數與執行說明:**

- 第一次呼叫顯示列表。然後讀取第一個視窗的GumpID並開啟詳細檢查器；如果ID相同，則選擇第一個符合。

---

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
