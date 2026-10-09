# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

始終拒絕從腳本關閉 Windows 的嘗試。

## 完整語法

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## 參數

- `state` — Legacy 參數儲存在簽章中，但未使用：任何呼叫都會被阻止。

## 傳回值

無正常結果：NativeSubrutineException，帶有訊息 "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## 行為

- ExecuteLegacyManualAlias 立即拋出異常。不執行任何關閉、重新啟動或啟動外部程序的操作。
- 所有三個範例都故意顯示禁止的呼叫並在運行時失敗。它們不能作為成功關閉的條件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

始終拒絕從腳本關閉 Windows 的嘗試。

無正常結果：NativeSubrutineException，帶有訊息 "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

所有三個範例都故意顯示禁止的呼叫並在運行時失敗。它們不能作為成功關閉的條件。


## 範例

### 直接來電

```vb
# 直接來電
#
# 始終拒絕從腳本關閉 Windows 的嘗試。
#
# 沒有正常結果：NativeSubrutineException，帶有訊息“shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # 始終拒絕從腳本關閉 Windows 的嘗試。

    # 始終拒絕從腳本關閉 Windows 的嘗試。
    UO.ShutdownWindows(0)
End Sub
```

**參數與執行說明:**

- 始終拒絕從腳本關閉 Windows 的嘗試。

### 顯式選項

```vb
# 顯式選項
#
# 始終拒絕從腳本關閉 Windows 的嘗試。
#
# 沒有正常結果：NativeSubrutineException，帶有訊息“shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias 立即拋出異常。不關機、不重開機、不啟動
    # 沒有外部進程正在運行。

    # ExecuteLegacyManualAlias 立即拋出異常。不執行任何關閉、重新啟動或啟動外部程序的操作。
    UO.ShutdownWindows(1)
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 立即拋出異常。不執行任何關閉、重新啟動或啟動外部程序的操作。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 始終拒絕從腳本關閉 Windows 的嘗試。
#
# 沒有正常結果：NativeSubrutineException，帶有訊息“shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # 所有三個範例都故意顯示禁止的呼叫並在運行時失敗。他們的
    # 不能作為成功關閉的條件。

    # 所有三個範例都故意顯示禁止的呼叫並在運行時失敗。它們不能作為成功關閉的條件。
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**參數與執行說明:**

- 所有三個範例都故意顯示禁止的呼叫並在運行時失敗。它們不能作為成功關閉的條件。

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
