# CBool

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將數字轉為條件旗標，例如判斷數量是否非零。

## 完整語法

```text
CBool(value:Any) -> Integer
```

## 參數

- `value` — 必須提供一個 Integer/Decimal 或數字 String。文字使用小數點和可選指數，不受介面語言影響；此處 "0x0EED" 不是數字字串。無效文字、Array、Object、Unit 轉成 0。先以 IsNumeric 檢查輸入。

## 傳回值

轉換後數字非零時傳回 Integer 1，否則 0；負數也傳回 1。True/False 代表 1/0，可用 IF flag、flag = True、flag = 1。文字 "true" 不是 True 常值，結果為 0。NaN/Infinity 得到 1，因此此函式不是數字有效性檢查。

## 行為

- 本機計算，不發封包、不選目標、不執行遊戲動作。BasicDouble 先用固定文化格式解析數字文字。本引擎規則不完全等同 VB.NET。Decimal 儲存 double；CInt/CLng 的中點向遠離零取整。

### 內部函式：從呼叫到結果

本機計算，不發封包、不選目標、不執行遊戲動作。BasicDouble 先用固定文化格式解析數字文字。本引擎規則不完全等同 VB.NET。Decimal 儲存 double；CInt/CLng 的中點向遠離零取整。

#### 1. BasicDouble

必須提供一個 Integer/Decimal 或數字 String。文字使用小數點和可選指數，不受介面語言影響；此處 "0x0EED" 不是數字字串。無效文字、Array、Object、Unit 轉成 0。先以 IsNumeric 檢查輸入。

Decimal / double

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `BasicDouble`.

#### 2. Register

將數字轉為條件旗標，例如判斷數量是否非零。

轉換後數字非零時傳回 Integer 1，否則 0；負數也傳回 1。True/False 代表 1/0，可用 IF flag、flag = True、flag = 1。文字 "true" 不是 True 常值，結果為 0。NaN/Infinity 得到 1，因此此函式不是數字有效性檢查。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `Register`.




## 範例

### CBool — 1

```vb
# CBool — 1
#
# 將數字轉為條件旗標，例如判斷數量是否非零。
#
# 轉換後數字非零時傳回 Integer 1，否則 0；負數也傳回 1。True/False 代表 1/0，可用 IF flag、flag = True、flag = 1。文字 "true"
# 不是 True 常值，結果為 0。NaN/Infinity 得到 1，因此此函式不是數字有效性檢查。

SUB Main()
    # 轉換後數字非零時傳回 Integer 1，否則 0；負數也傳回 1。True/False 代表 1/0，可用 IF flag、flag = True、flag = 1。文字 "true"
    # 不是 True 常值，結果為 0。NaN/Infinity 得到 1，因此此函式不是數字有效性檢查。

    RETURN CBool(-5)
END SUB
```

**參數與執行說明:**

- 轉換後數字非零時傳回 Integer 1，否則 0；負數也傳回 1。True/False 代表 1/0，可用 IF flag、flag = True、flag = 1。文字 "true" 不是 True 常值，結果為 0。NaN/Infinity 得到 1，因此此函式不是數字有效性檢查。

### CBool — 2

```vb
# CBool — 2
#
# 將數字轉為條件旗標，例如判斷數量是否非零。
#
# 轉換後數字非零時傳回 Integer 1，否則 0；負數也傳回 1。True/False 代表 1/0，可用 IF flag、flag = True、flag = 1。文字 "true"
# 不是 True 常值，結果為 0。NaN/Infinity 得到 1，因此此函式不是數字有效性檢查。

SUB Main()
    # String "true" 不是數字，所以 CBool 傳回 0。請傳入不加引號的 True（1）或數值比較結果。

    RETURN CBool("true")
END SUB
```

**參數與執行說明:**

- String "true" 不是數字，所以 CBool 傳回 0。請傳入不加引號的 True（1）或數值比較結果。

### CBool — 3

```vb
# CBool — 3
#
# 將數字轉為條件旗標，例如判斷數量是否非零。
#
# 轉換後數字非零時傳回 Integer 1，否則 0；負數也傳回 1。True/False 代表 1/0，可用 IF flag、flag = True、flag = 1。文字 "true"
# 不是 True 常值，結果為 0。NaN/Infinity 得到 1，因此此函式不是數字有效性檢查。

SUB Main()
    # NeedRefill 的 current=2、minimum=5。current < minimum 成立，CBool 傳回 1。Main 與 True 比較並傳回
    # 1。可換成已取得的實際數量；函式本身不讀取或搬動物品。

    IF NeedRefill(2,5) = True THEN
        RETURN 1
    END IF
    RETURN 0
END SUB

SUB NeedRefill(current,minimum)
    RETURN CBool(current < minimum)
END SUB
```

**參數與執行說明:**

- NeedRefill 的 current=2、minimum=5。current < minimum 成立，CBool 傳回 1。Main 與 True 比較並傳回 1。可換成已取得的實際數量；函式本身不讀取或搬動物品。

[Русский](API-CBool) · [English](API-CBool-en) · [Українська](API-CBool-uk) · [Français](API-CBool-fr) · [Deutsch](API-CBool-de) · [Italiano](API-CBool-it) · [Español](API-CBool-es) · [繁體中文](API-CBool-zh-tw) · [日本語](API-CBool-ja) · [한국어](API-CBool-ko)
