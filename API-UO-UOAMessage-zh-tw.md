# UO.UOAMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將本地訊息列印到 ClassicUO，並將 hue 設定為 UO.FontColor。適用於庫存、路線狀態或階段完成情況的腳本通知。

## 完整語法

```text
UO.UOAMessage(text:Any) -> Unit
```

## 參數

- `text` — 強制性文字； Any 轉換為字串。對於複合訊息，請使用行和 CStr(number)。沒有目的地或網路通道選項；空白行並不表示操作成功。

## 傳回值

Unit：不傳回文字、日誌索引或 TRUE/FALSE。呼叫執行本地輸出；沒有返回顯示確認。

## 行為

- 使用目前runtime的state.FontColor，原來是0x03B2。記錄會經過下部訊息區域和客戶端日誌，以及 IDE 輸出。
- 不向伺服器發送語音，不彈出窗口，不向其他玩家發送訊息。常規的UO.Print有自己的顏色。
- 對於不改變state.FontColor的一則訊息的顏色，可以使用UO.Print(text,color)。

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

[ru](API-UO-UOAMessage) · [en](API-UO-UOAMessage-en) · [uk](API-UO-UOAMessage-uk) · [de](API-UO-UOAMessage-de) · [fr](API-UO-UOAMessage-fr) · [it](API-UO-UOAMessage-it) · [es](API-UO-UOAMessage-es) · [zh-tw](API-UO-UOAMessage-zh-tw) · [ja](API-UO-UOAMessage-ja) · [ko](API-UO-UOAMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
