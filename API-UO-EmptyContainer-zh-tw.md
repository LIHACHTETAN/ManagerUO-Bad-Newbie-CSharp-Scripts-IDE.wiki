# UO.EmptyContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。

## 完整語法

```text
UO.EmptyContainer(delay:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any, destination:Any) -> Integer
```

## 參數

- `delay` — 第一個必需參數：傳輸之間的延遲（以毫秒為單位）。例如 350 - 0,35 秒。使用整數值；負的則減少為 0。 GrabDelay 沒有單獨加入到此延遲。儲存最後的暫停，以便下一行不會超過最後的請求。
- `source` — 第二個可選參數：來源容器的 serial、數字/hex 字串或已儲存的物件名稱。支援 lastobject、lastcontainer、lasttarget、lastcorpse、backpack/my。如果該參數缺失或等於 0，則會出現十字準線。選擇容器物品或屍體； Esc 取消此操作。
- `destination` — 第三個可選參數是 serial 或目標容器的保存名稱。 backpack/self/my 選擇角色的背包。 receiving/catchbag 選擇已安裝的 SetCatchBag 容器（或背包，如果未安裝）。如果 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 解析為可存取容器，則它們是有效的。未知或未設定的別名會產生錯誤。如果不指定該參數，則使用背包；設定 receiving container 不會取代此選擇。目的地必須存在且不同於source。 Ground/0 在此不是有效的目標容器。

## 傳回值

Integer：如果來源非空且可以為每個選定的直接項目發送傳輸請求，則為 1；0 來源為空、範圍取消、目標無效、載入逾時或部分/全部傳送失敗。這是客戶端請求的結果，不保證伺服器確認清空。

## 行為

- 精確形式：EmptyContainer(delay)、EmptyContainer(delay、source)、EmptyContainer(delay、source、destination)。在遊戲聊天中使用標準前綴： ,emptycontainer 350；來自腳本：UO.EmptyContainer(350)。
- 瞄準時，命令等待選擇、取消或緊急停止。客戶端持續更新鏡像和網路。 Esc不發送任何進位，不使用舊對象，回傳0。如果另一個瞄準器取代了此選擇，則該操作也會被取消。
- 如果內容尚未下載，則用戶端開啟來源並等待3000毫秒伺服器回應。如果不取得伺服器數據，則無法傳輸對客戶端隱藏的內容。無法訪問/太遠的箱子或伺服器禁令將導致失敗，而不是選擇另一個容器。
- 收到資料後，將建立直接項目清單。每個堆疊都會完整遷移，一次有一個捕獲和重置請求。所附包完全攜帶；不單獨搜尋其內容。稍後新增的新項目不包含在目前清單中。
- 在每次請求之前，都會重新檢查該項目是否仍在原始容器中。您不能將容器嵌套在其本身或其子容器中。如果遊標被其他項目佔據，則該指令不會代表您重置它。
- 遺失的目的地容器不會被背包取代。結果1並不表示伺服器已接受所有操作：如有必要，請在更新伺服器後檢查內容。緊急停止會中斷等待；已發送的操作不會回滾。
- 未知的儲存名稱或無效的參數格式會導致錯誤 API，而不是傳回 0。將此與有效的 serial 缺失物件區分開來：為此，操作返回 0。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。精確形式：EmptyContainer(delay)、EmptyContainer(delay、source)、EmptyContainer(delay、source、destination)。在遊戲聊天中使用標準前綴： ,emptycontainer 350；來自腳本：UO.EmptyContainer(350)。瞄準時，命令等待選擇、取消或緊急停止。客戶端持續更新鏡像和網路。 Esc不發送轉賬，不使用舊對象，回傳0。如果另一個瞄準器取代了此選擇，則該操作也會被取消。如果內容尚未下載，則用戶端開啟來源並等待伺服器的回應，直到3000 ms。如果不取得伺服器數據，則無法傳輸對客戶端隱藏的內容。無法訪問/太遠的箱子或伺服器禁令將導致失敗，而不是選擇另一個容器。收到資料後，將建立直接項目清單。每個堆疊都會完整遷移，一次有一個捕獲和重置請求。所附包完全攜帶；不單獨搜尋其內容。稍後新增的新項目不包含在目前清單中。在每次請求之前，都會重新檢查該項目是否仍在原始容器中。您不能將容器嵌套在其本身或其子容器中。如果遊標被其他項目佔據，則該指令不會代表您重置它。遺失的目的地容器不會被背包取代。結果1並不表示伺服器已接受所有操作：如有必要，請在更新伺服器後檢查內容。緊急停止會中斷等待；已發送的操作不會回滾。未知的儲存名稱或無效的參數格式會導致錯誤 API，而不是傳回 0。將此與有效的 serial 缺失物件區分開：為此，操作傳回 0。

```csharp
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

外部命令的結果：Integer：如果來源非空並且可以為每個選定的直接項目發送傳輸請求，則為 1；0 來源為空、範圍取消、目標無效、載入逾時或部分/全部發送失敗。這是客戶端請求的結果，不保證伺服器確認清空。


## 範例

### 用你的視線選擇一個箱子或屍體並將其轉移到你的背包中

```vb
# 用你的視線選擇一個箱子或屍體並將其轉移到你的背包中
#
# 將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。
#
# Integer：如果來源非空且可以為每個選定的直接項目發送傳輸請求，則為 1；0 來源為空、範圍取消、目標無效、載入逾時或部分/全部傳送失敗。這是客戶端請求的結果，不保證伺服器確認清空。

# 唯一的參數delay=350設定間隔350 ms。 source 缺失，因此出現十字準線。
# destination 也遺失了：內容物進入角色的背包。選擇容器/屍體本身，而不僅僅是其中的一件物品。
# sent 接收 1 或 0。 0的含義結合了取消、空虛和失敗；另請參閱雜誌以了解詳細資訊。

SUB LootSelected()
    UO.Print('Select a chest or corpse')
    VAR sent = UO.EmptyContainer(350)
    IF sent == 0 THEN
        UO.Print('Cancelled, empty, unavailable, or a transfer failed')
    END IF
END SUB
```

**參數與執行說明:**

- 唯一的參數delay=350設定間隔350 ms。 source 缺失，因此出現十字準線。
- destination 也遺失了：內容物進入角色的背包。選擇容器/屍體本身，而不僅僅是其中的一件物品。
- sent 接收 1 或 0。 0的含義結合了取消、空虛和失敗；另請參閱雜誌以了解詳細資訊。

### 從著名的箱子到沒有瞄準鏡的背包

```vb
# 從著名的箱子到沒有瞄準鏡的背包
#
# 將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。
#
# Integer：如果來源非空且可以為每個選定的直接項目發送傳輸請求，則為 1；0 來源為空、範圍取消、目標無效、載入逾時或部分/全部傳送失敗。這是客戶端請求的結果，不保證伺服器確認清空。

# delay=350; source是寶箱的真實serial，用你的替換近似的ID。景象沒有出現。
# 第三個參數沒有指定，所以destination=backpack。所有類型的直接物品和整堆物品都包含在結轉中。
# Print 顯示客戶端的提交結果，而不是項目數或伺服器的確認。

SUB EmptyKnownChest()
    VAR source = '0x40001234'
    VAR sent = UO.EmptyContainer(350, source)
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**參數與執行說明:**

- delay=350; source是寶箱的真實serial，用你的替換近似的ID。景象沒有出現。
- 第三個參數沒有指定，所以destination=backpack。所有類型的直接物品和整堆物品都包含在結轉中。
- Print 顯示客戶端的提交結果，而不是項目數或伺服器的確認。

### 兩個選定的容器之間

```vb
# 兩個選定的容器之間
#
# 將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。
#
# Integer：如果來源非空且可以為每個選定的直接項目發送傳輸請求，則為 1；0 來源為空、範圍取消、目標無效、載入逾時或部分/全部傳送失敗。這是客戶端請求的結果，不保證伺服器確認清空。

# AddObject 帶一個參數，提示您選擇一個物件並儲存其名稱。這兩個選擇是按順序進行的。
# 則EmptyContainer delay=350; source=source_bag; destination=destination_bag。第三個參數指定特定的包而不是背包。
# 這些名稱必須引用不同的容器。取消的AddObject去掉了它名字之前的含義，所以舊包不是意外使用的。

SUB MoveBetweenBags()
    UO.Print('Select source')
    UO.AddObject('source_bag')
    UO.Print('Select destination')
    UO.AddObject('destination_bag')
    VAR sent = UO.EmptyContainer(350, 'source_bag', 'destination_bag')
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**參數與執行說明:**

- AddObject 帶一個參數，提示您選擇一個物件並儲存其名稱。這兩個選擇是按順序進行的。
- 則EmptyContainer delay=350; source=source_bag; destination=destination_bag。第三個參數指定特定的包而不是背包。
- 這些名稱必須引用不同的容器。取消的AddObject去掉了它名字之前的含義，所以舊包不是意外使用的。

### 從最後打開的容器到給定的箱子

```vb
# 從最後打開的容器到給定的箱子
#
# 將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。
#
# Integer：如果來源非空且可以為每個選定的直接項目發送傳輸請求，則為 1；0 來源為空、範圍取消、目標無效、載入逾時或部分/全部傳送失敗。這是客戶端請求的結果，不保證伺服器確認清空。

# delay=500 - 半秒間隔。 source=lastcontainer 是伺服器在這個客戶端開啟的最後一個容器。
# destination - 胸部明確 ID；替換範例。 lastcontainer和lastobject有不同的意義：最後開啟的容器和最後使用的物件。
# 在開始之前，請確保您打開的最後一個來源是您需要的來源。攜帶不會遞歸地打開其嵌套的袋子。

SUB EmptyLastOpened()
    VAR destination = '0x40005678'
    UO.EmptyContainer(500, 'lastcontainer', destination)
END SUB
```

**參數與執行說明:**

- delay=500 - 半秒間隔。 source=lastcontainer 是伺服器在這個客戶端開啟的最後一個容器。
- destination - 胸部明確 ID；替換範例。 lastcontainer和lastobject有不同的意義：最後開啟的容器和最後使用的物件。
- 在開始之前，請確保您打開的最後一個來源是您需要的來源。攜帶不會遞歸地打開其嵌套的袋子。

### 有目的選擇來源，提前指定目的地

```vb
# 有目的選擇來源，提前指定目的地
#
# 將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。
#
# Integer：如果來源非空且可以為每個選定的直接項目發送傳輸請求，則為 1；0 來源為空、範圍取消、目標無效、載入逾時或部分/全部傳送失敗。這是客戶端請求的結果，不保證伺服器確認清空。

# delay=350; source=0 專門呼叫瞄準器，同時保留傳遞第三個參數的能力。
# destination=storage 指向先前儲存的寶箱。選擇來源後，內容就會傳輸到那裡。
# Esc 返回 sent=0，不含進位。如果 storage 未知或不存在，則不會自動選擇另一個容器。

SUB SelectSourceOnly()
    UO.AddObject('storage', '0x40005678')
    VAR sent = UO.EmptyContainer(350, 0, 'storage')
END SUB
```

**參數與執行說明:**

- delay=350; source=0 專門呼叫瞄準器，同時保留傳遞第三個參數的能力。
- destination=storage 指向先前儲存的寶箱。選擇來源後，內容就會傳輸到那裡。
- Esc 返回 sent=0，不含進位。如果 storage 未知或不存在，則不會自動選擇另一個容器。

---

[ru](API-UO-EmptyContainer) · [en](API-UO-EmptyContainer-en) · [uk](API-UO-EmptyContainer-uk) · [de](API-UO-EmptyContainer-de) · [fr](API-UO-EmptyContainer-fr) · [it](API-UO-EmptyContainer-it) · [es](API-UO-EmptyContainer-es) · [zh-tw](API-UO-EmptyContainer-zh-tw) · [ja](API-UO-EmptyContainer-ja) · [ko](API-UO-EmptyContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
