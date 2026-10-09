# UO.UseSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

要求伺服器按名稱使用該技能。僅有一個參數：skillName。 UO.UseSkill("Hiding")試圖隱藏自己的個性。如果該技能需要目標，請使用遊戲瞄準器選擇它，或提前使用單獨的命令WaitTargetObject選擇它。

## 完整語法

```text
UO.UseSkill(skillName:String) -> Integer
```

## 參數

- `skillName` — 所需行是技能的確切英文名稱，例如 "Hiding"、"Anatomy" 或 "Meditation"。大小寫並不重要；空格和底線不會自動修正。技能號碼、serial、self、距離、notoriety、maxZ等不在這裡轉移。 [所有名稱](Skill-Catalog)。

## 傳回值

Integer：1/TRUE——客戶端接受了請求；0/FALSE - 未知名稱或本機故障。這不是技能成功、技能成長或隱身的標誌。如需隱藏，請閱讀 Hidden()。您可以寫入 IF UO.UseSkill("Hiding") THEN 或與 1/TRUE 進行比較。缺少或額外的參數是呼叫錯誤。

## 行為

- 單一形式：UO.UseSkill(skillName)。沒有第二個或後續參數。搜尋、定位和等待由其他命令執行。
- Hiding 和 Meditation 不需要選擇其他物件。不要為他們準備WaitTargetObject：剩下的爆發可能會對下一個外人的視線做出反應。
- Anatomy 使用範圍。呼叫UseSkill("Anatomy")並用滑鼠選擇字元。對於自動回應，先執行WaitTargetObject，然後執行UseSkill：這樣您就不會錯過伺服器的快速回應。
- UseSkill 不會建立或清除 target 佇列。如果您準備了回應，請在失敗/逾時時清除它 CancelWaitTarget。不要同時運行其他目擊場景。
- Poisoning、Provocation 和其他多步驟技能需要單獨處理額外的目標/工具。一個預先選擇的物體並不能完成任何技能。
- 字典中的名稱不保證無需工具即可使用。挖礦需要工具；法術由 Cast 施展。規則和成功由伺服器決定。
- 接受的請求更新 TicksSkill。團隊不期望隱身、效果、技能提升或隊列消耗。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ConvertSkillName

在內建字典中尋找不區分大小寫的名稱。

不將數字轉換為標題。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 2. UseSkillCore

解析名稱，呼叫 bridge 並在接受時更新 TicksSkill。

不搜尋字元並且不更改 target。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseSkillCore`.

#### 3. UseSkill

檢查連線並將請求 GameActions.UseSkill 傳遞到遊戲串流。

接受並不證明伺服器上成功。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseSkill`.

以下是獨立場景。 UseSkill 始終只接收名稱。


## 範例

### 透過 Hiding 隱藏

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() OrElse UO.Hidden() THEN
        RETURN
    END IF
    IF NOT UO.UseSkill("Hiding") THEN
        UO.Print("Hiding request rejected")
        RETURN
    END IF
    # 暫停範例，不是技能參數。
    WAIT(1000)
    IF UO.Hidden() THEN
        UO.Print("Character is hidden")
    ELSE
        UO.Print("Not hidden yet; check the game journal")
    END IF
END SUB
```

**參數與執行說明:**

- Hiding 是唯一的參數。 WAIT(1000) 給予回答時間；Hidden 讀取接收標誌。從UseSkill返回1並不意味著你已經逃脫。

### Anatomy 附有單獨準備的目標

```vb
SUB Main()
    # 首先，使用遊戲瞄準器選擇所需的角色。
    VAR mobile = ASC(UO.GetSerial("lasttarget"), 0)
    IF mobile <= 0 OrElse mobile >= 0x40000000 OrElse NOT UO.Exists(mobile) THEN
        RETURN
    END IF
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(mobile)
        IF UO.UseSkill("Anatomy") THEN
            WAIT(1500)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**參數與執行說明:**

- Anatomy 是唯一參數 UseSkill； mobile 指的是 WaitTargetObject。 ASC 將 hex 字串 GetSerial 轉換為數字以進行範圍檢查。 1500 - 範例中等待的毫秒數。 Finally 清除剩餘隊列；遊戲結果請見Anatomy。

### Meditation和監控法力

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    VAR before = UO.Mana()
    IF NOT UO.UseSkill("Meditation") THEN
        UO.Print("Meditation request rejected")
        RETURN
    END IF
    # 不要用運動或其他活動幹擾冥想。
    WAIT(2000)
    IF UO.Mana() > before THEN
        UO.Print("Mana increased")
    ELSE
        UO.Print("No mana increase observed yet")
    END IF
END SUB
```

**參數與執行說明:**

- Meditation 在沒有目標的情況下被呼叫。 before儲存相同的法力，2000儲存觀察週期。法力增長可能還有其他原因；這並不是冥想的證明，也不是固定恢復率的承諾。

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-UseSkill) · [en](API-UO-UseSkill-en) · [uk](API-UO-UseSkill-uk) · [de](API-UO-UseSkill-de) · [fr](API-UO-UseSkill-fr) · [it](API-UO-UseSkill-it) · [es](API-UO-UseSkill-es) · [zh-tw](API-UO-UseSkill-zh-tw) · [ja](API-UO-UseSkill-ja) · [ko](API-UO-UseSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
