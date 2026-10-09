# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取最後儲存的 tile 目標。

## 完整語法

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## 參數

- `index` — 選配 Integer 0..3：0=graphic、1=X、2=Y、3=Z。超出範圍 - 0。如果沒有索引，則傳回整個記錄的行。

## 傳回值

不含參數 String "graphic X Y Z" 帶十進位字段；與 index - Integer 的一場。缺失/短的條目以零填充。

## 行為

- NormalizeLastTile 將缺少的欄位補全為四個。此行不包含 map/hue/serial。值 0 可以表示真實的 graphic/座標或無欄位。
- 此指令僅讀取已儲存的tile目標；不建立 target 也不選擇新儲存格。 WaitTargetTile("lasttile") 使用單獨的記錄可用性檢查。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. LastTile

讀取最後儲存的 tile 目標。

NormalizeLastTile 將缺少的欄位補全為四個。此行不包含 map/hue/serial。值 0 可以表示真實的 graphic/座標或無欄位。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile 將缺少的欄位補全為四個。此行不包含 map/hue/serial。值 0 可以表示真實的 graphic/座標或無欄位。

此指令僅讀取已儲存的tile目標；不建立 target 也不選擇新儲存格。 WaitTargetTile("lasttile") 使用單獨的記錄可用性檢查。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `NormalizeLastTile`.

#### 3. LastTile

此指令僅讀取已儲存的tile目標；不建立 target 也不選擇新儲存格。 WaitTargetTile("lasttile") 使用單獨的記錄可用性檢查。

不含參數 String "graphic X Y Z" 帶十進位字段；與 index - Integer 的一場。缺失/短的條目以零填充。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `LastTile`.

此指令僅讀取已儲存的tile目標；不建立 target 也不選擇新儲存格。 WaitTargetTile("lasttile") 使用單獨的記錄可用性檢查。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取最後儲存的 tile 目標。
#
# 不含參數 String "graphic X Y Z" 帶十進位字段；與 index - Integer 的一場。
# 缺失/短的條目以零填充。

Sub Main()
    # 讀取最後儲存的 tile 目標。

    # 讀取最後儲存的 tile 目標。
    UO.Print(UO.LastTile())
End Sub
```

**參數與執行說明:**

- 讀取最後儲存的 tile 目標。

### 顯式選項

```vb
# 顯式選項
#
# 讀取最後儲存的 tile 目標。
#
# 不含參數 String "graphic X Y Z" 帶十進位字段；與 index - Integer 的一場。
# 缺失/短的條目以零填充。

Sub Main()
    # NormalizeLastTile 將缺少的欄位補全為四個。此行不包含 map/hue/serial。
    # 值 0 可以表示真實的 graphic/座標或無欄位。

    # NormalizeLastTile 將缺少的欄位補全為四個。此行不包含 map/hue/serial。值 0 可以表示真實的 graphic/座標或無欄位。
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**參數與執行說明:**

- NormalizeLastTile 將缺少的欄位補全為四個。此行不包含 map/hue/serial。值 0 可以表示真實的 graphic/座標或無欄位。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取最後儲存的 tile 目標。
#
# 不含參數 String "graphic X Y Z" 帶十進位字段；與 index - Integer 的一場。
# 缺失/短的條目以零填充。

Sub Main()
    # 此指令僅讀取已儲存的tile目標；不建立 target 也不選擇新儲存格。
    # WaitTargetTile("lasttile") 使用單獨的記錄可用性檢查。

    # 此指令僅讀取已儲存的tile目標；不建立 target 也不選擇新儲存格。 WaitTargetTile("lasttile") 使用單獨的記錄可用性檢查。
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**參數與執行說明:**

- 此指令僅讀取已儲存的tile目標；不建立 target 也不選擇新儲存格。 WaitTargetTile("lasttile") 使用單獨的記錄可用性檢查。

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
