# UO.IsActiveSpellAbility

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查伺服器是否已回報指定法術／能力為啟用狀態，用於避免不必要的再次啟用。這個查詢不啟用、不施法，也不選取目標。

## 完整語法

```text
UO.IsActiveSpellAbility(SpellName:Any) -> Any
```

## 參數

- `SpellName` — 只有一個必要參數：目錄中的英文名稱或整數法術ID。"Confidence"與402表示同一個Bushido法術。名稱不分大小寫，底線轉空白，數字字串也能解析。不是人物serial、物品graphic或技能編號。

## 傳回值

Integer：ID存在於收到的啟用集合中為1，否則0。條件可比較1/0或TRUE/FALSE。不是數量、持續時間或上次施法結果。未知名稱、1…65535外的ID、未收到狀態也回0。

## 行為

- 伺服器封包0xBF/0x25加入或移除ID。沒有圖形視窗或法術按鈕也能查詢。關窗保留，斷線清除。0不能證明角色無法施法。分流必須傳送此狀態；不是通用增益查詢。Heal/Recall不能用它證明施法成功，也不回報剩餘時間、法力、可用性或成功。

### 內部函式：從呼叫到結果

InjectionApiUO透過Full目錄解析名稱或讀取ID。Bridge.IsActiveSpell在世界執行緒讀取ActiveSpellIconsManager並回1/0，不發送要求也不等待。

#### 1. IsActiveSpell

檢查伺服器是否已回報指定法術／能力為啟用狀態，用於避免不必要的再次啟用。這個查詢不啟用、不施法，也不選取目標。

Integer：ID存在於收到的啟用集合中為1，否則0。條件可比較1/0或TRUE/FALSE。不是數量、持續時間或上次施法結果。未知名稱、1…65535外的ID、未收到狀態也回0。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `IsActiveSpell`.

#### 2. ActiveSpellIconsManager

伺服器封包0xBF/0x25加入或移除ID。沒有圖形視窗或法術按鈕也能查詢。關窗保留，斷線清除。0不能證明角色無法施法。分流必須傳送此狀態；不是通用增益查詢。Heal/Recall不能用它證明施法成功，也不回報剩餘時間、法力、可用性或成功。

Integer：ID存在於收到的啟用集合中為1，否則0。條件可比較1/0或TRUE/FALSE。不是數量、持續時間或上次施法結果。未知名稱、1…65535外的ID、未收到狀態也回0。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ActiveIconsManager.cs`; 函式 `ActiveSpellIconsManager`.

Integer：ID存在於收到的啟用集合中為1，否則0。條件可比較1/0或TRUE/FALSE。不是數量、持續時間或上次施法結果。未知名稱、1…65535外的ID、未收到狀態也回0。


## 範例

### 用ID查詢

```vb
# 用ID查詢
#
# 檢查伺服器是否已回報指定法術／能力為啟用狀態，用於避免不必要的再次啟用。這個查詢不啟用、不施法，也不選取目標。
#
# Integer：ID存在於收到的啟用集合中為1，否則0。條件可比較1/0或TRUE/FALSE。不是數量、持續時間或上次施法結果。未知名稱、1…65535外的ID、未收到狀態也回0。

SUB Main()
    # 402是Confidence。active為1/0，此條件中的TRUE等於1。這是收到的狀態，不是嘗試施法的結果。

    VAR active = UO.IsActiveSpellAbility(402)
    IF active = TRUE THEN
        UO.Print("Confidence is active")
    ELSE
        UO.Print("No active Confidence state received")
    END IF
END SUB
```

**參數與執行說明:**

- 402是Confidence。active為1/0，此條件中的TRUE等於1。這是收到的狀態，不是嘗試施法的結果。

### 避免重複啟用

```vb
# 避免重複啟用
#
# 檢查伺服器是否已回報指定法術／能力為啟用狀態，用於避免不必要的再次啟用。這個查詢不啟用、不施法，也不選取目標。
#
# Integer：ID存在於收到的啟用集合中為1，否則0。條件可比較1/0或TRUE/FALSE。不是數量、持續時間或上次施法結果。未知名稱、1…65535外的ID、未收到狀態也回0。

SUB Main()
    # Cast("Confidence")只接受名稱，沒有啟用狀態時發送一次要求。不保證成功；伺服器回覆可能延遲，請勿在高速迴圈反覆執行。

    IF UO.IsActiveSpellAbility("Confidence") = 0 THEN
        UO.Cast("Confidence")
    END IF
END SUB
```

**參數與執行說明:**

- Cast("Confidence")只接受名稱，沒有啟用狀態時發送一次要求。不保證成功；伺服器回覆可能延遲，請勿在高速迴圈反覆執行。

### 有上限的狀態等待

```vb
# 有上限的狀態等待
#
# 檢查伺服器是否已回報指定法術／能力為啟用狀態，用於避免不必要的再次啟用。這個查詢不啟用、不施法，也不選取目標。
#
# Integer：ID存在於收到的啟用集合中為1，否則0。條件可比較1/0或TRUE/FALSE。不是數量、持續時間或上次施法結果。未知名稱、1…65535外的ID、未收到狀態也回0。

SUB Main()
    # spell是名稱/ID；expected為啟用TRUE或停用FALSE；timeoutMs是毫秒。Main最多等500ms，每25ms檢查，不施法。符合回TRUE，否則FALSE。暫停／負載可能增加實際時間，無法得知狀態改變原因。

    IF WaitAbilityState("Confidence", TRUE, 500) THEN
        UO.Print("Active state received")
    ELSE
        UO.Print("No active state before timeout")
    END IF
END SUB

FUNCTION WaitAbilityState(spell, expected, timeoutMs)
    VAR elapsed = 0
    WHILE elapsed < timeoutMs
        IF (UO.IsActiveSpellAbility(spell) = 1) = expected THEN
            RETURN TRUE
        END IF
        UO.Wait(25)
        elapsed = elapsed + 25
    WEND
    RETURN (UO.IsActiveSpellAbility(spell) = 1) = expected
END FUNCTION
```

**參數與執行說明:**

- spell是名稱/ID；expected為啟用TRUE或停用FALSE；timeoutMs是毫秒。Main最多等500ms，每25ms檢查，不施法。符合回TRUE，否則FALSE。暫停／負載可能增加實際時間，無法得知狀態改變原因。

## Spells / Заклинания

[Spells / Заклинания](API-Catalog-Spells)

[Русский](API-UO-IsActiveSpellAbility) · [English](API-UO-IsActiveSpellAbility-en) · [Українська](API-UO-IsActiveSpellAbility-uk) · [Deutsch](API-UO-IsActiveSpellAbility-de) · [Français](API-UO-IsActiveSpellAbility-fr) · [Italiano](API-UO-IsActiveSpellAbility-it) · [Español](API-UO-IsActiveSpellAbility-es) · [繁體中文](API-UO-IsActiveSpellAbility-zh-tw) · [日本語](API-UO-IsActiveSpellAbility-ja) · [한국어](API-UO-IsActiveSpellAbility-ko)
