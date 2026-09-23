# UO.SendShopReply

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Trading](UO-Topic-shops-vendors)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

向最近有效的NPC報價提交商品選擇。開啟的報價決定是向NPC購買還是賣給NPC。

## 完整語法

```text
UO.SendShopReply(reply:Any) -> Unit
```

## 參數

- `reply` — 字串"serial:quantity"；多列用|、;或逗號分隔，=可代替:。serial是GetShopList的商品列ID，十進位或0x，不是類型或商人ID。quantity是正整數單位數，不是堆數，省略為1。不分大小寫的"accept"或"1"確認視窗草稿，空字串以空回覆取消。

## 傳回值

Unit：沒有回傳值、Boolean、總額或購買確認。由伺服器決定；提交後檢查物品、金錢或訊息。

## 行為

- 先在遊戲中向指定NPC開啟購買或出售並等待伺服器報價。指令不搜尋商人、開啟交易、設定個人vendor價格或在箱子間搬物。不接受商人ID參數，使用最近的報價。
- 管理員在無圖形時仍將報價和草稿保存在工作階段，重開時恢復視窗。關閉商店本身、回覆、伺服器關閉或斷線會移除報價。Bad Newbie自動買賣可能先於腳本處理。
- 讀取不傳送封包。這是已收資料快照，不保證目前庫存。amount計算單位，GetArrayLength(rows)計算列。SendShopReply不接受價格。
- 明確清單取代草稿。重複serial會累加數量並限制在完整報價數量內。未知ID、無效或非正數量會在傳送前拒絕整個回覆並保留報價。無報價的SendShopReply會報錯。"0"不是取消，請用""。

### 內部函式：從呼叫到結果

SessionShops檢查完整清單與價格並保存報價，bridge在工作階段執行緒執行。GetItems組成列，ParseSelection驗證選擇，Reply傳送購買0x3B或出售0x9F後關閉報價。ShopGump顯示同一狀態，分離時保存數量和捲動。伺服器關閉不會重複回覆。

#### 1. SendShopReply

先在遊戲中向指定NPC開啟購買或出售並等待伺服器報價。指令不搜尋商人、開啟交易、設定個人vendor價格或在箱子間搬物。不接受商人ID參數，使用最近的報價。

字串"serial:quantity"；多列用|、;或逗號分隔，=可代替:。serial是GetShopList的商品列ID，十進位或0x，不是類型或商人ID。quantity是正整數單位數，不是堆數，省略為1。不分大小寫的"accept"或"1"確認視窗草稿，空字串以空回覆取消。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `SendShopReply`.

#### 2. SessionShop.ParseSelection/Reply

明確清單取代草稿。重複serial會累加數量並限制在完整報價數量內。未知ID、無效或非正數量會在傳送前拒絕整個回覆並保留報價。無報價的SendShopReply會報錯。"0"不是取消，請用""。

管理員在無圖形時仍將報價和草稿保存在工作階段，重開時恢復視窗。關閉商店本身、回覆、伺服器關閉或斷線會移除報價。Bad Newbie自動買賣可能先於腳本處理。

專案原始碼: `src/ClassicUO.Client/Game/Managers/SessionShops.cs`; 函式 `SessionShop.ParseSelection/Reply`.

Unit：沒有回傳值、Boolean、總額或購買確認。由伺服器決定；提交後檢查物品、金錢或訊息。


## 範例

### 選擇第一列最多三個

```vb
# 選擇第一列最多三個
#
# 向最近有效的NPC報價提交商品選擇。開啟的報價決定是向NPC購買還是賣給NPC。
#
# Unit：沒有回傳值、Boolean、總額或購買確認。由伺服器決定；提交後檢查物品、金錢或訊息。

SUB Main()
    # 選第一列最多3個。購買報價會買入、出售報價會賣出，請先確認方向。

    VAR rows = UO.GetShopList()
    IF GetArrayLength(rows) = 0 THEN
        RETURN
    END IF
    VAR amount = CInt(GetWord(rows[0], 3, "|"))
    IF amount > 3 THEN
        amount = 3
    END IF
    IF amount > 0 THEN
        UO.SendShopReply(GetWord(rows[0], 0, "|") + ":" + CStr(amount))
    END IF
END SUB
```

**參數與執行說明:**

- 選第一列最多3個。購買報價會買入、出售報價會賣出，請先確認方向。

### 在預算內選擇

```vb
# 在預算內選擇
#
# 向最近有效的NPC報價提交商品選擇。開啟的報價決定是向NPC購買還是賣給NPC。
#
# Unit：沒有回傳值、Boolean、總額或購買確認。由伺服器決定；提交後檢查物品、金錢或訊息。

SUB Main()
    # 僅購買：預算30、類型0x0E21。單價為正且在餘額內的符合列各選1個，用|合為一次回覆。

    VAR budget = 30
    VAR reply = ""
    VAR rows = UO.GetShopList()
    FOR VAR i = 0 TO GetArrayLength(rows) - 1
        VAR row = rows[i]
        IF GetWord(row, 1, "|") = "0x0E21" THEN
            VAR price = CDbl(GetWord(row, 4, "|"))
            VAR amount = CInt(GetWord(row, 3, "|"))
            IF price > 0 AND price <= budget AND amount > 0 THEN
                IF reply <> "" THEN
                    reply = reply + "|"
                END IF
                reply = reply + GetWord(row, 0, "|") + ":1"
                budget = budget - price
            END IF
        END IF
    NEXT
    IF reply <> "" THEN
        UO.SendShopReply(reply)
    END IF
END SUB
```

**參數與執行說明:**

- 僅購買：預算30、類型0x0E21。單價為正且在餘額內的符合列各選1個，用|合為一次回覆。

### 確認視窗草稿

```vb
# 確認視窗草稿
#
# 向最近有效的NPC報價提交商品選擇。開啟的報價決定是向NPC購買還是賣給NPC。
#
# Unit：沒有回傳值、Boolean、總額或購買確認。由伺服器決定；提交後檢查物品、金錢或訊息。

SUB Main()
    # 先在商店視窗選數量。"accept"確認關閉圖形後仍保存的草稿。沒有選擇則空回覆；"1"是確認的別名。

    UO.SendShopReply("accept")
END SUB
```

**參數與執行說明:**

- 先在商店視窗選數量。"accept"確認關閉圖形後仍保存的草稿。沒有選擇則空回覆；"1"是確認的別名。

### 取消報價

```vb
# 取消報價
#
# 向最近有效的NPC報價提交商品選擇。開啟的報價決定是向NPC購買還是賣給NPC。
#
# Unit：沒有回傳值、Boolean、總額或購買確認。由伺服器決定；提交後檢查物品、金錢或訊息。

SUB Main()
    # 空字串傳送空回覆並關閉報價。GetShopList不能區分空報價與無報價。

    IF GetArrayLength(UO.GetShopList()) > 0 THEN
        UO.SendShopReply("")
    END IF
END SUB
```

**參數與執行說明:**

- 空字串傳送空回覆並關閉報價。GetShopList不能區分空報價與無報價。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](API-Catalog-Shops)

[Русский](API-UO-SendShopReply) · [English](API-UO-SendShopReply-en) · [Українська](API-UO-SendShopReply-uk) · [Deutsch](API-UO-SendShopReply-de) · [Français](API-UO-SendShopReply-fr) · [Italiano](API-UO-SendShopReply-it) · [Español](API-UO-SendShopReply-es) · [繁體中文](API-UO-SendShopReply-zh-tw) · [日本語](API-UO-SendShopReply-ja) · [한국어](API-UO-SendShopReply-ko)
