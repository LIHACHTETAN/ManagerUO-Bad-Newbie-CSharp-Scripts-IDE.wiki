# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

儲存目前設定檔 ClassicUO。

## 完整語法

```text
UO.SaveConfig() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- SaveConfig 透過 Invoke 呼叫 ProfileManager.SaveCurrentProfile。此命令寫入本機設定檔設定；該路徑取自 ProfileManager。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SaveConfig

儲存目前設定檔 ClassicUO。

SaveConfig 透過 Invoke 呼叫 ProfileManager.SaveCurrentProfile。此命令寫入本機設定檔設定；該路徑取自 ProfileManager。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SaveConfig`.

#### 2. SaveConfig

SaveConfig 透過 Invoke 呼叫 ProfileManager.SaveCurrentProfile。此命令寫入本機設定檔設定；該路徑取自 ProfileManager。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SaveConfig`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 儲存目前設定檔 ClassicUO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 儲存目前設定檔 ClassicUO。

    # 儲存目前設定檔 ClassicUO。
    UO.SaveConfig()
End Sub
```

**參數與執行說明:**

- 儲存目前設定檔 ClassicUO。

### 顯式選項

```vb
# 顯式選項
#
# 儲存目前設定檔 ClassicUO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # SaveConfig 透過 Invoke 呼叫 ProfileManager.SaveCurrentProfile。命令寫的是
    # 本機設定檔設定；該路徑取自 ProfileManager。

    # SaveConfig 透過 Invoke 呼叫 ProfileManager.SaveCurrentProfile。此命令寫入本機設定檔設定；該路徑取自 ProfileManager。
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**參數與執行說明:**

- SaveConfig 透過 Invoke 呼叫 ProfileManager.SaveCurrentProfile。此命令寫入本機設定檔設定；該路徑取自 ProfileManager。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 儲存目前設定檔 ClassicUO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
