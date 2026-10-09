# UO.GetLocked

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查mobile的麻痺狀態。

## 完整語法

```text
UO.GetLocked(id:Any) -> Integer
```

## 參數

- `id` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。參數是必需的；為自己傳遞 self.
- `ObjID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。參數是必需的；為自己傳遞 self.
- `MobID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。參數是必需的；為自己傳遞 self.

## 傳回值

Integer 1 - 載入的mobile具有IsParalyzed屬性。 Integer 0 - 屬性遺失，物件不是 mobile、未知或已刪除。儘管名稱為 Locked，但它不是胸鎖、被固定的物體或任何無法移動的原因。讀取的標誌與 Paralyzed 中的標誌相同。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。
- 儘管名稱為 Locked，但它不是胸鎖、被固定的物體或任何無法移動的原因。讀取與 Paralyzed 相同的標誌。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetLocked

檢查 mobile 麻痺。此階段稱為`GetLocked`。讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。儘管名稱為 Locked，但它不是胸鎖、被固定的物體或任何無法移動的原因。讀取與 Paralyzed 相同的標誌。

```csharp
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetLocked`.

#### 2. GetLocked

`GetLocked` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLocked`.

外部指令的結果：Integer 1 - 載入的 mobile 具有 IsParalyzed 屬性。 Integer 0 - 屬性遺失，物件不是 mobile、未知或已刪除。儘管名稱為 Locked，但它不是胸鎖、被固定的物體或任何無法移動的原因。讀取的標誌與 Paralyzed 中的標誌相同。


## 範例

### 檢查一下自己的狀況

```vb
# 檢查一下自己的狀況
#
# 檢查mobile的麻痺狀態。
#
# Integer 1 - 載入的mobile具有IsParalyzed屬性。 Integer 0 - 屬性遺失，物件不是 mobile、未知或已刪除。儘管名稱為
# Locked，但它不是胸鎖、被固定的物體或任何無法移動的原因。讀取的標誌與 Paralyzed 中的標誌相同。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # self 論證顯然選擇了它的特徵。 state - 僅 1/0。
    # 儘管名稱為 Locked，但它不是胸鎖、被固定的物體或任何無法移動的原因。讀取與 Paralyzed 相同的標誌。

    # self 論證顯然選擇了它的特徵。 state - 僅 1/0。
    VAR state = UO.GetLocked('self')
    VAR paralyzed = UO.Paralyzed()
    UO.Print('GetLocked: ' + STR(state))
    UO.Print('Paralyzed: ' + STR(paralyzed))
END SUB
```

**參數與執行說明:**

- self 論證顯然選擇了它的特徵。 state - 僅 1/0。
- 儘管名稱為 Locked，但它不是胸鎖、被固定的物體或任何無法移動的原因。讀取與 Paralyzed 相同的標誌。

### 檢查選定的mobile

```vb
# 檢查選定的mobile
#
# 檢查mobile的麻痺狀態。
#
# Integer 1 - 載入的mobile具有IsParalyzed屬性。 Integer 0 - 屬性遺失，物件不是 mobile、未知或已刪除。儘管名稱為
# Locked，但它不是胸鎖、被固定的物體或任何無法移動的原因。讀取的標誌與 Paralyzed 中的標誌相同。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # IsNpc 排除項目和未知物體。 target 儲存一個 serial，而不是指向不斷變化的 lasttarget 的即時連結。
    # 結果引用欄位 IsParalyzed。僅在客戶端收到適當的狀態後才會更新資料。

    # IsNpc 排除項目和未知物體。 target 儲存一個 serial，而不是指向不斷變化的 lasttarget 的即時連結。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetLocked(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**參數與執行說明:**

- IsNpc 排除項目和未知物體。 target 儲存一個 serial，而不是指向不斷變化的 lasttarget 的即時連結。
- 結果引用欄位 IsParalyzed。僅在客戶端收到適當的狀態後才會更新資料。

### 比較暫停前後的狀態

```vb
# 比較暫停前後的狀態
#
# 檢查mobile的麻痺狀態。
#
# Integer 1 - 載入的mobile具有IsParalyzed屬性。 Integer 0 - 屬性遺失，物件不是 mobile、未知或已刪除。儘管名稱為
# Locked，但它不是胸鎖、被固定的物體或任何無法移動的原因。讀取的標誌與 Paralyzed 中的標誌相同。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # WAIT(500) — 暫停（以毫秒為單位）。之後，單獨檢查mobile是否仍然存在。
    # 比較兩張照片。可能會錯過中間的更改，並且這不是對伺服器事件的連續訂閱。

    # WAIT(500) — 暫停（以毫秒為單位）。之後，單獨檢查mobile是否仍然存在。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.GetLocked(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetLocked(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- WAIT(500) — 暫停（以毫秒為單位）。之後，單獨檢查mobile是否仍然存在。
- 比較兩張照片。可能會錯過中間的更改，並且這不是對伺服器事件的連續訂閱。

---

[ru](API-UO-GetLocked) · [en](API-UO-GetLocked-en) · [uk](API-UO-GetLocked-uk) · [de](API-UO-GetLocked-de) · [fr](API-UO-GetLocked-fr) · [it](API-UO-GetLocked-it) · [es](API-UO-GetLocked-es) · [zh-tw](API-UO-GetLocked-zh-tw) · [ja](API-UO-GetLocked-ja) · [ko](API-UO-GetLocked-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
