# UO.FontColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

設定此腳本後續本地 UO.UOAMessage 的 hue。不要改變角色的語音顏色、常規 UO.Print、InfoFindList 或 IDE 的主題。

## 完整語法

```text
UO.FontColor(color:Any) -> Unit
```

## 參數

- `color` — 強制數字索引 hue 0..65535，例如 0x0044。這不是RGB。裡面儲存的是Integer，輸出時轉換成ushort；-1不代表重置，而是變成65535。新runtime的起始值為0x03B2。沒有論證就沒有形式。

## 傳回值

Unit：無結果、舊色或成功標誌。若要稍後恢復設置，請將選定的 hue 儲存在腳本變數中。

## 行為

- 僅修改state.FontColor，不列印訊息或發送網路封包。
- 有效直至同一 runtime 中的下一個 FontColor。另一個獨立的腳本有它自己的狀態。 UO.Print(text,color)直接設定顏色，不讀取FontColor。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteLegacyManualAlias

FontColor將數值儲存在 state.FontColor中；UOAMessage 讀取它並將文字傳遞給 bridge.Print。

此設定屬於目前runtime；兩個指令 Unit 的結果。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

重載 Print(color,msg) 將顏色帶到 16 位元 hue。

這是客戶端的本機輸出，而不是角色的伺服器語音。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

將文字傳輸到標準底線/日誌並將訊息複製到 IDE 輸出。

IDE 中條目的存在本身並不會驗證實際的渲染顏色。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

對於不改變狀態的一則訊息，可以使用 UO.Print(text,color)。


## 範例

### 突出顯示庫存提醒

```vb
SUB Main()
    # Hue 僅在此腳本中由以下 UOAMessage 使用。
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**參數與執行說明:**

- 0x0021 — 索引 hue；最終顏色取決於客戶的 hues 檔案。訊息本地可見；它不是由角色說出來的。

### 一般顏色通知程序

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue - 顏色索引，text - 本地訊息，而不是伺服器上的語音。
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**參數與執行說明:**

- 完整的 Notice 接受文本和 hue。最後安裝的 hue 保留用於該 runtime 的下一個 UOAMessage。這裡沒有內建的 FontColor() 可供閱讀。

### 傳回已知的基色

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # 這是給定的基本設置，而不是先前顏色的讀數。
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**參數與執行說明:**

- 0x03B2是新runtime的FontColor的初始值。 Finally 在正常完成/錯誤處理的情況下準確地返回所選的基礎；它不會恢復未知的先前值。

---

[ru](API-UO-FontColor) · [en](API-UO-FontColor-en) · [uk](API-UO-FontColor-uk) · [de](API-UO-FontColor-de) · [fr](API-UO-FontColor-fr) · [it](API-UO-FontColor-it) · [es](API-UO-FontColor-es) · [zh-tw](API-UO-FontColor-zh-tw) · [ja](API-UO-FontColor-ja) · [ko](API-UO-FontColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
