# UO.CloseClientUIWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

關閉特定物件的指定類型的本機用戶端視窗。例如，您可以刪除角色的紙娃娃、他的狀態或背包視窗。此指令不會關閉遊戲客戶端，也不回應伺服器gump的按鈕。

## 完整語法

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

## 參數

- `UIWindowType` — 強制數字視窗代碼：0 - paperdoll（設備），1 - 角色狀態，2 - 輪廓，3 - 容器。這是四個程式碼的單獨列表，不是主體的 graphic/type，也不是伺服器 gump 的 ID。其他號碼找不到該視窗。
- `ID` — 視窗所屬物件的Serial：0..2 類型的字元的self/serial，3 類型的容器的backpack/serial。接受數字、hex 字串或可解析的物件別名。這不是清單 InfoGumps 中的視窗號。未知物件別名轉換為 0。

## 傳回值

Unit - 無值。該呼叫寫在單獨的一行上，沒有 VAR result = 且沒有 IF UO.CloseClientUIWindow(...)。如果沒有合適的開啟窗口，則不會發生任何事情；該命令不返回 TRUE/FALSE。

## 行為

- 這兩個參數都是必要的。視窗等級和LocalSerial都進行了比較。用（3，self）調用並不意味著背包：背包需要backpack。
- 旁路會影響尚未被破壞的此類開啟的視窗/serial；遊戲執行緒上所有符合的視窗都關閉。其餘視窗保持開啟狀態。
- 介面關閉，物品不會從容器中移除，角色也不會從世界上消失。可以安全地重複一遍：如果視窗已經關閉，則沒有匹配項。
- 對於伺服器對話框，請研究 [UO.CloseSimpleGump](API-UO-CloseSimpleGump-zh-tw) 和 [UO.NumGumpButton](API-UO-NumGumpButton-zh-tw)；該命令的程式碼 0..3 不適用於此處。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

轉換視窗程式碼和serial，呼叫bridge.CloseClientWindow。

無論是否有視窗都回傳Unit。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientWindow

在遊戲流程中，選擇與LocalSerial相同的PaperDollGump、StatusGumpBase、ProfileGump或ContainerGump。

對於每場比賽，呼叫 Dispose；不受支援的程式碼不符合任何視窗。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

BASIC 呼叫不會產生內部返回或關閉視窗數。


## 範例

### 收起你的紙娃娃

```vb
SUB Main()
    # 你的角色的 0 - paperdoll、self - serial。
    UO.CloseClientUIWindow(0, self)
END SUB
```

**參數與執行說明:**

- 僅您角色的裝備視窗會關閉；他的狀態、個人資料和背包仍然是單獨的視窗。

### 處理完物品後關閉背包窗口

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3——容器。我們轉移背包的ID，而不是角色的ID。
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**參數與執行說明:**

- 如果背包沒有打開，該動作不會改變任何東西。此命令不會移動項目，也不傳回結果。

### 刪除所選角色的狀態和個人資料

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # 相同的serial，但窗戶類型不同。
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # 首先，選擇遊戲中常用的target的角色。
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**參數與執行說明:**

- 1 - 狀態，2 - 個人資料。所選 mobile 的 id - serial。 ASC(text,0) 這裡將字串 serial 解析為一個有備用 0 的數字。使用者流程不承諾任何有關視窗存在的資訊；兩通電話都有 Unit。

---

[ru](API-UO-CloseClientUIWindow) · [en](API-UO-CloseClientUIWindow-en) · [uk](API-UO-CloseClientUIWindow-uk) · [de](API-UO-CloseClientUIWindow-de) · [fr](API-UO-CloseClientUIWindow-fr) · [it](API-UO-CloseClientUIWindow-it) · [es](API-UO-CloseClientUIWindow-es) · [zh-tw](API-UO-CloseClientUIWindow-zh-tw) · [ja](API-UO-CloseClientUIWindow-ja) · [ko](API-UO-CloseClientUIWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
