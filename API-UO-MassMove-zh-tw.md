# UO.MassMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

啟用所選類型的項目的一次性批次傳輸。在 Activate MassMove 之後，用滑鼠拖曳一個合適的項目：來源容器由此確定。來自同一來源的此類其他項目將自動跟隨。第三個參數是TYPE/Graphic，而不是物品的ID。所有表格均包含等待首次人工轉帳；明確的目的地指定了它將前往的地方。

## 完整語法

```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## 參數

- `delay` — 第一個參數是傳輸請求之間的延遲（以毫秒為單位），是從 0 到 2147483647 的整數。 350表示0，35秒。對於 0，每個遊戲幀最多發送一次下一次傳輸。 GrabDelay 沒有新增延遲。負值會停用該模式並清除佇列；對於關閉，最好使用清晰的符號 UO.MassMove()。
- `quantity` — 第二個參數是單一物件項的 TOTAL 限制 (items)，包括第一次手動傳輸。一疊/疊算是 1 item，無論裡面的數量是多少。 50 表示最多 50 整個堆疊或 50 單一專案。在此限制下堆疊不會分裂。 0或無參數-皆適用items。不允許使用負值。
- `type` — 第三個參數是物品類型代碼（Graphic/Type），整數0..65535，例如0x0EED或字串"0x0EED"代表黃金。這不是 serial/ID，也不是名稱 AddObject。 0 或缺席由第一次手動傳輸確定類型。對於顯式類型，拖曳另一個類型不會啟動佇列；該模式繼續等待合適的項目。
- `destination` — 第四個參數是目的地。寶箱Serial（數字/hex-字串）或保存的名稱AddObject選擇一個容器；X/Y - 他窗戶內的一個地方。 backpack、self和my選擇目前角色的背包，以及背包內的座標。 ground 或 0 選擇土地：X/Y/Z - 地圖上的絕對位置，三個參數皆為必填。 lastcontainer－最後開啟的貨櫃；lastobject、lasttarget、lastcorpse、finditem、laststatus 如果指向可用容器，則它們有效。 receiving和catchbag選擇已安裝的SetCatchBag貨櫃，如果未安裝則選擇背包。儘管 GetX(self) 讀取的是角色的位置，但這裡的 self/my 正是指背包。名稱以不區分大小寫的方式進行比較；未知或尚未設定的名稱會給出錯誤，而不是將項目扔到地上。如果沒有 destination，則從第一次手動重置時就會記住該位置：您可以將樣品放在容器內或地面上。對地球來說，第一次重置的世界X/Y/Z被記住。
- `x` — 第五個參數。對於容器，是容器內部的座標；-1或65535 表示自動放置。對於地面 - 絕對地圖座標，從 0 到 65535。對於沒有 X/Y/Z 的表單，在明確容器中使用 -1。
- `y` — 第六個參數。對於容器——容器內部的座標，-1/65535用於自動放置；對於地面 - 絕對地圖座標 0..65535。對於明確容器中沒有座標的表單，使用 -1。
- `z` — 第七個參數是目標高度，整數-128..127。貨櫃通常裝有0；地面上的高度表示實際高度。在簡寫形式中，高度和 X/Y 取自手動傳輸。

## 傳回值

Unit：無值。 Activate MassMove 表示啟用手動轉接等待。總行報告發送請求的單一 items 的數量，包括第一個請求。該堆疊被視為一個 item；結果並不確認伺服器是否接受每個請求。

## 行為

- 帶有 0、1、2、3、4 和 7 參數的註冊形式。 X/Y/Z 只能一起指定。不支援帶有 5、6 或 8 參數的表單。訂購：delay、quantity、type、destination、x、y、z。
- UO.MassMove(350、0) 和控制台指令 massmove 350 0 啟用此模式。使用遊戲聊天中的標準客戶端前綴，輸入 ,massmove 350 0。可以透過巨集 Basic Command 的操作將指令指派給某個鍵。
- 啟動 BEFORE 滑鼠捕捉模式。第一次手動傳輸算作一個 item：1000 的整個堆疊都被傳輸，並且僅佔用 50 限制的一個空間。啟用模式採用完整堆疊，無需拆分對話框。如果在包含之前獲取了堆疊的一部分，則傳輸將被拒絕：將部分放回並重新開始。
- 一次啟動是指一次手動轉移。選擇樣本後，選擇模式關閉；剩餘隊列將自動處理。僅從另一個腳本呼叫 MoveItem 不算手動樣本選擇。
- 比較的是Graphic型。此命令中不過濾顏色。僅處理來源容器的直接內容；封閉的袋子打不開。建立隊列後出現的新項目不會加入其中。如果樣本位於地面上，則考慮捕獲半徑內相同類型的負載物體。
- 數量是請求的上限。該命令不會自動重試伺服器拒絕的傳輸。如果伺服器發生故障、目的地不可用、角色死亡或無法取得下一個物品，則操作將終止。當遊標繁忙時，佇列將等待 5 秒才能空閒。
- UO.MassMove()關閉模式並取消剩餘佇列。 UO.TerminateAll() 並退出該字元也會取消它。已發送的請求不會因取消而回滾。命令返回後，隊列由客戶端執行；腳本的下一行並不意味著伺服器已經完成傳輸。
- 若要完全遷移不同類型的內容，請使用 EmptyContainer。轉移一項特定項目 - MoveItem。八個論據 source, type, color, destination, x, y, z, delay 參考 MoveItems，不至於 MassMove.
- 正確地重複呼叫相同指令，同時模式仍在等待第一次滑鼠拖曳，關閉等待：Deactivate MassMove/MassPriceMove 直接出現在遊戲視窗中。下一次呼叫將重新開啟該模式。第一次傳輸後，使用無參形式停止剩餘隊列。已經發送的請求不會被回滾。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

啟用所選類型的項目的一次性批次傳輸。在Activate MassMove之後，用滑鼠拖曳一個合適的項目：來源容器由此確定。來自同一來源的此類其他項目將自動跟隨。第三個參數是TYPE/Graphic，而不是該物品的ID。所有表格均包含等待首次人工轉帳；明確的目的地指定了它將前往的地方。

報名表：
```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

帶有 0、1、2、3、4 和 7 參數的註冊形式。 X/Y/Z 只能一起指定。不支援帶有 5、6 或 8 參數的表單。訂購：delay、quantity、type、destination、x、y、z。

測試片段C#：
```csharp
case "massmove":
                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);
                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),
                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,
                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,
                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,
                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. MassMove

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

UO.MassMove(350、0) 和控制台指令 massmove 350 0 啟用此模式。使用遊戲聊天中的標準客戶端前綴，輸入 ,massmove 350 0。可透過巨集操作 Basic Command 將指令指派給按鍵。

測試片段C#：
```csharp
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)
            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `MassMove`.

Unit：無值。 Activate MassMove 表示啟用手動轉接等待。總行報告發送請求的單一 items 的數量，包括第一個請求。該堆疊被視為一個 item；結果並不確認伺服器是否接受每個請求。


## 範例

### 啟用滑鼠無限制拖曳

```vb
# 啟用滑鼠無限制拖曳
#
# 啟用所選類型的項目的一次性批次傳輸。 Activate MassMove 之後
# 用滑鼠拖曳一個合適的項目：初始容器由此確定。其餘的
# 來自同一來源的此類項目會自動跟隨。第三個參數 -
# TYPE/Graphic，不是 ID 專案。所有表格均包含等待首次人工轉帳；明確的
# 目的地決定了他要去哪裡。
#
# Unit：無值。 Activate MassMove 表示啟用手動轉接等待。決賽
# 該行報告發送請求的單一 items 的數量，包括第一個請求。堆疊
# 計為 1 item；結果並不確認伺服器是否接受每個請求。

# delay=350：以下請求間隔至少為350毫秒。 quantity=0：頂級訂製
# 沒有限制。
# type、destination 和 X/Y/Z 不傳輸。 Activate MassMove後將樣品從袋子中拖曳到
# chest：類型和來源取自其中，目的地 - 來自轉儲位置。
# 如果樣品是黃金，則移動同一原始容器中裝載的金堆。
# 其他類型的物品仍然存在。 Print僅說明後續手動操作。

SUB SortGold()
    UO.MassMove(350, 0)
    UO.Print('Drag one sample item to the destination container')
END SUB
```

**參數與執行說明:**

- delay=350：以下請求間隔至少為350毫秒。 quantity=0：無用戶上限。
- type、destination 和 X/Y/Z 不傳輸。在Activate MassMove之後，將樣本從袋子中拖曳到箱子中：從中取得類型和來源，目的地是從放置位置。
- 如果樣品是黃金，則移動同一原始容器中裝載的金堆。其他類型的物品仍然存在。 Print僅說明後續手動操作。

### 將 50 從 100 移至整個堆疊

```vb
# 將 50 從 100 移至整個堆疊
#
# 啟用所選類型的項目的一次性批次傳輸。 Activate MassMove 之後
# 用滑鼠拖曳一個合適的項目：初始容器由此確定。其餘的
# 來自同一來源的此類項目會自動跟隨。第三個參數 -
# TYPE/Graphic，不是 ID 專案。所有表格均包含等待首次人工轉帳；明確的
# 目的地決定了他要去哪裡。
#
# Unit：無值。 Activate MassMove 表示啟用手動轉接等待。決賽
# 該行報告發送請求的單一 items 的數量，包括第一個請求。堆疊
# 計為 1 item；結果並不確認伺服器是否接受每個請求。

# delay 設定 350 毫秒。 total 傳遞給第二個參數 quantity 並限制 ENTIRE 操作
# 50 分離 items。
# 如果來源包含相同類型的 100 堆疊，則將傳輸整個 50 堆疊：第一個
# 手冊以及49。每疊可能包含不同的數量；它不會影響計數器。如果
# 這些是單品，50單品攜帶。
# 沒有其他選項：呼叫後透過滑鼠選擇第一次捕獲和分配。

SUB MoveFifty()
    VAR delay = 350
    VAR total = 50
    UO.MassMove(delay, total)
END SUB
```

**參數與執行說明:**

- delay 設定 350 毫秒。 total 傳遞給第二個參數 quantity，並將 50 的整個操作限制為單一 items。
- 如果來源包含相同類型的 100 堆疊，則將傳輸整個 50 堆疊：第一個手動堆疊和另一個 49。每疊可能包含不同的數量；它不會影響計數器。如果這些是單項，則傳送 50 單項。
- 沒有其他選項：呼叫後透過滑鼠選擇第一次捕獲和分配。

### 選擇黃金類型並提前設定寶箱

```vb
# 選擇黃金類型並提前設定寶箱
#
# 啟用所選類型的項目的一次性批次傳輸。 Activate MassMove 之後
# 用滑鼠拖曳一個合適的項目：初始容器由此確定。其餘的
# 來自同一來源的此類項目會自動跟隨。第三個參數 -
# TYPE/Graphic，不是 ID 專案。所有表格均包含等待首次人工轉帳；明確的
# 目的地決定了他要去哪裡。
#
# Unit：無值。 Activate MassMove 表示啟用手動轉接等待。決賽
# 該行報告發送請求的單一 items 的數量，包括第一個請求。堆疊
# 計為 1 item；結果並不確認伺服器是否接受每個請求。

# goldType - TYPE 黃金，不是 ID 單獨的堆疊。 AddObject將serial寶箱儲存到chest；
# 將 0x40005678 替換為您的 ID。
# delay=350毫秒，quantity=50個體items，type=0x0EED，destination=chest。限額包括
# 第一個堆疊不再有 49；整個事情。
# x=-1 和 y=-1 設定自動放置在胸部，z=0。這些都是七個參數。
# 手動拖曳金幣後，隊列就會開始。他原來的包將成為來源。
# 明確的 chest 取代了滑鼠重置位置；另一種類型的項目不會啟動佇列。

SUB MoveGoldToChest()
    VAR goldType = '0x0EED'
    UO.AddObject('chest', '0x40005678')
    UO.MassMove(350, 50, goldType, 'chest', -1, -1, 0)
    UO.Print('Now drag one gold stack from the source bag')
END SUB
```

**參數與執行說明:**

- goldType - TYPE 黃金，不是 ID 單獨的堆疊。 AddObject將serial寶箱儲存到chest；將 0x40005678 替換為 ID。
- delay=350毫秒，quantity=50個體items，type=0x0EED，destination=chest。限制包括第一堆且不超過49；整件事情。
- x=-1 和 y=-1 設定自動放置在胸部，z=0。這些都是七個參數。
- 手動拖曳金幣後，隊列就會開始。他原來的包將成為來源。明確的 chest 取代了滑鼠重置位置；另一種類型的項目不會啟動佇列。

### 用滑鼠選擇一個樣本，但提前設定地面

```vb
# 用滑鼠選擇一個樣本，但提前設定地面
#
# 啟用所選類型的項目的一次性批次傳輸。 Activate MassMove 之後
# 用滑鼠拖曳一個合適的項目：初始容器由此確定。其餘的
# 來自同一來源的此類項目會自動跟隨。第三個參數 -
# TYPE/Graphic，不是 ID 專案。所有表格均包含等待首次人工轉帳；明確的
# 目的地決定了他要去哪裡。
#
# Unit：無值。 Activate MassMove 表示啟用手動轉接等待。決賽
# 該行報告發送請求的單一 items 的數量，包括第一個請求。堆疊
# 計為 1 item；結果並不確認伺服器是否接受每個請求。

# delay=350 ms，quantity=0 - 皆適用 items。 type=0 取未來手冊中的型
# 轉移。
# destination=0 表示地球，因此表示完整的三元組 x、y、z。 GetX/GetY/GetZ 這裡
# 返回角色的目前位置。
# 呼叫後，用滑鼠拾起並放下樣品。球隊會派出他和其他適合的人
# items 到指定的座標，即使滑鼠位於容器上方。伺服器檢查
# 土地的可用性。

SUB MoveToGround()
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.MassMove(350, 0, 0, 0, x, y, z)
END SUB
```

**參數與執行說明:**

- delay=350 ms，quantity=0 - 皆適用 items。 type=0 取未來手動呼叫的型別。
- destination=0 表示地球，因此表示完整的三元組 x、y、z。 GetX/GetY/GetZ 此處返回角色的目前位置。
- 呼叫後，用滑鼠拾起並放下樣品。該命令會將其和其他匹配的 items 傳送到指定的座標，即使滑鼠位於容器上方。伺服器檢查土地的可用性。

### 背包中最多可攜帶十件已知類型的物品

```vb
# 背包中最多可攜帶十件已知類型的物品
#
# 啟用所選類型的項目的一次性批次傳輸。 Activate MassMove 之後
# 用滑鼠拖曳一個合適的項目：初始容器由此確定。其餘的
# 來自同一來源的此類項目會自動跟隨。第三個參數 -
# TYPE/Graphic，不是 ID 專案。所有表格均包含等待首次人工轉帳；明確的
# 目的地決定了他要去哪裡。
#
# Unit：無值。 Activate MassMove 表示啟用手動轉接等待。決賽
# 該行報告發送請求的單一 items 的數量，包括第一個請求。堆疊
# 計為 1 item；結果並不確認伺服器是否接受每個請求。

# delay=500——半秒；quantity=10 - 整個操作的十個單獨的物品/堆疊。
# type=0x0F7A - 項目的圖形類型。請註明您的類型；物種序號 0x40001234 在此
# 不可接受的。
# destination=backpack — 角色的背包。座標沒有傳輸，所以在裡面
# 使用x=-1、y=-1、z=0。
# 透過先手動傳輸合適的項目來選擇來源。如果來源已經是背包，
# 選擇不同的來源包以方便攜帶。

SUB MoveTenToBackpack()
    UO.MassMove(500, 10, '0x0F7A', 'backpack')
    UO.Print('Drag one matching item from the source chest')
END SUB
```

**參數與執行說明:**

- delay=500——半秒；quantity=10 - 整個操作的十個單獨的物品/堆疊。
- type=0x0F7A - 項目的圖形類型。請註明您的類型；此處不允許使用 0x40001234 形式的序號。
- destination=backpack — 角色的背包。座標不傳輸，所以裡面用的是x=-1、y=-1、z=0。
- 透過先手動傳輸合適的項目來選擇來源。如果來源已經是背包，請選擇不同的來源包以方便攜帶。

### 停止剩餘轉帳

```text
UO.MassMove()
```

**參數與執行說明:**

- 無參數：此形式專門用於關閉模式並取消佇列。
- 透過 Basic Command 將字串指派給單獨的鍵。若要同時停止其他程序，請使用 UO.TerminateAll()。
- 已傳送到伺服器的請求不會被撤回。下次手動拖曳後，停止模式不會自動重新啟動。

### 根據箱子內已有的物品選擇一個位置

```vb
# 根據箱子內已有的物品選擇一個位置
#
# 啟用所選類型的項目的一次性批次傳輸。 Activate MassMove 之後
# 用滑鼠拖曳一個合適的項目：初始容器由此確定。其餘的
# 來自同一來源的此類項目會自動跟隨。第三個參數 -
# TYPE/Graphic，不是 ID 專案。所有表格均包含等待首次人工轉帳；明確的
# 目的地決定了他要去哪裡。
#
# Unit：無值。 Activate MassMove 表示啟用手動轉接等待。決賽
# 該行報告發送請求的單一 items 的數量，包括第一個請求。堆疊
# 計為 1 item；結果並不確認伺服器是否接受每個請求。

# 首先，手動將物品放置在箱子中的所需位置。第一款AddObject選擇寶箱本身
# 並將其儲存為 ID 至 chest。第二個選擇其中的項目並將 ID 儲存在
# position_sample.
# 容器內的項目的 GetX/GetY 傳回其在該容器內的座標。
# 它們不依賴胸部視窗在螢幕上的位置。
# delay=350 ms，quantity=50 整數 items，type=0 由未來手動傳輸決定
# 來源，destination=chest。
# x和y設定了箱子內選定的位置，後者z=0。項目 position_sample 服務
# 只讀座標；來源和傳輸類型由後續手冊確定
# 轉移。
# 對於背包，將 chest 替換為 backpack 或 self。地面用ground及座標
# 卡，例如 UO.GetX()、UO.GetY()、UO.GetZ()，不含字元目前位置的參數。

SUB CopyContainerPosition()
    UO.Print('Select the destination chest')
    UO.AddObject('chest')
    UO.Print('Select an item already at the desired position inside that chest')
    UO.AddObject('position_sample')
    VAR x = UO.GetX('position_sample')
    VAR y = UO.GetY('position_sample')
    UO.MassMove(350, 50, 0, 'chest', x, y, 0)
    UO.Print('Drag one source item to start the transfer')
END SUB
```

**參數與執行說明:**

- 首先，手動將物品放置在箱子中的所需位置。第一個 AddObject 選擇箱子本身並將其存放在 chest 中 ID。第二個選擇其中的項目並將 ID 儲存到 position_sample 中。
- 容器內的項目的 GetX/GetY 傳回其在該容器內的座標。它們不依賴胸部視窗在螢幕上的位置。
- delay=350 ms，quantity=50 整數items，type=0 由將來手動從源轉來決定，destination=chest。
- x和y設定了箱子內選定的位置，後者z=0。 position_sample 項僅用於讀取座標；遷移的來源和類型由後續手動遷移決定。
- 對於背包，將 chest 替換為 backpack 或 self。對於陸地，使用 ground 和地圖座標，如 UO.GetX()、UO.GetY()、UO.GetZ()，不含角色目前位置的參數。

### 從胸部到地面：用滑鼠選擇位置

```vb
# 從胸部到地面：用滑鼠選擇位置
#
# 啟用所選類型的項目的一次性批次傳輸。 Activate MassMove 之後
# 用滑鼠拖曳一個合適的項目：初始容器由此確定。其餘的
# 來自同一來源的此類項目會自動跟隨。第三個參數 -
# TYPE/Graphic，不是 ID 專案。所有表格均包含等待首次人工轉帳；明確的
# 目的地決定了他要去哪裡。
#
# Unit：無值。 Activate MassMove 表示啟用手動轉接等待。決賽
# 該行報告發送請求的單一 items 的數量，包括第一個請求。堆疊
# 計為 1 item；結果並不確認伺服器是否接受每個請求。

# delay=350 - 後續請求之間至少 350 毫秒。 quantity=50 - 最多 50 個人
# items/整堆，包括樣品；這些不是來自一堆的 50 單元。
# 在Activate MassMove之後，取出打開的箱子中的物品並用滑鼠將其放在地上。他的類型
# 原始寶箱由樣品決定； world X/Y/Z 目的地被本地記住
# 這個重置。
# 該箱子中剩餘的相同類型的裝載物品將被發送到同一地點
# 土地。嵌套袋和其他類型的內容不受影響。適用於所有適合的items
# 輸入 0，而不是 50。
# MassMove沒有回傳值。開啟模式後程式結束，開啟
# 繼續在客戶端工作。最終訊息計算發送的請求，而不是
# 伺服器確認。若要取消剩餘佇列，請呼叫 UO.MassMove()。

SUB ChestToGroundByMouse()
    ' Arm the mode before picking up the first item.
    UO.MassMove(350, 50)
    ' Drag one stack from the chest onto a nearby world tile.
    UO.Print('Drag one item from the chest onto the ground')
END SUB
```

**參數與執行說明:**

- delay=350 - 後續請求之間至少 350 毫秒。 quantity=50 - 最多 50 單一 items/整個堆疊，包括樣本；這些不是來自一堆的 50 單元。
- 在Activate MassMove之後，取出打開的箱子中的物品並用滑鼠將其放在地上。其類型和原寶箱是由圖案決定的；世界 X/Y/Z 目的地將被記住在此重置的位置。
- 該箱子中剩餘的相同類型的裝載物品將被發送到地面上的同一點。嵌套袋和其他類型的內容不受影響。對於所有適用的 items，將 50 替換為 0。
- MassMove沒有回傳值。模式啟用後流程結束，佇列繼續在客戶端工作。最終訊息計算發送的請求，而不是伺服器確認。若要取消剩餘佇列，請呼叫 UO.MassMove()。

---

[ru](API-UO-MassMove) · [en](API-UO-MassMove-en) · [uk](API-UO-MassMove-uk) · [de](API-UO-MassMove-de) · [fr](API-UO-MassMove-fr) · [it](API-UO-MassMove-it) · [es](API-UO-MassMove-es) · [zh-tw](API-UO-MassMove-zh-tw) · [ja](API-UO-MassMove-ja) · [ko](API-UO-MassMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
