# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取legacy技能值或其模式/增加。

## 完整語法

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## 參數

- `variant` — 可選Integer：0 - 有效值（預設），1 - 基礎值，2 - 從runtime第一次讀取該技能時基礎值的增加，3 - 阻擋模式。
- `skillName` — runtime skillNameToSkillId 字典中的技能名稱，例如 "Mining"。不區分大小寫，但不裁切空白、不替換 _。此 legacy 函式的數值文字不是索引；未知名稱會顯示訊息並傳回 0。
- `skill` — runtime skillNameToSkillId 字典中的技能名稱，例如 "Mining"。不區分大小寫，但不裁切空白、不替換 _。此 legacy 函式的數值文字不是索引；未知名稱會顯示訊息並傳回 0。

## 傳回值

Integer：格式 0/1/2 使用技能點數的十分之一（951 = 95.1）；格式 3 傳回鎖定模式 0/1/2，沒有角色或技能時為 -1。未知名稱或格式傳回 0。base 低於 runtime 保留的 baseline 時，格式 2 可能為負值，包括沒有角色、base=0 的情況。不是 Boolean。

## 行為

- 在選擇variant之前，先取SkillBaseVal，如果是第一次讀取技能，則儲存baseline。因此，即使讀取variant=0/1/3，也設定了未來成長的起點variant=2。
- 無效的 variant 會顯示一則訊息並給出 0，但 baseline 可能已建立。 GetSkillValue/GetSkillCurrentValue值是用Decimal眼鏡測量的，具有不同的刻度。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SkillVal

讀取legacy技能值或其模式/增加。

在選擇variant之前，先取SkillBaseVal，如果是第一次讀取技能，則儲存baseline。因此，即使讀取variant=0/1/3，也設定了未來成長的起點variant=2。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SkillVal`.

#### 2. ConvertSkillName

在選擇variant之前，先取SkillBaseVal，如果是第一次讀取技能，則儲存baseline。因此，即使讀取variant=0/1/3，也設定了未來成長的起點variant=2。

無效的 variant 會顯示一則訊息並給出 0，但 baseline 可能已建立。 GetSkillValue/GetSkillCurrentValue值是用Decimal眼鏡測量的，具有不同的刻度。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ConvertSkillName`.

#### 3. SkillVal

無效的 variant 會顯示一則訊息並給出 0，但 baseline 可能已建立。 GetSkillValue/GetSkillCurrentValue值是用Decimal眼鏡測量的，具有不同的刻度。

Integer：格式 0/1/2 使用技能點數的十分之一（951 = 95.1）；格式 3 傳回鎖定模式 0/1/2，沒有角色或技能時為 -1。未知名稱或格式傳回 0。base 低於 runtime 保留的 baseline 時，格式 2 可能為負值，包括沒有角色、base=0 的情況。不是 Boolean。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SkillVal`.

#### 4. SkillBaseVal

無效的 variant 會顯示一則訊息並給出 0，但 baseline 可能已建立。 GetSkillValue/GetSkillCurrentValue值是用Decimal眼鏡測量的，具有不同的刻度。

Integer：格式 0/1/2 使用技能點數的十分之一（951 = 95.1）；格式 3 傳回鎖定模式 0/1/2，沒有角色或技能時為 -1。未知名稱或格式傳回 0。base 低於 runtime 保留的 baseline 時，格式 2 可能為負值，包括沒有角色、base=0 的情況。不是 Boolean。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SkillBaseVal`.

#### 5. SkillLockVal

runtime skillNameToSkillId 字典中的技能名稱，例如 "Mining"。不區分大小寫，但不裁切空白、不替換 _。此 legacy 函式的數值文字不是索引；未知名稱會顯示訊息並傳回 0。

Integer：格式 0/1/2 使用技能點數的十分之一（951 = 95.1）；格式 3 傳回鎖定模式 0/1/2，沒有角色或技能時為 -1。未知名稱或格式傳回 0。base 低於 runtime 保留的 baseline 時，格式 2 可能為負值，包括沒有角色、base=0 的情況。不是 Boolean。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SkillLockVal`.

Integer：格式 0/1/2 使用技能點數的十分之一（951 = 95.1）；格式 3 傳回鎖定模式 0/1/2，沒有角色或技能時為 -1。未知名稱或格式傳回 0。base 低於 runtime 保留的 baseline 時，格式 2 可能為負值，包括沒有角色、base=0 的情況。不是 Boolean。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取legacy技能值或其模式/增加。
#
# Integer：選項0/1/2 - 技能點數的十分之一（951表示95.1）；選項 3 - 0/1/2/ZXQ
# （增長/減少/阻塞）。未知技能/選項給0，所以它不是Boolean。

Sub Main()
    # 讀取legacy技能值或其模式/增加。

    # 讀取legacy技能值或其模式/增加。
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**參數與執行說明:**

- 讀取legacy技能值或其模式/增加。

### 顯式選項

```vb
# 顯式選項
#
# 讀取legacy技能值或其模式/增加。
#
# Integer：選項0/1/2 - 技能點數的十分之一（951表示95.1）；選項 3 - 0/1/2/ZXQ
# （增長/減少/阻塞）。未知技能/選項給0，所以它不是Boolean。

Sub Main()
    # 在選擇variant之前，先取SkillBaseVal，如果是第一次讀取技能，請儲存
    # baseline。因此，即使讀取variant=0/1/3也設定了未來成長的起點
    # variant=2.

    # 在選擇variant之前，先取SkillBaseVal，如果是第一次讀取技能，則儲存baseline。因此，即使讀取variant=0/1/3，也設定了未來成長的起點variant=2。
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**參數與執行說明:**

- 在選擇variant之前，先取SkillBaseVal，如果是第一次讀取技能，則儲存baseline。因此，即使讀取variant=0/1/3，也設定了未來成長的起點variant=2。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取legacy技能值或其模式/增加。
#
# Integer：選項0/1/2 - 技能點數的十分之一（951表示95.1）；選項 3 - 0/1/2/ZXQ
# （增長/減少/阻塞）。未知技能/選項給0，所以它不是Boolean。

Sub Main()
    # 無效的 variant 會顯示一則訊息並給出 0，但 baseline 可能已經建立。價值觀
    # GetSkillValue/GetSkillCurrentValue是用Decimal眼鏡測量的，有不同的刻度。

    # 無效的 variant 會顯示一則訊息並給出 0，但 baseline 可能已建立。 GetSkillValue/GetSkillCurrentValue值是用Decimal眼鏡測量的，具有不同的刻度。
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**參數與執行說明:**

- 無效的 variant 會顯示一則訊息並給出 0，但 baseline 可能已建立。 GetSkillValue/GetSkillCurrentValue值是用Decimal眼鏡測量的，具有不同的刻度。

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
