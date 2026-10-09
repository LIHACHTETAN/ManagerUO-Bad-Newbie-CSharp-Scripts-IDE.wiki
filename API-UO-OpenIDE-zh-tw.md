# UO.OpenIDE

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

開啟圖形編輯器 Basic IDE。

## 完整語法

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```

## 參數

- `filePath` — 可選路徑。空白/空白－開啟編輯器而不選擇檔案；相對值從 _manager.AutoloadPath 解析，絕對值被保留。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.OpenIDE 準備 requested path，然後 Invoke 呼叫 YokoScriptEditorGump.Open(_world,requested)。文件中的腳本不是由 OpenIDE 指令執行。
- 該編輯器是一個圖形窗口，而不是外部應用程式 Launch。讀取/顯示檔案取決於路徑和編輯器邏輯的存在。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. OpenIDE

開啟圖形編輯器 Basic IDE。

Bridge.OpenIDE 準備 requested path，然後 Invoke 呼叫 YokoScriptEditorGump.Open(_world,requested)。文件中的腳本不是由 OpenIDE 指令執行。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `OpenIDE`.

#### 2. OpenIDE

Bridge.OpenIDE 準備 requested path，然後 Invoke 呼叫 YokoScriptEditorGump.Open(_world,requested)。文件中的腳本不是由 OpenIDE 指令執行。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `OpenIDE`.

該編輯器是一個圖形窗口，而不是外部應用程式 Launch。讀取/顯示檔案取決於路徑和編輯器邏輯的存在。


## 範例

### 直接來電

```vb
# 直接來電
#
# 開啟圖形編輯器 Basic IDE。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 開啟圖形編輯器 Basic IDE。

    # 開啟圖形編輯器 Basic IDE。
    UO.OpenIDE()
End Sub
```

**參數與執行說明:**

- 開啟圖形編輯器 Basic IDE。

### 顯式選項

```vb
# 顯式選項
#
# 開啟圖形編輯器 Basic IDE。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.OpenIDE準備requested path，然後Invoke調用
    # YokoScriptEditorGump.Open（_world，requested）。文件中的腳本不是由 OpenIDE 指令執行。

    # Bridge.OpenIDE 準備 requested path，然後 Invoke 呼叫 YokoScriptEditorGump.Open(_world,requested)。文件中的腳本不是由 OpenIDE 指令執行。
    UO.OpenIDE("Example.bas")
End Sub
```

**參數與執行說明:**

- Bridge.OpenIDE 準備 requested path，然後 Invoke 呼叫 YokoScriptEditorGump.Open(_world,requested)。文件中的腳本不是由 OpenIDE 指令執行。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 開啟圖形編輯器 Basic IDE。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 該編輯器是一個圖形窗口，而不是外部應用程式 Launch。讀取/顯示檔案取決於
    # 路徑和編輯器邏輯的存在。

    # 該編輯器是一個圖形窗口，而不是外部應用程式 Launch。讀取/顯示檔案取決於路徑和編輯器邏輯的存在。
    Dim path = "C:\UO Scripts\Example.bas"
    UO.OpenIDE(path)
End Sub
```

**參數與執行說明:**

- 該編輯器是一個圖形窗口，而不是外部應用程式 Launch。讀取/顯示檔案取決於路徑和編輯器邏輯的存在。

---

[ru](API-UO-OpenIDE) · [en](API-UO-OpenIDE-en) · [uk](API-UO-OpenIDE-uk) · [de](API-UO-OpenIDE-de) · [fr](API-UO-OpenIDE-fr) · [it](API-UO-OpenIDE-it) · [es](API-UO-OpenIDE-es) · [zh-tw](API-UO-OpenIDE-zh-tw) · [ja](API-UO-OpenIDE-ja) · [ko](API-UO-OpenIDE-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
