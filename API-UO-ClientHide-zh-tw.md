# UO.ClientHide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 serial 隱藏已載入的物品或僅在 ClassicUO 顯示中的其他角色，包括容器、paperdoll 和裝備的物品。

## 完整語法

```text
UO.ClientHide(ObjID:Any) -> Any
```

## 參數

- `ObjID` — 具體載入物件的Serial：Integer或hex/十進位字串。這不是 graphic/type。對於已儲存的名稱，請使用 GetSerial(name)。此參數為必填項；景象沒有出現。

## 傳回值

發送指令 bridge 後為 Integer 1。歷史結果並不能確認物件的存在：即使對於未知的 serial 或 self，bridge 也會輸出失敗，而 runtime 傳回 1。不要使用該值作為隱藏是否成功的測試。相容性元資料列出了 Any。

## 行為

- 僅需要一個參數。對於滑鼠選擇，請使用 UO.Hide()。
- Hide(serial) 立即作用於已知的載入物件。傳遞特定堆疊/專案的 serial，而不是 graphic/type。無論 Amount 是多少，所選堆疊都完全隱藏。
- 此項目保留在容器中：數量、擁有者、內容和伺服器狀態不會變更。 FindType/GetContent還是能找到的。隱藏不是搜尋過濾器、結轉、刪除、Hiding 技能或伺服器不可見。
- 普通容器、交易視窗和戰利品網格不會繪製隱藏物品，也不接受對其進行點擊/拖曳。當重建並重新開啟視窗且使用相同的載入物件時，該標誌仍存在。
- 裝備的物品從paperdoll、小槽和角色圖像中消失。它保持裝備狀態：伺服器上的層、裝甲和狀態不會改變。隱藏的長袍不再與內衣重疊。管理器中的角色圖像使用相同的標誌進行更新；實際設備清單仍然可用。
- Hide不隱藏自己的性格，地靜。不存在的 serial 給了一條訊息。隱藏包本身不會關閉已開啟的內容窗口，也不會自動隱藏其中包含的每個項目。
- 目前API中沒有單獨的指令Unhide。隱藏屬於已載入的物件實例：將其從客戶端世界中刪除並再次載入（例如，重新連線時）會重置標誌。簡單地關閉/打開箱子並不能保證退回物品。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

分支clienthide轉換ObjID並呼叫bridge.ClientHide。

發送請求後，無論bridge失敗，都回傳Integer 1；這並不是對掩蓋事實的確認。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClientHide

檢查載入的物件並禁止隱藏自己的角色。

為匹配的物件設定本地標誌；專案資料保留在客戶端的世界中。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. Contains

使用滑鼠選擇項目時檢查標誌。

隱藏項目不會攔截容器內的點擊。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 4. AddToRenderLists

在繪製項目之前讀取標誌。

隱藏項目不會加入繪圖指令。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

觀察到的動作與Hide(serial)相同，但回傳值約定不同：傳送請求後，Hide回傳Unit，ClientHide回傳Integer 1。


## 範例

### 依已知 ID 隱藏項目

```vb
# 依已知 ID 隱藏項目
#
# 透過 serial 隱藏已載入的物品或僅在 ClassicUO 顯示中的其他角色，包括容器、paperdoll 和裝備的物品。
#
# 發送指令 bridge 後為 Integer 1。歷史結果並不能確認物件的存在：即使對於未知的 serial 或 self，bridge 也會輸出失敗，而 runtime 傳回
# 1。不要使用該值作為隱藏是否成功的測試。相容性元資料列出了 Any。

SUB Main()
    # ObjID是一個特定的物品，而不是他的type。它從顯示器上消失，保留在容器中。

    # 將 0x40001234 替換為載入項目的實際 serial。
    VAR item = 0x40001234
    IF UO.Exists(item) THEN
        UO.ClientHide(item)
    END IF
END SUB
```

**參數與執行說明:**

- ObjID是一個特定的物品，而不是他的type。它從顯示器上消失，保留在容器中。

### 隱藏找到的堆疊

```vb
# 隱藏找到的堆疊
#
# 透過 serial 隱藏已載入的物品或僅在 ClassicUO 顯示中的其他角色，包括容器、paperdoll 和裝備的物品。
#
# 發送指令 bridge 後為 Integer 1。歷史結果並不能確認物件的存在：即使對於未知的 serial 或 self，bridge 也會輸出失敗，而 runtime 傳回
# 1。不要使用該值作為隱藏是否成功的測試。相容性元資料列出了 Any。

SUB Main()
    # FindType 正在尋找 backpack 中任意顏色的 graphic 0x0EED。返回的serial轉入ClientHide；整個堆疊被完全隱藏。

    # FindType 正在尋找 backpack 中任意顏色的 graphic 0x0EED。返回的serial轉入ClientHide；整個堆疊被完全隱藏。
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.ClientHide(item)
        UO.Print("Amount is still: " + CStr(UO.GetQuantity(item)))
    END IF
END SUB
```

**參數與執行說明:**

- FindType 正在尋找 backpack 中任意顏色的 graphic 0x0EED。返回的serial轉入ClientHide；整個堆疊被完全隱藏。

### 使用命名對象

```vb
# 使用命名對象
#
# 透過 serial 隱藏已載入的物品或僅在 ClassicUO 顯示中的其他角色，包括容器、paperdoll 和裝備的物品。
#
# 發送指令 bridge 後為 Integer 1。歷史結果並不能確認物件的存在：即使對於未知的 serial 或 self，bridge 也會輸出失敗，而 runtime 傳回
# 1。不要使用該值作為隱藏是否成功的測試。相容性元資料列出了 Any。

SUB Main()
    # GetSerial 解析先前儲存的名稱 decoration。該物品必須先被裝載，例如打開其容器。

    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # 我們不檢查 ClientHide(...) = 1：這不是對操作的確認。
        UO.ClientHide(item)
    END IF
END SUB
```

**參數與執行說明:**

- GetSerial 解析先前儲存的名稱 decoration。該物品必須先被裝載，例如打開其容器。

---

[ru](API-UO-ClientHide) · [en](API-UO-ClientHide-en) · [uk](API-UO-ClientHide-uk) · [de](API-UO-ClientHide-de) · [fr](API-UO-ClientHide-fr) · [it](API-UO-ClientHide-it) · [es](API-UO-ClientHide-es) · [zh-tw](API-UO-ClientHide-zh-tw) · [ja](API-UO-ClientHide-ja) · [ko](API-UO-ClientHide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
