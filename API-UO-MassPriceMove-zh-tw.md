# UO.MassPriceMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

允許從一台 TYPE 批量轉移物品，並在其供應商庫存中自動定價。來源由第一次手動傳輸決定。每個堆疊作為一個整體進行傳輸，視為一個item；在提出價格請求後，客戶做出回應，然後才繼續排隊。

## 完整語法

```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## 參數

- `delay` — 第一個參數是傳輸請求之間的延遲（以毫秒為單位），是從 0 到 2147483647 的整數。 350表示0，35秒。對於 0，每個遊戲幀最多發送一次下一次傳輸。 GrabDelay 沒有新增延遲。負值會停用該模式並清除佇列；對於關閉，最好使用清晰的符號 UO.MassPriceMove()。
- `quantity` — 第二個參數是單一物件項的 TOTAL 限制 (items)，包括第一次手動傳輸。一疊/疊算是 1 item，無論裡面的數量是多少。 50 表示最多 50 整個堆疊或 50 單一專案。在此限制下堆疊不會分裂。 0 - 所有適用的items。不允許使用負值。
- `type` — 第三個參數是物品類型代碼（Graphic/Type），整數0..65535，例如0x0EED或字串"0x0EED"代表黃金。這不是 serial/ID，也不是名稱 AddObject。 0 透過第一次手動傳輸來確定類型。對於顯式類型，拖曳另一個類型不會啟動佇列；該模式繼續等待合適的項目。
- `price` — 第四個必要參數是每個完全公開的 item/堆疊的總價格 0..2147483647。 0的意思是空閒，不關機。負價被拒絕。
- `destination` — 第五個可選參數是 serial 或供應商庫存中保存的容器名稱。如果不存在，則取自手動重置。一個普通的背包，地上的一個箱子destination=0這裡就出現了偏差：不可能在地上定價。
- `x` — 第六個參數是供應商容器內的 X：-1 或 65535 用於自動放置，否則為 0..65535。僅與 Y 和 Z 一起表示。
- `y` — 第七個參數是供應商容器內的 Y：-1/65535 用於自動放置，否則為 0..65535。僅與 X 和 Z 一起表示。
- `z` — 第8個參數是高度-128..127，通常是容器內的0。沒有明確的 X/Y/Z，使用給定的 destination、-1、-1、0；手動分配時，將採用重設位置。

## 傳回值

Unit：無值。 Activate MassPriceMove 包括等待手動樣品。轉帳和價格訊息表明請求已提交，並不保證伺服器接受。

## 行為

- 具有 0、4、5 或 8 參數的形式。確切順序：delay、quantity、type、price、destination、x、y、z。不支援部分座標三元組。
- 首先，呼叫命令，然後拾取並拖曳整個適當的項目。類型 0 記住它是 TYPE；顯式類型會跳過其他類型的手動包裝。來源始終取自第一個合適的項目。
- 數量包括第一本手冊 item。 50 表示 100 中的 50 完整堆疊，而不是堆疊中的 50 單元。 0 - 所有適合的直體。顏色不會被過濾，巢狀容器不會展開。
- 適用AllPrice價格請求識別規則，包括ASCII/Unicode和10秒等待。暫停 delay - 最小間隔：緩慢的伺服器會增加它以免混淆價格。
- 普通模式AllPrice不需要啟用。此操作的價格優先於AllPrice。不建議更改 AllPrice 的價格或在佇列期間手動傳輸其他項目：未知回應或伺服器故障會中斷佇列。
- MassPriceMove()關閉目前傳輸佇列並取消掛起的價格回應；通用AllPrice，如果單獨啟用，則保留。 TerminateAll() 關閉兩種模式。這是與 MassMove 相同的佇列：新啟動取代舊啟動。
- 如果價格請求未被識別，則該命令將離開對話方塊以進行手動輸入並停止進一步的傳輸。伺服器故障、死亡、地圖更改和不可用的物品/容器也會停止工作。
- 正確地重複呼叫相同指令，同時模式仍在等待第一次滑鼠拖曳，關閉等待：Deactivate MassMove/MassPriceMove 直接出現在遊戲視窗中。下一次呼叫將重新開啟該模式。第一次傳輸後，使用無參形式停止剩餘隊列。已經發送的請求不會被回滾。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

允許從一台 TYPE 批量轉移物品，並在供應商庫存中自動定價。來源由第一次手動傳輸決定。每個堆疊作為一個整體進行傳輸，視為一個item；在提出價格請求後，客戶做出回應，然後才繼續排隊。

報名表：
```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

具有 0、4、5 或 8 參數的形式。確切順序：delay、quantity、type、price、destination、x、y、z。不支援部分座標三元組。

已驗證片段C#：
```csharp
case "masspricemove":
                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);
                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),
                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),
                        NumberConversions.ToInt(arguments[3]),
                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,
                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. MassPriceMove

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

首先，呼叫命令，然後拾取並拖曳整個適當的項目。類型 0 記住它是 TYPE；顯式類型會跳過其他類型的手動包裝。來源始終取自第一個合適的項目。

測試片段C#：
```csharp
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)
            => Invoke(() =>
            {
                _manager.CancelVendorPrices();
                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);
            });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `MassPriceMove`.

Unit：無值。 Activate MassPriceMove 包括等待手動樣品。轉帳和價格訊息表明請求已提交，並不保證伺服器接受。


## 範例

### 用價格移動50堆疊，用滑鼠確定類型

```vb
# 用價格移動50堆疊，用滑鼠確定類型
#
# 支援批量轉移一台 TYPE 的商品，並在庫存中自動定價
# 你的供應商。來源由第一次手動傳輸決定。每個堆疊都被完全傳輸
# 並被視為一個 item；詢問價格後，客戶做出回應，然後才繼續
# 隊列。
#
# Unit：無值。 Activate MassPriceMove 包括等待手動樣品。關於的消息
# 轉帳和價格表示發送的請求，並不保證伺服器接受。

# delay=350 毫秒；quantity=50 個體items，含第一本說明書；type=0 記得TYPE
# 樣品；對於每個 item 整體而言，price=125。
# destination 和座標遺失：將樣品直接拖曳到供應商的庫存中。
# 如果原始堆疊為 100，則最多傳輸 50 全堆疊。每份收到的價格為125
# 伺服器請求後。

SUB StockVendor()
    UO.MassPriceMove(350, 50, 0, 125)
    UO.Print('Drag one complete stack into your vendor bag')
END SUB
```

**參數與執行說明:**

- delay=350 毫秒; quantity=50 個人 items，包括第一本手冊； type=0 記得 TYPE 樣本; price=125 對於每個 item 完全。
- destination 和座標遺失：將樣品直接拖曳到供應商的庫存中。
- 如果原始堆疊為 100，則最多傳輸 50 全堆疊。在伺服器請求後，每個人都會收到 125 的價格。

### 所有已知類型的物品放入所選供應商包中

```vb
# 所有已知類型的物品放入所選供應商包中
#
# 支援批量轉移一台 TYPE 的商品，並在庫存中自動定價
# 你的供應商。來源由第一次手動傳輸決定。每個堆疊都被完全傳輸
# 並被視為一個 item；詢問價格後，客戶做出回應，然後才繼續
# 隊列。
#
# Unit：無值。 Activate MassPriceMove 包括等待手動樣品。關於的消息
# 轉帳和價格表示發送的請求，並不保證伺服器接受。

# AddObject 提示您選擇供應商包並將其另存為 vendor_bag。這是ID目的地；
# type 仍為代碼 0x0F7A。
# delay=500、quantity=0 無限制、type=0x0F7A、price=250、destination=vendor_bag。
# X/Y/Z 缺失：-1、-1、0。若要啟動佇列，請手動拖曳一項
# 合適的類型；由此確定原始包。

SUB StockKnownType()
    UO.AddObject('vendor_bag')
    UO.MassPriceMove(500, 0, '0x0F7A', 250, 'vendor_bag')
    UO.Print('Now drag one matching item from the source')
END SUB
```

**參數與執行說明:**

- AddObject 提示您選擇供應商包並將其另存為 vendor_bag。這是 ID目的地；type 仍為代碼 0x0F7A。
- delay=500、quantity=0 無限制、type=0x0F7A、price=250、destination=vendor_bag。
- X/Y/Z 缺失：-1、-1、0。若要啟動佇列，請手動拖曳適當類型的一項；由此確定原始套件。

### 指定所有八個參數並放入袋子內

```vb
# 指定所有八個參數並放入袋子內
#
# 支援批量轉移一台 TYPE 的商品，並在庫存中自動定價
# 你的供應商。來源由第一次手動傳輸決定。每個堆疊都被完全傳輸
# 並被視為一個 item；詢問價格後，客戶做出回應，然後才繼續
# 隊列。
#
# Unit：無值。 Activate MassPriceMove 包括等待手動樣品。關於的消息
# 轉帳和價格表示發送的請求，並不保證伺服器接受。

# delay=350 毫秒; quantity=10 滿的 items; type=itemType=0x0EED; price=1000 對於每一個完整的
# 堆疊
# destination=vendorBag - 來自供應商的真實 ID 包，替換範例。這是第五個參數
# 不是第四個。
# x=60，y=70 - 此套件內的空間，z=0。這些不是角色在地圖上的座標。
# 呼叫後，手動從來源中拖放適當的範例。如果伺服器拒絕
# 放置，進一步的請求將被終止。

SUB StockAtPosition()
    VAR itemType = '0x0EED'
    VAR vendorBag = '0x40005678'
    UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0)
END SUB
```

**參數與執行說明:**

- delay=350 毫秒；quantity=10全items;type=itemType=0x0EED;每個完整堆疊的 price=1000。
- destination=vendorBag - 來自供應商的真實 ID 包，替換範例。這是第五個參數，而不是第四個。
- x=60，y=70 - 此套件內的空間，z=0。這些不是角色在地圖上的座標。
- 呼叫後，手動從來源中拖放適當的範例。如果伺服器拒絕放置，則將停止進一步的請求。

### 取消隊列和等待價格響應

```vb
# 取消隊列和等待價格響應
#
# 支援批量轉移一台 TYPE 的商品，並在庫存中自動定價
# 你的供應商。來源由第一次手動傳輸決定。每個堆疊都被完全傳輸
# 並被視為一個 item；詢問價格後，客戶做出回應，然後才繼續
# 隊列。
#
# Unit：無值。 Activate MassPriceMove 包括等待手動樣品。關於的消息
# 轉帳和價格表示發送的請求，並不保證伺服器接受。

# 如果不帶參數，則命令將關閉共用批次傳輸佇列並清除其掛起佇列。
# 價格反應。
# 伺服器已接受的價格和轉帳不會回滾。停止其他程式並
# 單獨包含 AllPrice 使用 UO.TerminateAll()。

SUB StopVendorTransfer()
    UO.MassPriceMove()
END SUB
```

**參數與執行說明:**

- 如果不帶參數，則該命令將關閉一般批量傳輸佇列並清除其掛起的價格回應。
- 伺服器已接受的價格和轉帳不會回滾。若要停止其他程序並單獨啟用 AllPrice，請使用 UO.TerminateAll()。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-MassPriceMove) · [en](API-UO-MassPriceMove-en) · [uk](API-UO-MassPriceMove-uk) · [de](API-UO-MassPriceMove-de) · [fr](API-UO-MassPriceMove-fr) · [it](API-UO-MassPriceMove-it) · [es](API-UO-MassPriceMove-es) · [zh-tw](API-UO-MassPriceMove-zh-tw) · [ja](API-UO-MassPriceMove-ja) · [ko](API-UO-MassPriceMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
