# UO.Cast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求使用名字咒語。僅有一個參數：spellName，例如 UO.Cast("Heal")。單獨選擇目標：使用滑鼠使用出現的十字線或透過Cast前面的WaitTargetObject。接受請求並不確認效果成功。

## 完整語法

```text
UO.Cast(spellName:String) -> Integer
```

## 參數

- `spellName` — 所需行是引號中的咒語英文名稱："Heal"、"Cure"、"Greater Heal"。名稱不隨介面一起翻譯。該字典還可以識別內建別名和拼字單字。數字ID包括字串"29"、target、距離、notoriety、maxZ和等待不是Cast的參數。 [所有姓名和學校](Spell-Catalog)。

## 傳回值

Integer：1/TRUE——客戶端接受了請求；0/FALSE - 名稱無法識別或請求被本地拒絕。您可以寫入 IF UO.Cast("Heal") THEN 或與 1/TRUE 進行比較。這些不是 ID 法術或治療/傷害的證明。缺少或額外的參數會導致錯誤。該命令並不期望咒語能夠瞄準並完成。

## 行為

- 單一形式：UO.Cast(spellName)。沒有第二個或後續的參數。搜尋目標、準備回應、等待和清除是透過單獨的命令執行的。
- 若要手動選擇，請清除先前的 CancelWaitTarget 佇列，呼叫 Cast 並以十字線按一下所需的物件。 Cast 本身不會清除佇列：腳本可以提前準備好。
- 對於自動目標，首先呼叫 WaitTargetObject(serial/alias)，然後呼叫 Cast(name)。這個指令可以讓你快速回應伺服器的瞄準。對於沒有範圍的法術，不要準備答案。
- 伺服器決定法術的可用性、資源、有效目標、範圍和效果。正面的結果僅確認當地接受了請求。
- 如果伺服器發生故障，準備好的佇列可能會保持無人值守。在有限等待或本地故障後將其刪除 CancelWaitTarget。不要與 target 並行運行其他腳本。
- 接受的請求更新 TicksSpell。 Cast 不會等待 HP 的動畫、修復或修改。目錄 ID 解釋了內部協議，但不取代參數中的名稱。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. Cast

拒絕數字指定而不是名稱並呼叫 CastCore。

返回1/0；參數 target 未註冊。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

解析客戶簿和內建字典中的名稱/別名。

發送時使用內部ID。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

呼叫 bridge.Cast 並在接受時更新 TicksSpell。

目標的隊列不會改變。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

檢查ID、連線和死亡，將CastSpell傳送到遊戲串流。

接受請求並不確認效果。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

下面的CastAtObject是完整的自訂函數。它有自己的參數，UO.Cast 裡面只有一個名字。


## 範例

### Cure：用滑鼠選擇目標

```vb
SUB Main()
    # Cure 是 Cast 的唯一參數。啟動後，用遊戲瞄準器選擇角色。檢查伺服器故障和遊戲結果。
    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**參數與執行說明:**

- Cure 是 Cast 的唯一參數。啟動後，用遊戲瞄準器選擇角色。檢查伺服器故障和遊戲結果。

### Heal：為自己設定單獨的目標

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # 目標是在強制轉換請求之前由另一個命令設定的。
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**參數與執行說明:**

- self — 參數 WaitTargetObject; Heal 是 Cast 的唯一參數。 3000 - 本例中的範圍為三秒，不保證治療完成。即使失敗，Finally 也會刪除剩餘的回應。

### 選定盟友的完整功能

```vb
SUB Main()
    # 首先，選擇您要治癒的角色。
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF CastAtObject("Greater Heal", target, 4000) THEN
        UO.Print("Request sent; verify healing in the game")
    END IF
END SUB

FUNCTION CastAtObject(spellName, target, cleanupDelayMs)
    IF NOT UO.Connected() OrElse UO.Dead() OrElse target <= 0 OrElse NOT UO.Exists(target) THEN
        RETURN FALSE
    END IF
    VAR accepted = FALSE
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(target)
        accepted = UO.Cast(spellName)
        IF accepted THEN
            WAIT(cleanupDelayMs)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
    RETURN accepted
END FUNCTION
```

**參數與執行說明:**

- spellName、target、cleanupDelayMs - 函數 CastAtObject 的參數，不重載 UO.Cast。在內部，Cast 只接受 spellName。 ASC 將字串 ID 轉換為數字； 4000 - 佇列清除延遲。 TRUE表示接受請求，而不是治療成功。

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-Cast) · [en](API-UO-Cast-en) · [uk](API-UO-Cast-uk) · [de](API-UO-Cast-de) · [fr](API-UO-Cast-fr) · [it](API-UO-Cast-it) · [es](API-UO-Cast-es) · [zh-tw](API-UO-Cast-zh-tw) · [ja](API-UO-Cast-ja) · [ko](API-UO-Cast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
