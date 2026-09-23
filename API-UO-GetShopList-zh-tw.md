# UO.GetShopList

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Trading](UO-Topic-shops-vendors)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取最近有效的NPC商店報價商品，讓腳本在買賣前檢查類型、數量與價格。

## 完整語法

```text
UO.GetShopList() -> Any
```

## 參數

沒有參數。

## 傳回值

Array of String，索引從0開始。每列是serial|graphic|hue|amount|price|name。serial是商品列ID、graphic是類型、hue是顏色；前三欄使用0x格式。amount是可用單位數減去視窗草稿數量，price是單價。無報價則為空陣列，不是Boolean。只有前五個|分隔欄位，剩下全部是名稱，名稱也可包含|。

## 行為

- 先在遊戲中向指定NPC開啟購買或出售並等待伺服器報價。指令不搜尋商人、開啟交易、設定個人vendor價格或在箱子間搬物。不接受商人ID參數，使用最近的報價。
- 管理員在無圖形時仍將報價和草稿保存在工作階段，重開時恢復視窗。關閉商店本身、回覆、伺服器關閉或斷線會移除報價。Bad Newbie自動買賣可能先於腳本處理。
- 讀取不傳送封包。這是已收資料快照，不保證目前庫存。amount計算單位，GetArrayLength(rows)計算列。SendShopReply不接受價格。
- 明確清單取代草稿。重複serial會累加數量並限制在完整報價數量內。未知ID、無效或非正數量會在傳送前拒絕整個回覆並保留報價。無報價的SendShopReply會報錯。"0"不是取消，請用""。

### 內部函式：從呼叫到結果

SessionShops檢查完整清單與價格並保存報價，bridge在工作階段執行緒執行。GetItems組成列，ParseSelection驗證選擇，Reply傳送購買0x3B或出售0x9F後關閉報價。ShopGump顯示同一狀態，分離時保存數量和捲動。伺服器關閉不會重複回覆。

#### 1. GetShopList

先在遊戲中向指定NPC開啟購買或出售並等待伺服器報價。指令不搜尋商人、開啟交易、設定個人vendor價格或在箱子間搬物。不接受商人ID參數，使用最近的報價。

Array of String，索引從0開始。每列是serial|graphic|hue|amount|price|name。serial是商品列ID、graphic是類型、hue是顏色；前三欄使用0x格式。amount是可用單位數減去視窗草稿數量，price是單價。無報價則為空陣列，不是Boolean。只有前五個|分隔欄位，剩下全部是名稱，名稱也可包含|。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `GetShopList`.

#### 2. SessionShop.GetItems

讀取不傳送封包。這是已收資料快照，不保證目前庫存。amount計算單位，GetArrayLength(rows)計算列。SendShopReply不接受價格。

管理員在無圖形時仍將報價和草稿保存在工作階段，重開時恢復視窗。關閉商店本身、回覆、伺服器關閉或斷線會移除報價。Bad Newbie自動買賣可能先於腳本處理。

專案原始碼: `src/ClassicUO.Client/Game/Managers/SessionShops.cs`; 函式 `SessionShop.GetItems`.

讀取不傳送封包。這是已收資料快照，不保證目前庫存。amount計算單位，GetArrayLength(rows)計算列。SendShopReply不接受價格。


## 範例

### 讀取第一列

```vb
# 讀取第一列
#
# 讀取最近有效的NPC商店報價商品，讓腳本在買賣前檢查類型、數量與價格。
#
# Array of
# String，索引從0開始。每列是serial|graphic|hue|amount|price|name。serial是商品列ID、graphic是類型、hue是顏色；前三欄使用0x格式。amount是可用單位數減去視窗草稿數量，price是單價。無報價則為空陣列，不是Boolean。只有前五個|分隔欄位，剩下全部是名稱，名稱也可包含|。

SUB Main()
    # GetWord：0 serial、1 graphic、2 hue、3數量、4價格。讀rows[0]前檢查長度。

    VAR rows = UO.GetShopList()
    IF GetArrayLength(rows) = 0 THEN
        RETURN
    END IF
    VAR serial = GetWord(rows[0], 0, "|")
    VAR itemType = GetWord(rows[0], 1, "|")
    VAR amount = CInt(GetWord(rows[0], 3, "|"))
    VAR price = CDbl(GetWord(rows[0], 4, "|"))
    UO.Print(serial + " / " + itemType + " / " + CStr(amount) + " / " + CStr(price))
END SUB
```

**參數與執行說明:**

- GetWord：0 serial、1 graphic、2 hue、3數量、4價格。讀rows[0]前檢查長度。

### 限制單價購買最多十個繃帶

```vb
# 限制單價購買最多十個繃帶
#
# 讀取最近有效的NPC商店報價商品，讓腳本在買賣前檢查類型、數量與價格。
#
# Array of
# String，索引從0開始。每列是serial|graphic|hue|amount|price|name。serial是商品列ID、graphic是類型、hue是顏色；前三欄使用0x格式。amount是可用單位數減去視窗草稿數量，price是單價。無報價則為空陣列，不是Boolean。只有前五個|分隔欄位，剩下全部是名稱，名稱也可包含|。

SUB Main()
    # 僅限已開啟的購買報價。0x0E21是繃帶、5是單價上限、10是數量上限。使用第一個符合列的實際serial。

    VAR rows = UO.GetShopList()
    FOR VAR i = 0 TO GetArrayLength(rows) - 1
        VAR row = rows[i]
        IF GetWord(row, 1, "|") = "0x0E21" THEN
            VAR price = CDbl(GetWord(row, 4, "|"))
            VAR amount = CInt(GetWord(row, 3, "|"))
            IF price > 0 AND price <= 5 AND amount > 0 THEN
                IF amount > 10 THEN
                    amount = 10
                END IF
                UO.SendShopReply(GetWord(row, 0, "|") + ":" + CStr(amount))
                RETURN
            END IF
        END IF
    NEXT
END SUB
```

**參數與執行說明:**

- 僅限已開啟的購買報價。0x0E21是繃帶、5是單價上限、10是數量上限。使用第一個符合列的實際serial。

### 計算指定類型庫存

```vb
# 計算指定類型庫存
#
# 讀取最近有效的NPC商店報價商品，讓腳本在買賣前檢查類型、數量與價格。
#
# Array of
# String，索引從0開始。每列是serial|graphic|hue|amount|price|name。serial是商品列ID、graphic是類型、hue是顏色；前三欄使用0x格式。amount是可用單位數減去視窗草稿數量，price是單價。無報價則為空陣列，不是Boolean。只有前五個|分隔欄位，剩下全部是名稱，名稱也可包含|。

SUB Main()
    # 完整輔助函式累加所有符合類型的amount，空則為0。這是可用單位，不是生物或身上物品數。

    VAR available = CountOfferedType("0x0E21")
    IF available < 10 THEN
        UO.Print("Bandage stock below 10: " + CStr(available))
    END IF
END SUB

FUNCTION CountOfferedType(itemType)
    VAR total = 0
    VAR rows = UO.GetShopList()
    FOR VAR i = 0 TO GetArrayLength(rows) - 1
        IF GetWord(rows[i], 1, "|") = itemType THEN
            total = total + CInt(GetWord(rows[i], 3, "|"))
        END IF
    NEXT
    RETURN total
END FUNCTION
```

**參數與執行說明:**

- 完整輔助函式累加所有符合類型的amount，空則為0。這是可用單位，不是生物或身上物品數。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](API-Catalog-Shops)

[Русский](API-UO-GetShopList) · [English](API-UO-GetShopList-en) · [Українська](API-UO-GetShopList-uk) · [Deutsch](API-UO-GetShopList-de) · [Français](API-UO-GetShopList-fr) · [Italiano](API-UO-GetShopList-it) · [Español](API-UO-GetShopList-es) · [繁體中文](API-UO-GetShopList-zh-tw) · [日本語](API-UO-GetShopList-ja) · [한국어](API-UO-GetShopList-ko)
