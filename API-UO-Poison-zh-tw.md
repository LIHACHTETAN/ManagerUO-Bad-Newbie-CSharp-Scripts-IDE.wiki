# UO.Poison

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

如有必要，對給定目標使用技能 Poisoning。

## 完整語法

```text
UO.Poison() -> Unit
UO.Poison(target:Any) -> Unit
```

## 參數

- `target` — 可選的 serial/目標別名。無參數 - 僅 UseSkill("Poisoning")。帶參數 - UseSkillAtTarget("Poisoning", target)。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 註冊的legacy指令不是getter中毒抗性或中毒狀態。此分支呼叫該技能並將其丟棄 1/0。
- 在有目標的形式中，UseSkillAtTarget 檢查 serial 是否為正，在請求技能之前準備目標；如果不接受該技能，則取消 target。不保證目標會被伺服器中毒。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

如有必要，對給定目標使用技能 Poisoning。

註冊的legacy指令不是getter中毒抗性或中毒狀態。此分支呼叫該技能並將其丟棄 1/0。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. UseSkillAtTarget

註冊的legacy指令不是getter中毒抗性或中毒狀態。此分支呼叫該技能並將其丟棄 1/0。

在有目標的形式中，UseSkillAtTarget 檢查 serial 是否為正，在請求技能之前準備目標；如果不接受該技能，則取消 target。不保證目標會被伺服器中毒。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UseSkillAtTarget`.

#### 3. UseSkillCore

在有目標的形式中，UseSkillAtTarget 檢查 serial 是否為正，在請求技能之前準備目標；如果不接受該技能，則取消 target。不保證目標會被伺服器中毒。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UseSkillCore`.

在有目標的形式中，UseSkillAtTarget 檢查 serial 是否為正，在請求技能之前準備目標；如果不接受該技能，則取消 target。不保證目標會被伺服器中毒。


## 範例

### 直接來電

```vb
# 直接來電
#
# 如有必要，對給定目標使用技能 Poisoning。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 如有必要，對給定目標使用技能 Poisoning。

    # 如有必要，對給定目標使用技能 Poisoning。
    UO.Poison()
End Sub
```

**參數與執行說明:**

- 如有必要，對給定目標使用技能 Poisoning。

### 顯式選項

```vb
# 顯式選項
#
# 如有必要，對給定目標使用技能 Poisoning。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 註冊的legacy指令不是getter中毒抗性或狀態
    # 中毒 分支呼叫該技能並將其丟棄 1/0。

    # 註冊的legacy指令不是getter中毒抗性或中毒狀態。此分支呼叫該技能並將其丟棄 1/0。
    If UO.Exists("lasttarget") Then
        UO.Poison("lasttarget")
    End If
End Sub
```

**參數與執行說明:**

- 註冊的legacy指令不是getter中毒抗性或中毒狀態。此分支呼叫該技能並將其丟棄 1/0。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 如有必要，對給定目標使用技能 Poisoning。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在帶有目標 UseSkillAtTarget 的表格中檢查正 serial，在請求之前準備目標
    # 技能；如果不接受該技能，則取消target。不保證目標會被伺服器中毒。

    # 在有目標的形式中，UseSkillAtTarget 檢查 serial 是否為正，在請求技能之前準備目標；如果不接受該技能，則取消 target。不保證目標會被伺服器中毒。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Poison(id)
        UO.Print(UO.Waiting())
    End If
End Sub
```

**參數與執行說明:**

- 在有目標的形式中，UseSkillAtTarget 檢查 serial 是否為正，在請求技能之前準備目標；如果不接受該技能，則取消 target。不保證目標會被伺服器中毒。

---

[ru](API-UO-Poison) · [en](API-UO-Poison-en) · [uk](API-UO-Poison-uk) · [de](API-UO-Poison-de) · [fr](API-UO-Poison-fr) · [it](API-UO-Poison-it) · [es](API-UO-Poison-es) · [zh-tw](API-UO-Poison-zh-tw) · [ja](API-UO-Poison-ja) · [ko](API-UO-Poison-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
