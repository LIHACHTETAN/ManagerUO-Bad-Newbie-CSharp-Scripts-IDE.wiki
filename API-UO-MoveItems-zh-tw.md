# UO.MoveItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將所有合適的物品直接從一個容器轉移到另一個容器或轉移到地面。透過graphic和hue選擇項目；每個堆疊都被完全傳輸。這是攜帶東西，而不是角色行走，也不是 MassMove 的互動包含。

## 完整語法

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

## 參數

- `Container` — 原廠貨櫃的Serial，例如backpack、"backpack"，名稱AddObject或hex-ID。內容必須已下載。 0 不是有效來源；ground不選擇角色周圍的東西。對於背包，請指定 backpack，而不是 self。
- `ItemsType` — 物品的 Graphic，例如 0x0EED - 金。不是ID的東西，也不是mobile的身體。負數或 0xFFFF - 所有類型。不接受數組/類型遮罩。
- `ItemsColor` — Hue的東西。 -1（或另一個負數）和 0xFFFF - 任意； 0 - 僅 hue 0。不是 serial 也不是 notoriety。
- `MoveIntoID` — Serial 目標容器或物件別名。適合您的背包 - backpack。對於陸地 - 編號為 0（也為 ground/"ground"/UO.Ground()）。來源和目的地必須不同。此指令中的 -1 不是 backpack 的縮寫。 Self - serial mobile，並且不會自動更換背包。
- `X` — 如果容器非零，則位置在其口令內； -1、-1 將放置位置留給伺服器。在地面上，世界座標為0..65535，兩者均為必填且非負。不是遊戲世界的螢幕像素，也不是路線的終點。
- `Y` — 如果容器非零，則位置在其口令內； -1、-1 將放置位置留給伺服器。在地面上，世界座標為0..65535，兩者均為必填且非負。不是遊戲世界的螢幕像素，也不是路線的終點。
- `Z` — 世界在地面上的高度；使用站點的實際海拔高度（協議範圍 -128..127）。在容器範例中，指示為 0。這不是設備層索引。
- `DelayMS` — 接受的請求之間的延遲（以毫秒為單位）。實際上，max(GrabDelay, max(0, DelayMS))；最後一次傳輸發送後還有一段等待時間。 350並不代表350項目，且不保證在350毫秒內確認。

## 傳回值

如果至少有一個轉帳請求被接受，Any註冊實際上返回Integer 1/TRUE，否則返回0/FALSE。這不是一些項目，也不是所有比賽都會被結轉的保證。待伺服器回應後查看內容。緊急取消會中斷程序，且不需要返回 FALSE。

## 行為

- 所有八個參數都是必需的。原始容器的直接子級列表建立一次；不存在遞歸遍歷。一旦某個包被包含在清單中，它就會作為一件物品與其內容一起移動，而不是被拆包。
- 取得每場比賽的整個當前堆疊。此指令不設定項目或單位數量的限制；對於此類場景，請參閱 [UO.MassMove](API-UO-MassMove-zh-tw)。 Ignore 不用作此範例的附加濾波器。
- 在執行每個操作之前，它會重新檢查該項目是否仍在原始容器中。禁止在自身/後代中嵌套容器以及該項目不可用可能會導致跳過。佇列不是交易：已提交的操作不會回滾。
- 如果source=0，相同的source/destination或負X/Y接地回傳0並報告錯誤。伺服器決定分辨率、範圍、容量和最終結果。請勿同時對吊起的物品進行其他操作。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

在分支中，MoveItems 轉換八個參數並呼叫 bridge.MoveItems。

腳本本身不建構路線，也不行走。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveContainerItems

透過type/hue選擇直接內容；對於每個可用項目，請求傳輸並容忍延遲。

對選定和發送的項目進行計數；向外 MoveItems 僅返回 Sent > 0 作為 1/0。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveContainerItems`.

#### 3. TryMoveItemRequest

檢查項目/作業，拾取整個堆疊並發送 DropItem。

座標取決於容器是 serial 還是 ground=0。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TryMoveItemRequest`.

這些範例指定了現有容器和顯式座標；最終內容以伺服器更新確認為準。


## 範例

### 從選定的箱子中收集黃金到你的背包中

```vb
SUB Main()
    # 提前打開原始寶箱並選擇target。
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse source = backpack OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    # source, gold type, any hue, backpack, auto X/Y, Z, delay ms.
    VAR sent = UO.MoveItems(source, 0x0EED, -1, backpack, -1, -1, 0, 350)
    IF sent = FALSE THEN
        UO.Print("No gold transfer request was accepted")
    END IF
END SUB
```

**參數與執行說明:**

- 0x0EED - type 金； -1 至 ItemsColor - 任何 hue。 backpack之後的-1、-1是在阿甘的自動位置，而不是地面。 350 ms - 考慮到 GrabDelay 的情況下所需的最小延遲。所有直疊的金子都被完整拿走。

### 將繃帶放置在胸部膠布的指定位置

```vb
SUB Main()
    # 在開始之前打開目標箱並選擇它 target。
    VAR destination = ASC(UO.GetSerial("lasttarget"), 0)
    IF destination = 0 OrElse destination = backpack OrElse NOT UO.Exists(destination) THEN
        RETURN
    END IF
    # 30,40 - destination 視窗內的座標。
    VAR sent = UO.MoveItems(backpack, 0x0E21, -1, destination, 30, 40, 0, 350)
    IF sent <> 0 THEN
        UO.Print("Transfer requested; verify the destination contents")
    END IF
END SUB
```

**參數與執行說明:**

- 0x0E21－繃帶，不是人體。 backpack - 來源，destination - serial 胸部。所有比賽均發送至一分30、40；伺服器可以合併堆疊或調整位置。

### 將選定的 type 的所有直疊並排放置在地面上

```vb
FUNCTION DropTypeBesideMe(itemType)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    # 0——地球。 X/Y/Z 是世界座標，而不是阿甘座標。
    RETURN UO.MoveItems(backpack, itemType, -1, 0, x, y, z, 350)
END FUNCTION

SUB Main()
    # 例子展示了黃金。開始前，先檢查空閒電池 X+1/Y。
    IF NOT DropTypeBesideMe(0x0EED) THEN
        UO.Print("No ground drop request was accepted")
    END IF
END SUB
```

**參數與執行說明:**

- itemType 指定類型，而不指定數量；所有的直疊都放在背包中。 X+1/Y/Z 是相同高度的相鄰點的範例：對於斜坡/牆壁，選擇正確的座標。世界模式需要 0 分配。 TRUE只講了接受的請求，不講釋放的背包。

---

[ru](API-UO-MoveItems) · [en](API-UO-MoveItems-en) · [uk](API-UO-MoveItems-uk) · [de](API-UO-MoveItems-de) · [fr](API-UO-MoveItems-fr) · [it](API-UO-MoveItems-it) · [es](API-UO-MoveItems-es) · [zh-tw](API-UO-MoveItems-zh-tw) · [ja](API-UO-MoveItems-ja) · [ko](API-UO-MoveItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
