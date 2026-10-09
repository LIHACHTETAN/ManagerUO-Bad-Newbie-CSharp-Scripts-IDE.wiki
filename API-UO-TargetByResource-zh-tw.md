# UO.TargetByResource

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在 graphic 中搜尋項目，準備給定目標並使用找到的項目。

## 完整語法

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```

## 參數

- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `Resource` — Graphic/type 項進行搜索，ResolveType 允許；這不是 Pascal API 中的字段號 resource。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 在此實作中，FindType(ResolveType(Resource)、-1、0、-1、true) 搜尋項目。若 found != 0，則先 bridge.WaitTargetObject(ObjID)，再 bridge.UseObject(found)。
- 未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的 resource-target-塑膠袋; scope=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 傳送的 bridge，但是這個線程 scope0 自己用的 RootContainer.

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

在 graphic 中搜尋項目，準備給定目標並使用找到的項目。

在此實作中，FindType(ResolveType(Resource)、-1、0、-1、true) 搜尋項目。若 found != 0，則先 bridge.WaitTargetObject(ObjID)，再 bridge.UseObject(found)。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. FindType

在此實作中，FindType(ResolveType(Resource)、-1、0、-1、true) 搜尋項目。若 found != 0，則先 bridge.WaitTargetObject(ObjID)，再 bridge.UseObject(found)。

未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的 resource-target-塑膠袋; scope=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 傳送的 bridge，但是這個線程 scope0 自己用的 RootContainer.

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `FindType`.

#### 3. WaitTargetObject

未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的 resource-target-塑膠袋; scope=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 傳送的 bridge，但是這個線程 scope0 自己用的 RootContainer.

未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的 resource-target-塑膠袋; scope=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 傳送的 bridge，但是這個線程 scope0 自己用的 RootContainer.

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

#### 4. UseObject

未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的 resource-target-塑膠袋; scope=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 傳送的 bridge，但是這個線程 scope0 自己用的 RootContainer.

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseObject`.

未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的 resource-target-塑膠袋; scope=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 傳送的 bridge，但是這個線程 scope0 自己用的 RootContainer.


## 範例

### 直接來電

```vb
# 直接來電
#
# 在 graphic 中搜尋項目，準備給定目標並使用找到的項目。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在 graphic 中搜尋項目，準備給定目標並使用找到的項目。

    # 在 graphic 中搜尋項目，準備給定目標並使用找到的項目。
    UO.TargetByResource("self", "0x0E21")
End Sub
```

**參數與執行說明:**

- 在 graphic 中搜尋項目，準備給定目標並使用找到的項目。

### 顯式選項

```vb
# 顯式選項
#
# 在 graphic 中搜尋項目，準備給定目標並使用找到的項目。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在此實作中，FindType(ResolveType(Resource)、-1、0、-1、true)搜尋項目。如果found !=
    # 0，先bridge.WaitTargetObject(ObjID)，再bridge.UseObject(found)。

    # 在此實作中，FindType(ResolveType(Resource)、-1、0、-1、true) 搜尋項目。若 found != 0，則先 bridge.WaitTargetObject(ObjID)，再 bridge.UseObject(found)。
    If UO.Exists("lasttarget") Then
        UO.TargetByResource("lasttarget", "0x0E21")
    End If
End Sub
```

**參數與執行說明:**

- 在此實作中，FindType(ResolveType(Resource)、-1、0、-1、true) 搜尋項目。若 found != 0，則先 bridge.WaitTargetObject(ObjID)，再 bridge.UseObject(found)。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 在 graphic 中搜尋項目，準備給定目標並使用找到的項目。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的
    # resource-target-封裝；scope=0 選擇 RootContainer=Player.Serial 的項目，包括
    # 庫存內容/設備；recursive=true是由bridge傳輸的，但這個分支是scope0本身
    # 使用RootContainer。

    # 未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的 resource-target-塑膠袋; scope=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 傳送的 bridge，但是這個線程 scope0 自己用的 RootContainer.
    UO.TargetByResource("self", "0x0E21")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**參數與執行說明:**

- 未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的 resource-target-塑膠袋; scope=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 傳送的 bridge，但是這個線程 scope0 自己用的 RootContainer.

---

[ru](API-UO-TargetByResource) · [en](API-UO-TargetByResource-en) · [uk](API-UO-TargetByResource-uk) · [de](API-UO-TargetByResource-de) · [fr](API-UO-TargetByResource-fr) · [it](API-UO-TargetByResource-it) · [es](API-UO-TargetByResource-es) · [zh-tw](API-UO-TargetByResource-zh-tw) · [ja](API-UO-TargetByResource-ja) · [ko](API-UO-TargetByResource-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
