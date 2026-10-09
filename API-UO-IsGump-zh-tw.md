# UO.IsGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查是否至少有一台活動伺服器 Gump。

## 完整語法

```text
UO.IsGump() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer — 1，若清單不為空；若為空，則為 0。這是可用性的標誌，而不是視窗的數量。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

檢查是否至少有一台活動伺服器 Gump。

報名表：
```text
UO.IsGump() -> Integer
```

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpCount`.

Integer — 1，若清單不為空；若為空，則為 0。這是可用性的標誌，而不是視窗的數量。


## 範例

### 有條件閱讀

```vb
# 有條件閱讀
#
# 檢查是否至少有一台活動伺服器 Gump。
#
# Integer — 1，若清單不為空；若為空，則為 0。這是可用性的標誌，而不是視窗的數量。

SUB Main()
    # 沒有爭論。 GetGumpInfo(0) 讀取第一個元素，如果視窗可能傳回空數組
    # 已經關閉了。

    IF UO.IsGump() THEN
        VAR info = UO.GetGumpInfo(0)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**參數與執行說明:**

- 沒有爭論。 GetGumpInfo(0) 讀取第一個元素，如果視窗已關閉，則可能傳回空數組。

### 區分數量和可用性

```vb
# 區分數量和可用性
#
# 檢查是否至少有一台活動伺服器 Gump。
#
# Integer — 1，若清單不為空；若為空，則為 0。這是可用性的標誌，而不是視窗的數量。

SUB Main()
    # 具有三個穩定視窗present=1，count=3。

    VAR present = UO.IsGump()
    VAR count = UO.GetGumpsCount()
    UO.Print(STR(present) + '/' + STR(count))
END SUB
```

**參數與執行說明:**

- 具有三個穩定視窗present=1，count=3。

### 有限等待

```vb
# 有限等待
#
# 檢查是否至少有一台活動伺服器 Gump。
#
# Integer — 1，若清單不為空；若為空，則為 0。這是可用性的標誌，而不是視窗的數量。

SUB Main()
    # 等待時間不超過約 3000 毫秒，每隔 50 毫秒檢查一次。最終present顯示
    # 等待後的狀態。

    VAR started = Now()
    WHILE UO.IsGump() = 0 AND Now() - started < 3000
        WAIT(50)
    WEND
    VAR present = UO.IsGump()
END SUB
```

**參數與執行說明:**

- 等待時間不超過約 3000 毫秒，每隔 50 毫秒檢查一次。最終present顯示等待後的狀態。

---

[ru](API-UO-IsGump) · [en](API-UO-IsGump-en) · [uk](API-UO-IsGump-uk) · [de](API-UO-IsGump-de) · [fr](API-UO-IsGump-fr) · [it](API-UO-IsGump-it) · [es](API-UO-IsGump-es) · [zh-tw](API-UO-IsGump-zh-tw) · [ja](API-UO-IsGump-ja) · [ko](API-UO-IsGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
