# UO.GetGumpSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過伺服器 Gump 索引讀取視窗實例/擁有者的 serial。

## 完整語法

```text
UO.GetGumpSerial(GumpIndex:Any) -> Integer
```

## 參數

- `GumpIndex` — 必填 Integer 是活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；請先檢查 GetGumpID/GetGumpSerial，然後再繼續。

## 傳回值

Integer - 視窗實例/擁有者的 32 位元 serial。 0 是無效索引（serial=0 也可能存在於視窗本身）。當最高位元被置位時，Integer 為負數：使用 Hex(value) 進行顯示。這不是項目的 type 或索引。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 對於配對 serial/GumpID，使用一個 GetGumpInfo：欄位 info[0] 和 info[1]。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

透過伺服器 Gump 索引讀取視窗實例/擁有者的 serial。此階段稱為`GetGumpSerial`。與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。對於匹配的 serial/GumpID 對，請使用一個 GetGumpInfo：字段 info[0] 和 info[1]。

```csharp
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetGumpSerial

`GetGumpSerial` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpSerial`.

外部指令的結果：視窗實例/擁有者的 Integer - 32 位元 serial。 0 是無效索引（serial=0 也可能存在於視窗本身）。當最高位元被置位時，Integer 為負數：使用 Hex(value) 進行顯示。這不是項目的 type 或索引。


## 範例

### 顯示 ID 至 hex

```vb
# 顯示 ID 至 hex
#
# 透過伺服器 Gump 索引讀取視窗實例/擁有者的 serial。
#
# Integer - 視窗實例/擁有者的 32 位元 serial。 0 是無效索引（serial=0 也可能存在於視窗本身）。當最高位元被置位時，Integer 為負數：使用
# Hex(value) 進行顯示。這不是項目的 type 或索引。

SUB Main()
    # 0 是伺服器清單的第一個索引。 Hex 儲存負 Integer 的位元表示。

    # 0 是伺服器清單的第一個索引。 Hex 儲存負 Integer 的位元表示。
    VAR value = UO.GetGumpSerial(0)
    UO.Print(Hex(value))
END SUB
```

**參數與執行說明:**

- 0 是伺服器清單的第一個索引。 Hex 儲存負 Integer 的位元表示。

### 從快照中讀取字段

```vb
# 從快照中讀取字段
#
# 透過伺服器 Gump 索引讀取視窗實例/擁有者的 serial。
#
# Integer - 視窗實例/擁有者的 32 位元 serial。 0 是無效索引（serial=0 也可能存在於視窗本身）。當最高位元被置位時，Integer 為負數：使用
# Hex(value) 進行顯示。這不是項目的 type 或索引。

SUB Main()
    # [0]欄位包含視窗實例/擁有者的serial；快照同時包含 ID 和視窗元素。

    # [0]欄位包含視窗實例/擁有者的serial；快照同時包含 ID 和視窗元素。
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[0]
        UO.Print(Hex(value))
    END IF
END SUB
```

**參數與執行說明:**

- [0]欄位包含視窗實例/擁有者的serial；快照同時包含 ID 和視窗元素。

### 檢查清單邊界

```vb
# 檢查清單邊界
#
# 透過伺服器 Gump 索引讀取視窗實例/擁有者的 serial。
#
# Integer - 視窗實例/擁有者的 32 位元 serial。 0 是無效索引（serial=0 也可能存在於視窗本身）。當最高位元被置位時，Integer 為負數：使用
# Hex(value) 進行顯示。這不是項目的 type 或索引。

SUB Main()
    # 對於不可變列表，count 位於最後一個索引之後，因此 missing=0。最後一個有效索引是 count-1。

    # 對於不可變列表，count 位於最後一個索引之後，因此 missing=0。最後一個有效索引是 count-1。
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpSerial(count)
    UO.Print(Hex(missing))
END SUB
```

**參數與執行說明:**

- 對於不可變列表，count 位於最後一個索引之後，因此 missing=0。最後一個有效索引是 count-1。

---

[ru](API-UO-GetGumpSerial) · [en](API-UO-GetGumpSerial-en) · [uk](API-UO-GetGumpSerial-uk) · [de](API-UO-GetGumpSerial-de) · [fr](API-UO-GetGumpSerial-fr) · [it](API-UO-GetGumpSerial-it) · [es](API-UO-GetGumpSerial-es) · [zh-tw](API-UO-GetGumpSerial-zh-tw) · [ja](API-UO-GetGumpSerial-ja) · [ko](API-UO-GetGumpSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
