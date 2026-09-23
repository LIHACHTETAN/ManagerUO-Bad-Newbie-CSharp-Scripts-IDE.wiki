# UO.BookGetPageText

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Books](UO-Topic-books)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取最後開啟書籍的一頁內容。

## 完整語法

```text
UO.BookGetPageText(Page:Any) -> Any
```

## 參數

- `Page` — 從1起算的頁碼，不是書籍ID。頁數由伺服器提供。

## 傳回值

String：以換行分隔的頁面文字，去掉末尾空白行。沒有開啟書籍、頁面未載入或頁碼無效也會回傳空字串；不能以此證明頁面存在或可寫入。

## 行為

- 先透過遊戲操作開啟目標書籍。指令選用最後開啟的書，沒有ID參數；多本書時請確認目標。Get只讀取已收到的資料，不會要求缺少的頁面。
- 管理員即使沒有圖形畫面，也會在工作階段中保存書籍。關閉並重新開啟遊戲視窗會保留書與草稿。關閉書本本身會將其移出已開啟書籍；斷線則清除伺服器書籍。
- 只有可編輯書籍能寫入。無效頁碼與過長文字會遭拒絕。BookSetText會在傳送前檢查所有頁面，因此後面頁面的錯誤不會導致只寫入一部分。

### 內部函式：從呼叫到結果

伺服器傳送標頭、頁數與內文。SessionBooks檢查完整封包後保存並更新畫面。Basic經由bridge選擇最後的書，SessionBook讀取內文或檢查後傳送寫入封包。ModernBookGump顯示相同資料，並在分離圖形畫面時保存草稿。

#### 1. GetOpenBook

先透過遊戲操作開啟目標書籍。指令選用最後開啟的書，沒有ID參數；多本書時請確認目標。Get只讀取已收到的資料，不會要求缺少的頁面。

管理員即使沒有圖形畫面，也會在工作階段中保存書籍。關閉並重新開啟遊戲視窗會保留書與草稿。關閉書本本身會將其移出已開啟書籍；斷線則清除伺服器書籍。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `GetOpenBook`.

#### 2. SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*

只有可編輯書籍能寫入。無效頁碼與過長文字會遭拒絕。BookSetText會在傳送前檢查所有頁面，因此後面頁面的錯誤不會導致只寫入一部分。

String：以換行分隔的頁面文字，去掉末尾空白行。沒有開啟書籍、頁面未載入或頁碼無效也會回傳空字串；不能以此證明頁面存在或可寫入。

專案原始碼: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; 函式 `SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*`.

先透過遊戲操作開啟目標書籍。指令選用最後開啟的書，沒有ID參數；多本書時請確認目標。Get只讀取已收到的資料，不會要求缺少的頁面。


## 範例

### 直接使用

```vb
# 直接使用
#
# 讀取最後開啟書籍的一頁內容。
#
# String：以換行分隔的頁面文字，去掉末尾空白行。沒有開啟書籍、頁面未載入或頁碼無效也會回傳空字串；不能以此證明頁面存在或可寫入。

SUB Main()
    # 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

    VAR text = UO.BookGetPageText(1)
    IF text <> "" THEN
        UO.Print(text)
    END IF
END SUB
```

**參數與執行說明:**

- 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

### 實用情境

```vb
# 實用情境
#
# 讀取最後開啟書籍的一頁內容。
#
# String：以換行分隔的頁面文字，去掉末尾空白行。沒有開啟書籍、頁面未載入或頁碼無效也會回傳空字串；不能以此證明頁面存在或可寫入。

SUB Main()
    # 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

    VAR firstPage = UO.BookGetPageText(1)
    IF firstPage <> "" THEN
        UO.BookSetPageText(3, firstPage)
    END IF
END SUB
```

**參數與執行說明:**

- 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

### 完整輔助函式

```vb
# 完整輔助函式
#
# 讀取最後開啟書籍的一頁內容。
#
# String：以換行分隔的頁面文字，去掉末尾空白行。沒有開啟書籍、頁面未載入或頁碼無效也會回傳空字串；不能以此證明頁面存在或可寫入。

SUB Main()
    # 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

    ReplaceCampNote(2)
END SUB

SUB ReplaceCampNote(page)
    VAR text = UO.BookGetPageText(page)
    IF text = "Camp A" THEN
        UO.BookSetPageText(page, "Camp B")
    END IF
END SUB
```

**參數與執行說明:**

- 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

[Русский](API-UO-BookGetPageText) · [English](API-UO-BookGetPageText-en) · [Українська](API-UO-BookGetPageText-uk) · [Deutsch](API-UO-BookGetPageText-de) · [Français](API-UO-BookGetPageText-fr) · [Italiano](API-UO-BookGetPageText-it) · [Español](API-UO-BookGetPageText-es) · [繁體中文](API-UO-BookGetPageText-zh-tw) · [日本語](API-UO-BookGetPageText-ja) · [한국어](API-UO-BookGetPageText-ko)
