# UO.EquipT

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

尋找背包中指定graphic/type的物品，並嘗試將其放置在指定角色圖層上。例如，它允許您在沒有保存的 serial 的情況下裝備一把匕首。團隊沒有選擇角色的身體：0x0190/0x0191 不是這裡合適的武器範例。

## 圖層名稱和編號

|數量 |有效的字串名稱 |
| ---: | --- |
| 0 | `Invalid` |
| 1 | `Rhand`、`RightHand`、`OneHanded` |
| 2 | `Lhand`、`LeftHand`、`TwoHanded` |
| 3 | `Shoes` |
| 4 | `Pants` |
| 5 | `Shirt` |
| 6 | `Hat`、`Helmet` |
| 7 | `Gloves` |
| 8 | `Ring` |
| 9 | `Talisman` |
| 10 | `Neck`、`Necklace` |
| 11 | `Hair` |
| 12 | `Waist` |
| 13 | `Torso` |
| 14 | `Brace`、`Bracelet` |
| 15 | `Face` |
| 16 | `Beard` |
| 17 | `Tunic` |
| 18 | `Ear`、`Earrings` |
| 19 | `Arms` |
| 20 | `Cloak` |
| 21 | `Bpack`、`Backpack`、`BackpackLayer` |
| 22 | `Robe` |
| 23 | `Skirt` |
| 24 | `Legs` |
| 25 | `Mount` |
| 26 | `Rstk`、`ShopBuyRestock` |
| 27 | `NRstk`、`ShopBuy` |
| 28 | `Sell`、`ShopSell` |
| 29 | `Bank` |

一個可識別的名稱並不意味著該層適合穿著任何物品。 Invalid（0）被拒絕；彈匣、彈匣、頭髮和坐騎層不是常規的武器槽。要裝備該物品，它必須具有適當的資料 wearable/layer。

## 完整語法

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.EquipT(layer:Integer, type:Integer) -> Integer
```

## 參數

- `layer` — 裝備層數。線路"Rhand" - 右手（1），"Lhand" - 左手（2）；數字也是可以接受的。所有可識別的名稱都列在圖層表中。字串 "1" 不會取代數字 1：未知的字串名稱會導致錯誤。選擇事物本身的實際層：此指令不會變更其有效槽。
- `type` — 一件 graphic 物品，例如 0x0F51 - 一把匕首。這不是具體事物的serial，也不是身體mobile的graphic。數字或數字 hex 字串。不指定顏色：搜尋任意hue；遞歸搜尋包括背包中已載入的子容器。像 wildcard 這樣的 -1/0xFFFF 搜尋對於選擇武器來說實際上是無用的：將採取第一個可能與圖層不匹配的東西。

## 傳回值

結果取決於參數的類型。兩個精確 Integer （例如， 1, 0x0F51) 選擇一種形式 Equipt 並返回 Integer 1/TRUE，如果客戶端接受設備操作，否則 0/FALSE。帶繩子 layer 或者 type 使用一般形式 EquipT 結果 Unit：沒有值，不要將呼叫分配給變數。命令的字母大小寫不改變形式。沒有表單等待伺服器確認；您可以查看您已經穿過的單品 ObjAtLayer 和 GetType.

## 行為

- 兩個參數都是必需的。首先，FindType 在背包中尋找物品，然後 Equip 檢查其是否合適。搜尋更新整體結果 FindItem/FindCount/GetFoundItems。如果有多個符合項，則選擇第一個適合搜尋的項目；沒有以品質、hue 或名稱單獨選擇。
- 客戶端檢查 wearable 標誌、事物的實際層（1..29）以及提升它的能力。必須載入該項目。伺服器另外決定是否允許佩戴；接受的本地請求並不證明成功。
- 如果沒有項目，則表單 Unit 顯示訊息 No item found；數位形式傳回 0。如果您需要按顏色/serial 選擇特定項目，請單獨使用 FindType 和 Equip。 [UO.Equip](API-UO-Equip-zh-tw) 接受找到的項目的 ID。
- 在等待回應時，請勿同時開始另一個項目傳輸。檢查圖層變化而不是無休止地重複操作。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. EquipT

一般形式轉換type，查找為backpack，並將姓名/號碼轉換為layer。

通話以Unit結束；結果 bridge.Equip 不會傳遞給腳本。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EquipT`.

#### 2. ExecuteLegacyManualAlias

形式 Integer/Integer 執行相同的搜尋並傳回結果 bridge.Equip。

無項目 - 0；找到的 serial 本身並不是該指令的結果。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 3. Equip

檢查wearable，物品層，然後拾取並發送設備。

1 表示已接受的本機操作，而不是已確認的伺服器回應。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Equip`.

以下是完整的自訂功能，等待時間有限。這是一個範例腳本，而不是單獨的內建命令。


## 範例

### 按圖層字串名稱裝備匕首

```vb
SUB Main()
    IF UO.Connected() THEN
        # Rhand - 層 1。 0x0F51 - 背包裡的graphic匕首。
        # 字串形式傳回 Unit: call 作為單獨的一行。
        UO.EquipT("Rhand", 0x0F51)
    END IF
END SUB
```

**參數與執行說明:**

- Rhand 行選擇右側圖層。匕首必須放在裝滿物品的背包中才能拿到。任何顏色；參數的數量始終是兩個。

### 處理號碼表單失敗

```vb
SUB Main()
    # 兩個參數 Integer：結果 1/0 可用。
    VAR accepted = UO.Equipt(1, 0x0F51)
    IF accepted = FALSE THEN
        UO.Print("Dagger equip request was not accepted")
        RETURN
    END IF
    # 伺服器可能會稍後發送確認。
    WAIT(300)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        UO.AddObject("equipped_dagger", worn)
    END IF
END SUB
```

**參數與執行說明:**

- 1 - 層，0x0F51 - type。僅對於結果的數字形式，FALSE 相當於 0。 300 ms - 短暫等待範例；之後沒有任何東西並不能證明伺服器確實故障。

### 功能齊全：穿上並等待所需的type

```vb
FUNCTION EnsureDagger(timeoutMs)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        RETURN TRUE
    END IF
    IF NOT UO.Equipt(1, 0x0F51) THEN
        RETURN FALSE
    END IF
    VAR started = Now()
    WHILE Now() - started < timeoutMs
        WAIT(50)
        worn = UO.ObjAtLayer(1)
        IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
            RETURN TRUE
        END IF
    WEND
    RETURN FALSE
END FUNCTION

SUB Main()
    # timeoutMs=2000 設定最長等待時間（以毫秒為單位）。每 50 毫秒檢查一次不會發送重新裝備。這個自訂函數的TRUE意味著客戶端已經在圖層上看到了想要的type；這是比 Equipt 接受請求的返回更強的檢查。
    IF UO.Connected() AndAlso NOT EnsureDagger(2000) THEN
        UO.Print("Dagger was not confirmed within the timeout")
    END IF
END SUB
```

**參數與執行說明:**

- timeoutMs=2000 設定最長等待時間（以毫秒為單位）。每 50 毫秒檢查一次不會發送重新裝備。這個自訂函數的TRUE意味著客戶端已經在圖層上看到了想要的type；這是比 Equipt 接受請求的返回更強的檢查。

---

[ru](API-UO-EquipT) · [en](API-UO-EquipT-en) · [uk](API-UO-EquipT-uk) · [de](API-UO-EquipT-de) · [fr](API-UO-EquipT-fr) · [it](API-UO-EquipT-it) · [es](API-UO-EquipT-es) · [zh-tw](API-UO-EquipT-zh-tw) · [ja](API-UO-EquipT-ja) · [ko](API-UO-EquipT-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
