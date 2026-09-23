# UO.BookClearText

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Books](UO-Topic-books)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

清空已開啟且可編輯書籍的所有頁面，保留書名與作者。

## 完整語法

```text
UO.BookClearText() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit：沒有回傳值。這是寫入要求，不是TRUE/FALSE或伺服器完成確認；伺服器可能拒絕編輯。

## 行為

- 先透過遊戲操作開啟目標書籍。指令選用最後開啟的書，沒有ID參數；多本書時請確認目標。Get只讀取已收到的資料，不會要求缺少的頁面。
- 管理員即使沒有圖形畫面，也會在工作階段中保存書籍。關閉並重新開啟遊戲視窗會保留書與草稿。關閉書本本身會將其移出已開啟書籍；斷線則清除伺服器書籍。
- 只有可編輯書籍能寫入。無效頁碼與過長文字會遭拒絕。BookSetText會在傳送前檢查所有頁面，因此後面頁面的錯誤不會導致只寫入一部分。
- BookClearText向每頁傳送空文字，刪除先前內容。請在自己的可編輯副本上使用。書名與作者不變。

### 內部函式：從呼叫到結果

伺服器傳送標頭、頁數與內文。SessionBooks檢查完整封包後保存並更新畫面。Basic經由bridge選擇最後的書，SessionBook讀取內文或檢查後傳送寫入封包。ModernBookGump顯示相同資料，並在分離圖形畫面時保存草稿。

#### 1. GetOpenBook

先透過遊戲操作開啟目標書籍。指令選用最後開啟的書，沒有ID參數；多本書時請確認目標。Get只讀取已收到的資料，不會要求缺少的頁面。

管理員即使沒有圖形畫面，也會在工作階段中保存書籍。關閉並重新開啟遊戲視窗會保留書與草稿。關閉書本本身會將其移出已開啟書籍；斷線則清除伺服器書籍。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `GetOpenBook`.

#### 2. SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*

只有可編輯書籍能寫入。無效頁碼與過長文字會遭拒絕。BookSetText會在傳送前檢查所有頁面，因此後面頁面的錯誤不會導致只寫入一部分。

Unit：沒有回傳值。這是寫入要求，不是TRUE/FALSE或伺服器完成確認；伺服器可能拒絕編輯。

專案原始碼: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; 函式 `SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*`.

先透過遊戲操作開啟目標書籍。指令選用最後開啟的書，沒有ID參數；多本書時請確認目標。Get只讀取已收到的資料，不會要求缺少的頁面。


## 範例

### 直接使用

```vb
# 直接使用
#
# 清空已開啟且可編輯書籍的所有頁面，保留書名與作者。
#
# Unit：沒有回傳值。這是寫入要求，不是TRUE/FALSE或伺服器完成確認；伺服器可能拒絕編輯。

SUB Main()
    # 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

    UO.BookClearText()
END SUB
```

**參數與執行說明:**

- 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

### 實用情境

```vb
# 實用情境
#
# 清空已開啟且可編輯書籍的所有頁面，保留書名與作者。
#
# Unit：沒有回傳值。這是寫入要求，不是TRUE/FALSE或伺服器完成確認；伺服器可能拒絕編輯。

SUB Main()
    # 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

    UO.BookClearText()
    UO.BookSetHeader("New expedition", "Alice")
    UO.BookSetPageText(1, "Bring bandages")
END SUB
```

**參數與執行說明:**

- 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

### 完整輔助函式

```vb
# 完整輔助函式
#
# 清空已開啟且可編輯書籍的所有頁面，保留書名與作者。
#
# Unit：沒有回傳值。這是寫入要求，不是TRUE/FALSE或伺服器完成確認；伺服器可能拒絕編輯。

SUB Main()
    # 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

    ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food")
END SUB

SUB ResetNotebook(title, author, firstPage)
    UO.BookClearText()
    UO.BookSetHeader(title, author)
    UO.BookSetPageText(1, firstPage)
END SUB
```

**參數與執行說明:**

- 範例假定目標書已開啟、必要頁面已收到，且寫入時可編輯。1、2、3是頁碼，請確認存在。名稱與文字僅供示例。

[Русский](API-UO-BookClearText) · [English](API-UO-BookClearText-en) · [Українська](API-UO-BookClearText-uk) · [Deutsch](API-UO-BookClearText-de) · [Français](API-UO-BookClearText-fr) · [Italiano](API-UO-BookClearText-it) · [Español](API-UO-BookClearText-es) · [繁體中文](API-UO-BookClearText-zh-tw) · [日本語](API-UO-BookClearText-ja) · [한국어](API-UO-BookClearText-ko)
