# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將攻擊請求定向到特定的 serial。適合當目標已被使用者選擇或被其他團隊找到時；這裡沒有按服裝/距離進行獨立搜尋。

## 完整語法

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## 參數

- `id` — Serial mobile：Integer、十進位/hex 字串或可解析的物件名稱（例如，lasttarget 或名稱 AddObject）。不是 graphic/type 也不是類別名稱。必需的參數； 0並不是停止戰鬥的命令。若要選擇沒有 ID 的目標，請使用搜尋或遊戲中的 target。
- `ObjID` — Serial mobile：Integer、十進位/hex 字串或可解析的物件名稱（例如，lasttarget 或名稱 AddObject）。不是 graphic/type 也不是類別名稱。必需的參數； 0並不是停止戰鬥的命令。若要選擇沒有 ID 的目標，請使用搜尋或遊戲中的 target。

## 傳回值

Unit - 無值。將 UO.Attack(enemy) 寫在單獨的一行上，而不是 VAR result=UO.Attack(...)。結束通話並不確認命中、損壞或伺服器接受。

## 行為

- 挑戰本身不會擊退死亡、遠處、self、盟友、空 serial 或物品。檢查選定的目標；優選地從GetMobiles/FindMan中過濾出mobile。
- 使用標準GameActions.Attack：可能會出現用EnabledCriminalActionQuery進行犯罪攻擊的問題。正常情況下，LastAttack/NewTargetSystemSerial被更新並發送攻擊請求包。
- 指令不會單獨開啟WarMode，不會雙擊滑鼠，不會繪製路線，或啟動重複攻擊的循環。戰鬥模式和進一步戰鬥的處理取決於伺服器。
- 對於具有未知物件名稱的字串，可能會出現解析錯誤。測試 Exists 可以證明該物件的存在，但不能證明它是 mobile； GetMobiles 恰好產生 mobiles。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. Attack

字串形式將名稱解析為serial；numeric 將 ID 傳送給客戶端。

沒有回傳值。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

在遊戲執行緒上呼叫 GameActions.Attack。

標準刑事確認和請求提交適用。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

使用者瞄準、排序和選擇設備不屬於該命令的一部分。


## 範例

### 檢查後攻擊最後選定的活體目標

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # 我們正在活體可見的 mobiles 中尋找這個 ID，由 notoriety 解析。
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**參數與執行說明:**

- lasttarget 可以是一個物品，也可以是友方角色。列表allowed排除了這些情況；Attack 最多被呼叫一次。

### 首先找到Enemy，然後在可用高度攻擊

```vb
SUB Main()
    # FindMan：狀態=5，半徑=6，nearest=true，maxZ=4，任何body/hue。
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**參數與執行說明:**

- FindMan返回serial並且不攻擊。單獨添加了IsDead檢查，因為FindMan沒有aliveOnly。

### 最近的目標具有單獨的幾何檢查

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # 所有七個參數 CheckLOS：寄件者、收件者、卡號。
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**參數與執行說明:**

- GetMobiles 已按 nearest=true 訂購。如果第一個目標前面有一面牆，則檢查下一個目標； visibleOnly 的存在本身並不會取代 CheckLOS。伺服器驗證可能會有所不同。

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
