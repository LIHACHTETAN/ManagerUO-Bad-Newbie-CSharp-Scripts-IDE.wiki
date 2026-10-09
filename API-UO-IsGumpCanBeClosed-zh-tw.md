# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查是否允許本機右鍵關閉伺服器gump。

## 完整語法

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## 參數

- `GumpIndex` — 必填 Integer 是活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；請先檢查 GetGumpID/GetGumpSerial，然後再繼續。

## 傳回值

Integer — 1，如果視窗存在且 CanCloseWithRightClick 已啟用；否則為0。這不是 Cancel 按鈕關閉或存在的結果。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- NoClose 禁止 CloseSimpleGump；將 ButtonID 傳送到伺服器的能力是一個單獨的操作。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

檢查是否允許本機右鍵關閉伺服器gump。

報名表：
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

NoClose禁止CloseSimpleGump；將 ButtonID 發送到伺服器的能力是單獨的操作。

測試片段C#：
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsGumpCanBeClosed`.

Integer — 1，如果視窗存在且 CanCloseWithRightClick 已啟用；否則為0。這不是 Cancel 按鈕關閉或存在的結果。


## 範例

### 有條件關閉

```vb
# 有條件關閉
#
# 檢查是否允許本機右鍵關閉伺服器gump。
#
# Integer — 1，如果視窗存在且 CanCloseWithRightClick 已啟用；否則為 0。這不是結果
# 關閉並且缺少 Cancel 按鈕。

SUB Main()
    # 0 — 視窗索引。驗證和關閉是不同的挑戰；它們之間的索引可能會發生變化。

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**參數與執行說明:**

- 0 — 視窗索引。驗證和關閉是不同的挑戰；它們之間的索引可能會發生變化。

### 顯示關閉禁令

```vb
# 顯示關閉禁令
#
# 檢查是否允許本機右鍵關閉伺服器gump。
#
# Integer — 1，如果視窗存在且 CanCloseWithRightClick 已啟用；否則為 0。這不是結果
# 關閉並且缺少 Cancel 按鈕。

SUB Main()
    # 對於現有窗口，closable=0 表示禁止關閉，而不是視窗不存在。

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**參數與執行說明:**

- 對於現有窗口，closable=0 表示禁止關閉，而不是視窗不存在。

### 索引無效

```vb
# 索引無效
#
# 檢查是否允許本機右鍵關閉伺服器gump。
#
# Integer — 1，如果視窗存在且 CanCloseWithRightClick 已啟用；否則為 0。這不是結果
# 關閉並且缺少 Cancel 按鈕。

SUB Main()
    # -1 對於該索引命令無效並產生 0；這不是最後一個視窗選擇。

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**參數與執行說明:**

- -1 對於該索引命令無效並產生 0；這不是最後一個視窗選擇。

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
