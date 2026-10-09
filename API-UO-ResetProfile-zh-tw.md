# UO.ResetProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將活動設定檔重設為預設值。

## 完整語法

```text
UO.ResetProfile() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ResetProfile 呼叫 ProfileManager.ResetCurrentProfileToDefault；如果沒有活動的設定文件，則會顯示錯誤。更改本地設置，因此保存的用戶值可能會遺失。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

將活動設定檔重設為預設值。

ResetProfile 呼叫 ProfileManager.ResetCurrentProfileToDefault；如果沒有活動的設定文件，則會顯示錯誤。更改本地設置，因此保存的用戶值可能會遺失。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. ResetProfile

ResetProfile 呼叫 ProfileManager.ResetCurrentProfileToDefault；如果沒有活動的設定文件，則會顯示錯誤。更改本地設置，因此保存的用戶值可能會遺失。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ResetProfile`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將活動設定檔重設為預設值。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 將活動設定檔重設為預設值。

    # 將活動設定檔重設為預設值。
    UO.ResetProfile()
End Sub
```

**參數與執行說明:**

- 將活動設定檔重設為預設值。

### 顯式選項

```vb
# 顯式選項
#
# 將活動設定檔重設為預設值。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ResetProfile 呼叫 ProfileManager.ResetCurrentProfileToDefault；如果沒有活動的設定文件，
    # 顯示錯誤。更改本地設置，以便保存用戶值
    # 可能會遺失。

    # ResetProfile 呼叫 ProfileManager.ResetCurrentProfileToDefault；如果沒有活動的設定文件，則會顯示錯誤。更改本地設置，因此保存的用戶值可能會遺失。
    UO.Print(UO.ProfileName())
    UO.ResetProfile()
End Sub
```

**參數與執行說明:**

- ResetProfile 呼叫 ProfileManager.ResetCurrentProfileToDefault；如果沒有活動的設定文件，則會顯示錯誤。更改本地設置，因此保存的用戶值可能會遺失。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將活動設定檔重設為預設值。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.ResetProfile()
    UO.SaveConfig()
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-ResetProfile) · [en](API-UO-ResetProfile-en) · [uk](API-UO-ResetProfile-uk) · [de](API-UO-ResetProfile-de) · [fr](API-UO-ResetProfile-fr) · [it](API-UO-ResetProfile-it) · [es](API-UO-ResetProfile-es) · [zh-tw](API-UO-ResetProfile-zh-tw) · [ja](API-UO-ResetProfile-ja) · [ko](API-UO-ResetProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
