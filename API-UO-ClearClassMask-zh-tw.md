# UO.ClearClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除目前腳本 runtime 的一條自訂設備規則或所有規則。在重新配置集或停用臨時優先權之前很有用。

## 完整語法

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```

## 參數

- `name` — 傳遞給 SetClassMask 的可選名稱。大小寫並不重要。如果沒有參數，則刪除此 runtime 的所有規則。這不是優先權字串：此處不允許 "mage|tank"；一次刪除一個或不帶參數呼叫。

## 傳回值

Integer — 已刪除規則的數量。名稱 1 意味著刪除，0 - 沒有這樣的規則。傳回不含參數的 0..N，而不是布林標誌。因此，將整體結果與 > 0 進行比較，而不是與 true 進行比較。

## 行為

- 不取消已發送的攻擊，也不停止腳本。不改變角色裝備。
- 刪除後，下一個AttackNearest仍不知道該名稱。將其也從 classMask 中刪除或重新註冊；未知的名稱會阻止所有選擇。
- 其他人的runtime和他們的規則不受影響。對於沒有類別的常規搜索，請使用 classMask=-1 而不是空的強制服裝套裝。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ClearClassMask

刪除一個條目或清除該鎖定的 runtime 的字典。

傳回已刪除的記錄數。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ClearClassMask`.

已經進行的選擇規則的快照保持不變；下一次呼叫將看到一組新的。


## 範例

### 刪除臨時類別並使用剩餘的類

```vb
SUB Main()
    UO.SetClassMask("временный", 0x13B2)
    UO.SetClassMask("основной", 0x1415)
    UO.ClearClassMask("временный")
    # 該行不再包含已刪除的名稱。
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("main_enemy", enemy)
    END IF
END SUB
```

**參數與執行說明:**

- 移除不會切換武器或結束戰鬥。它只會改變進一步的分類。

### 為另一個任務重新建立所有規則

```vb
SUB Main()
    # 我們只刪除這個runtime的舊規則，然後建立新的規則。
    UO.SetClassMask("старый_набор", 0x13B2)
    VAR removed = UO.ClearClassMask()
    UO.SetClassMask("новый_набор", 0x0F50)
    VAR enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("new_enemy", enemy)
    END IF
END SUB
```

**參數與執行說明:**

- removed — 已刪除規則的數量。在同一個 runtime 中建立一個新集合，無需重新啟動客戶端。

### 重置規則，前往正常最近目標

```vb
SUB Main()
    # 重置並不會取消舊的攻擊；它影響未來的選擇。
    UO.SetClassMask("по_одежде", 0x13C4)
    UO.ClearClassMask()
    VAR classes = -1 # 明確禁用衣物過濾器。
    VAR enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_without_classes", enemy)
    END IF
END SUB
```

**參數與執行說明:**

- 不要傳遞遠端名稱：結果將是 0。 -1僅禁用服裝；其他過濾器繼續工作。

---

[ru](API-UO-ClearClassMask) · [en](API-UO-ClearClassMask-en) · [uk](API-UO-ClearClassMask-uk) · [de](API-UO-ClearClassMask-de) · [fr](API-UO-ClearClassMask-fr) · [it](API-UO-ClearClassMask-it) · [es](API-UO-ClearClassMask-es) · [zh-tw](API-UO-ClearClassMask-zh-tw) · [ja](API-UO-ClearClassMask-ja) · [ko](API-UO-ClearClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
