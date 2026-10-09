# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將整個指定的物品/堆疊轉移到角色目前位置的地面上。

## 完整語法

```text
UO.DropHere(object:Any) -> Integer
```

## 參數

- `object` — Serial 特定項目/字元：數字， hex/十進位字串， self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.

## 傳回值

Integer 1 — 轉帳請求被客戶端接受； 0 - 未完成。這不是 serial 或伺服器確認。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 已使用一個參數註冊了一個表單。對於堆疊的一部分，請使用 Drop(item,count) 或 MoveItem。
- X/Y/Z 取自通話期間的角色。無需事先 DragItem。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

將整個指定的物品/堆疊轉移到角色目前位置的地面上。已使用一個參數註冊了一個表單。對於堆疊的一部分，請使用 Drop(item,count) 或 MoveItem。 X/Y/Z 取自通話期間的角色。無需事先 DragItem。

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

外部指令的結果：Integer 1－轉帳請求被客戶端接受；0 - 未完成。這不是 serial 或伺服器確認。


## 範例

### 丟出已知物品

```vb
# 丟出已知物品
#
# 將整個指定的物品/堆疊轉移到角色目前位置的地面上。
#
# Integer 1 — 轉帳請求被客戶端接受； 0 - 未完成。這不是 serial 或伺服器確認。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # object - serial，替換為真實的。
    # 整個堆疊都傳送給字元。

    # object - serial，替換為真實的。
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**參數與執行說明:**

- object - serial，替換為真實的。
- 整個堆疊都傳送給字元。

### 使用已儲存的名稱

```vb
# 使用已儲存的名稱
#
# 將整個指定的物品/堆疊轉移到角色目前位置的地面上。
#
# Integer 1 — 轉帳請求被客戶端接受； 0 - 未完成。這不是 serial 或伺服器確認。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # loot 透過 AddObject 指定。
    # Exists 檢查可用性，而不是伺服器遷移權限。

    # loot 透過 AddObject 指定。
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**參數與執行說明:**

- loot 透過 AddObject 指定。
- Exists 檢查可用性，而不是伺服器遷移權限。

### 處理客戶拒絕

```vb
# 處理客戶拒絕
#
# 將整個指定的物品/堆疊轉移到角色目前位置的地面上。
#
# Integer 1 — 轉帳請求被客戶端接受； 0 - 未完成。這不是 serial 或伺服器確認。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # ok — Integer 1/0.
    # 若要確認伺服器結果，請分別檢查項目的位置和容器。

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**參數與執行說明:**

- ok — Integer 1/0.
- 若要確認伺服器結果，請分別檢查項目的位置和容器。

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
