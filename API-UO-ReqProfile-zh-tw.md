# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

列印眾所周知的 profile 字元文字。

## 完整語法

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## 參數

- `mobile` — 可選 serial/別名。無參數 - "lasttarget"。這不是本地 ClassicUO 設定設定檔。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫 GetProfile，然後呼叫 SystemMessage。 Bridge.GetProfile 傳送 RequestProfile，然後檢查 CharacterPanels.Profile.CurrentText 長達 3 秒，並暫停 25 ms。已經存在的文字可以立即返回；對於 timeout，它會顯示一條訊息並給出一個空行。此命令列印文字但不返回它。
- 對於值 String，請使用 UO.GetProfile。文字的存在並不能證明成功重命名或角色狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

列印眾所周知的 profile 字元文字。

ExecuteLegacyManualAlias 呼叫 GetProfile，然後呼叫 SystemMessage。 Bridge.GetProfile 傳送 RequestProfile，然後檢查 CharacterPanels.Profile.CurrentText 長達 3 秒，並暫停 25 ms。已經存在的文字可以立即返回；對於 timeout，它會顯示一條訊息並給出一個空行。此命令列印文字但不返回它。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias 呼叫 GetProfile，然後呼叫 SystemMessage。 Bridge.GetProfile 傳送 RequestProfile，然後檢查 CharacterPanels.Profile.CurrentText 長達 3 秒，並暫停 25 ms。已經存在的文字可以立即返回；對於 timeout，它會顯示一條訊息並給出一個空行。此命令列印文字但不返回它。

對於值 String，請使用 UO.GetProfile。文字的存在並不能證明成功重命名或角色狀態。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetProfile`.

#### 3. GetProfile

對於值 String，請使用 UO.GetProfile。文字的存在並不能證明成功重命名或角色狀態。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetProfile`.

對於值 String，請使用 UO.GetProfile。文字的存在並不能證明成功重命名或角色狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 列印眾所周知的 profile 字元文字。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 列印眾所周知的 profile 字元文字。

    # 列印眾所周知的 profile 字元文字。
    UO.ReqProfile()
End Sub
```

**參數與執行說明:**

- 列印眾所周知的 profile 字元文字。

### 顯式選項

```vb
# 顯式選項
#
# 列印眾所周知的 profile 字元文字。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 呼叫 GetProfile，然後呼叫 SystemMessage。 Bridge.GetProfile
    # 發送 RequestProfile，然後最多 3 秒檢查 CharacterPanels.Profile.CurrentText
    # 暫停 25 ms。已經存在的文字可以立即返回；當 timeout 顯示一條訊息並給出
    # 空行。此命令列印文字但不返回它。

    # ExecuteLegacyManualAlias 呼叫 GetProfile，然後呼叫 SystemMessage。 Bridge.GetProfile 傳送 RequestProfile，然後檢查 CharacterPanels.Profile.CurrentText 長達 3 秒，並暫停 25 ms。已經存在的文字可以立即返回；對於 timeout，它會顯示一條訊息並給出一個空行。此命令列印文字但不返回它。
    UO.ReqProfile("self")
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 呼叫 GetProfile，然後呼叫 SystemMessage。 Bridge.GetProfile 傳送 RequestProfile，然後檢查 CharacterPanels.Profile.CurrentText 長達 3 秒，並暫停 25 ms。已經存在的文字可以立即返回；對於 timeout，它會顯示一條訊息並給出一個空行。此命令列印文字但不返回它。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 列印眾所周知的 profile 字元文字。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 對於值 String，請使用 UO.GetProfile。文本的存在不是證據
    # 成功重命名或角色狀態。

    # 對於值 String，請使用 UO.GetProfile。文字的存在並不能證明成功重命名或角色狀態。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**參數與執行說明:**

- 對於值 String，請使用 UO.GetProfile。文字的存在並不能證明成功重命名或角色狀態。

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
