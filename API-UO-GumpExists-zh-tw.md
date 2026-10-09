# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用一個選擇器或精確的一對 serial/GumpID 檢查伺服器口令是否存在。

## 完整語法

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## 參數

- `id` — 單一參數形式：數字 serial、GumpID 或帶有 0 的索引。 -1這裡沒有選擇最後一個gump。
- `firstId` — 二參數形式：數字 32-少量 serial，包括負數 Integer 與最高有效位。
- `secondId` — 二參數形式：精確的 32 位元 GumpID。 0 是確切的數字，而不是 wildcard。只有 -1 切換回單參數檢查 firstId，如 serial/GumpID/index。

## 傳回值

Integer — 1，如果對應的視窗現在存在；否則為 0。不傳回索引、serial 或匹配數。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 該檢查不選擇視窗也不保留它。 ID對作為整體進行檢查；ID 具有最高有效位元不會停用濾波器。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. GumpExists

使用一個選擇器或精確的一對 serial/GumpID 檢查伺服器口令是否存在。

報名表：
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GumpExists`.

#### 2. GumpExists

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

該檢查不選擇視窗也不保留它。 ID 對作為整體進行檢查；ID 具有最高有效位元不會停用濾波器。

測試片段C#：
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GumpExists`.

#### 3. GumpExists

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

該檢查不選擇視窗也不保留它。 ID 對作為整體進行檢查；ID 具有最高有效位元不會停用濾波器。

測試片段C#：
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GumpExists`.

Integer — 1，如果對應的視窗現在存在；否則為 0。不傳回索引、serial 或匹配數。


## 範例

### 查知已知ID

```vb
# 查知已知ID
#
# 使用一個選擇器或精確的一對 serial/GumpID 檢查伺服器口令是否存在。
#
# Integer — 1，如果對應的視窗現在存在；否則為 0。不返回索引
# serial 或匹配數。

SUB Main()
    # 0x87654321 - 所需的 GumpID 或 serial。一種說法不區分這些 ID 空間。

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**參數與執行說明:**

- 0x87654321 - 所需的 GumpID 或 serial。一種說法不區分這些 ID 空間。

### 檢查確切的配對

```vb
# 檢查確切的配對
#
# 使用一個選擇器或精確的一對 serial/GumpID 檢查伺服器口令是否存在。
#
# Integer — 1，如果對應的視窗現在存在；否則為 0。不返回索引
# serial 或匹配數。

SUB Main()
    # 第一個數字是 serial，第二個數字是 GumpID。在有符號的 Integer 中兩者都是負數，但比較
    # 儲存所有 32 位元。

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**參數與執行說明:**

- 第一個數字是 serial，第二個數字是 GumpID。兩者在帶符號的 Integer 中都是負數，但比較保留了所有 32 位元。

### 檢查已儲存的 ID

```vb
# 檢查已儲存的 ID
#
# 使用一個選擇器或精確的一對 serial/GumpID 檢查伺服器口令是否存在。
#
# Integer — 1，如果對應的視窗現在存在；否則為 0。不返回索引
# serial 或匹配數。

SUB Main()
    # info[0]/info[1]屬於相同影像。 exists=1 表示該配對現已上市；再次
    # 具有相同對的開啟的視窗與前一個沒有什麼不同。

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**參數與執行說明:**

- info[0]/info[1]屬於相同影像。 exists=1 表示該配對現已上市；重新開啟具有相同對的視窗與先前的視窗沒有什麼不同。

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
