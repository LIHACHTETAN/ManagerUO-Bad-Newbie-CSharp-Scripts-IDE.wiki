# UO.Hide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從 ClassicUO 畫面中刪除已載入的項目或其他角色。幫助去除乾擾物體；適用於貨櫃內的物品和貿易，paperdoll 及其小型設備槽中的裝備物品。

## 完整語法

```text
UO.Hide() -> Unit
UO.Hide(serial:Any) -> Unit
```

## 參數

- `serial` — 數字 serial 或其 hex/十進位字串。這不是type。對於命名對象，首先透過 GetSerial(name) 取得數字字串。如果沒有參數，就會出現本地目標。

## 傳回值

Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

## 行為

- Hide() 開啟本機視圖並立即將控制權傳回給腳本。點選 paperdoll 上的項目、開啟容器中的項目或世界中的物件。 Escape 取消選擇。
- Hide(serial) 立即作用於已知的載入物件。傳遞特定堆疊/專案的 serial，而不是 graphic/type。無論 Amount 是多少，所選堆疊都完全隱藏。
- 此項目保留在容器中：數量、擁有者、內容和伺服器狀態不會變更。 FindType/GetContent還是能找到的。隱藏不是搜尋過濾器、結轉、刪除、Hiding 技能或伺服器不可見。
- 普通容器、交易視窗和戰利品網格不會繪製隱藏物品，也不接受對其進行點擊/拖曳。當重建並重新開啟視窗且使用相同的載入物件時，該標誌仍存在。
- 裝備的物品從paperdoll、小槽和角色圖像中消失。它保持裝備狀態：伺服器上的層、裝甲和狀態不會改變。隱藏的長袍不再與內衣重疊。管理器中的角色圖像使用相同的標誌進行更新；實際設備清單仍然可用。
- Hide不隱藏自己的性格，地靜。不存在的 serial 給了一條訊息。隱藏包本身不會關閉已開啟的內容窗口，也不會自動隱藏其中包含的每個項目。
- 目前API中沒有單獨的指令Unhide。隱藏屬於已載入的物件實例：將其從客戶端世界中刪除並再次載入（例如，重新連線時）會重置標誌。簡單地關閉/打開箱子並不能保證退回物品。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. Hide

不含參數呼叫 RequestInteractiveHideTarget；與 serial 呼叫 ClientHide。

返回 Unit。此指令不呼叫Hiding技能。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Hide`.

#### 2. ClientHide

在遊戲執行緒上，檢查物件是否存在並禁止self。

設定IsLocallyHiddenByScript；物件保留在 World.Items/World.Mobiles 中。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. RequestInteractiveHideTarget

使用選擇處理程序建立本地十字準線。

選擇後，檢查物件並設定相同的標誌；呼叫本身不會阻止腳本。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestInteractiveHideTarget`.

#### 4. Contains

檢查滑鼠點擊時，容器視窗會讀取目前物件的標誌。

未選擇隱藏項目。個別處理程序也會拒絕遲到的 double-click 並捕獲。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 5. AddToRenderLists

在產生繪圖命令之前檢查本地隱藏。

隱藏時，返回false；世界剪裁 AllowedToDraw 不用作容器過濾器。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

#### 6. Contains

戰利品網格專案會檢查相同的標誌以及該物品是否存在。

隱藏或刪除的物件不接受點擊； AddToRenderLists 使用相同的渲染檢查。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Gumps/GridLootGump.cs`; функция `Contains`.

#### 7. HideLocally

設定本地標誌並向裝備物品所有者的 paperdoll 請求更新。

隱藏的項目不再由滑鼠選擇。設備資料和伺服器不變。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `HideLocally`.

#### 8. AddToRenderLists

裝備物品的圖像在繪製和處理滑鼠之前檢查本地標誌。

隱藏的項目不會被繪製、選擇或拖曳；小槽使用相同的檢查。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/PaperDollInteractable.cs`; функция `AddToRenderLists`.

#### 9. IsCovered

確定哪些衣服與底層重疊。

局部隱藏的物品不被視為遮蔽。 FindItemByLayer依然返回實際裝備的裝備。

Исходник проекта: `src/ClassicUO.Client/Game/GameObjects/Views/MobileView.cs`; функция `IsCovered`.

Windows 不維護隱藏的 serial 的單獨陳舊清單。每次訪問物件時都會從該物件中讀取該標誌。


## 範例

### 將物品隱藏在打開的箱子中

```vb
# 將物品隱藏在打開的箱子中
#
# 從 ClassicUO 畫面中刪除已載入的項目或其他角色。幫助消除雜亂
# 物件；適用於貨櫃內的物品和貿易，paperdoll 和中的裝備物品
# 它的小裝備槽。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # 沒有參數。點擊後，只有選取的項目消失；伺服器上寶箱的內容
    # 沒有改變。

    # 打開箱子，然後瞄準擋路的一堆。
    # 該呼叫不會等待單擊：立即執行以下行。
    UO.Hide()
    UO.Print("Select an item to hide locally")
END SUB
```

**參數與執行說明:**

- 沒有參數。點擊後，只有選取的項目消失；伺服器上寶箱的內容不會改變。

### 將找到的一堆藏在背包中

```vb
# 將找到的一堆藏在背包中
#
# 從 ClassicUO 畫面中刪除已載入的項目或其他角色。幫助消除雜亂
# 物件；適用於貨櫃內的物品和貿易，paperdoll 和中的裝備物品
# 它的小裝備槽。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # Hide 取得搜尋結果的 ID，而不是 0x0EED。如果沒有結果，則不執行呼叫。
    # Hide 中的 Unit 無法與 true/false 進行比較。

    # 0x0EED - graphic 金色；-1——任何顏色；backpack - 搜尋區域。
    # FindType 以字串形式傳回 serial；空字串表示「未找到」。
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item = "" THEN
        UO.Print("No loaded matching item")
        RETURN
    END IF
    UO.Hide(item)
    # 這是局部顯示：金幣數量並沒有減少。
    UO.Print("Stack amount: " + CStr(UO.GetQuantity(item)))
END SUB
```

**參數與執行說明:**

- Hide 取得搜尋結果的 ID，而不是 0x0EED。如果沒有結果，則不執行呼叫。 Hide 中的 Unit 無法與 true/false 進行比較。

### 隱藏已儲存物件中的特定項目

```vb
# 隱藏已儲存物件中的特定項目
#
# 從 ClassicUO 畫面中刪除已載入的項目或其他角色。幫助消除雜亂
# 物件；適用於貨櫃內的物品和貿易，paperdoll 和中的裝備物品
# 它的小裝備槽。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # 命名物件首先透過 GetSerial 解析。檢查 Exists 表示存在於
    # 記憶而不是成功的隱藏或可轉移性。

    # 開始之前，將物件儲存為名稱 decoration 到 AddObject。
    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # GetSerial 給出數字字串 hex。 Hide 將其接受為 serial。
        UO.Hide(item)
    ELSE
        UO.Print("Select a loaded object other than self")
    END IF
END SUB
```

**參數與執行說明:**

- 命名物件首先透過 GetSerial 解析。檢查 Exists 表示存在於記憶體中，未成功隱藏或可用於遷移。

### 從圖像中取出長袍，保留它

```vb
# 從圖像中取出長袍，保留它
#
# 從 ClassicUO 畫面中刪除已載入的項目或其他角色。幫助消除雜亂
# 物件；適用於貨櫃內的物品和貿易，paperdoll 和中的裝備物品
# 它的小裝備槽。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # 22 是層數，而不是 serial 或 type。首先ObjAtLayer得到serial，然後Hide隱藏
    # 這件事的形象。未執行物品的移除和轉移；重新開放
    # paperdoll 不取消隱藏。

    # 22 (0x16) - 為您的角色圖層 Robe。
    # ObjAtLayer 返回裝備物品的 serial 或 0（如果圖層為空）。
    VAR robe = UO.ObjAtLayer(22)
    IF robe = 0 THEN
        UO.Print("No robe equipped")
        RETURN
    END IF
    # Hide收到ID的東西。角色本身和他的裝備在伺服器上不會改變。
    UO.Hide(robe)
    # 在 paperdoll 上您現在可以看到內衣。長袍保留在 22 樓。
END SUB
```

**參數與執行說明:**

- 22 是層號，而不是 serial 或 type。首先ObjAtLayer接收serial，然後Hide隱藏這個特定事物的影像。未執行物品的移除和轉移；重新開啟 paperdoll 不會取消隱藏它。

---

[ru](API-UO-Hide) · [en](API-UO-Hide-en) · [uk](API-UO-Hide-uk) · [de](API-UO-Hide-de) · [fr](API-UO-Hide-fr) · [it](API-UO-Hide-it) · [es](API-UO-Hide-es) · [zh-tw](API-UO-Hide-zh-tw) · [ja](API-UO-Hide-ja) · [ko](API-UO-Hide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
