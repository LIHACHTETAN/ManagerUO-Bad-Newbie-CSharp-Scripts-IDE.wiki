# UO.SetEventProc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

指定客戶端在觀察到的狀態改變時將運作的過程：例如，當生命值遺失、法力改變或出現新的 mobile 時。讓您將反應與主循環分開。註冊本身不會觸發任何內容：主腳本必須繼續執行 UO.Wait 以便引擎比較狀態。

## 完整語法

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Unit
```

## 參數

- `Eventname` — 具有以下五個名稱之一的字串：ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大小寫並不重要；前綴 ev 是可接受的，例如 evChangeMana。邊緣周圍的空白被刪除。沒有事件的數字目錄；任意名稱不會建立新事件。
- `Procname` — 該字串是載入的可存取程序 SUB 的名稱，不含任何必需參數，例如 "OnHealthChanged"。傳遞的是名稱，而不是括號的呼叫。空白/空白行取消此訂閱。刪除有效相容前綴 "exec " 和 "_exec "；最好使用簡單的名稱。該過程必須存在於載入的腳本中，而不是Private，並成功通過測試。

## 傳回值

Unit - 無值。作為單獨的線路調用，不含 VAR result = 且不與 True/1 進行比較。完成註冊並不確認處理程序已找到、啟動，或伺服器已採取操作。如果在事件中找不到過程名稱，則不會發生呼叫。

## 行為

- 兩個參數都是必需的。訂閱是重複的：新偵測到的變更會導致新的啟動嘗試。在一個正在執行的腳本中，一個處理程序被指派給一個規範化的事件名稱；重新註冊會取代它並更新初始快照。 SetEventProc(event, "") 在同一腳本中取消訂閱。一次性反應，請使用 SetEvent(event、True、False、"Handler")。
- ChangeHitPoints 將目前的 HP self 與先前的快照進行比較；在失去和恢復生命值時都會觸發。 ChangeMana 和 ChangeStamina 在兩個方向上的反應類似。這不僅僅是傷害、法力消耗或疲勞。
- Death 在活→死轉變時被觸發。註冊一個已經死亡的角色不會立即呼叫處理程序；復活後再次死亡可以再次觸發。
- SeeNewPlayer 比較載入的 mobiles 的集合，不包括 0 和 self。這個名字並不意味著測試實際的玩家：這包括 NPC 和生物。每次檢查一個或多個新的 serial 都會導致一次啟動嘗試。離開的mobile從加載組中回歸也可以被認為是新的外觀。 ID 不會傳遞給處理程序 - 必須單獨找到必要的物件。
- UO.Wait 將等待分成最多 25 ms 的時間間隔，並在每個時間間隔後檢查事件；Wait(0) 也執行檢查。這是輪詢可用狀態而不是攔截每個網路封包：可能會錯過檢查之間的快速變更和返回。在沒有 UO.Wait 的計算週期中或在 Main 完成後，沒有持續監控。
- 此處理程序透過過程管理器啟動，與等待的 Main 分開。不要指望它會同步完成或共享本地 VAR。重新啟動已執行的程式並將程式設定為禁止重疊程式可能會阻止啟動。保持處理程序簡短；當禁止並行程序啟用時，直接在主循環中檢查狀態。
- 訂閱是指正在運行的腳本的實例。在創建它的 Main 中拍攝它：單獨啟動的處理程序內的同名命令將更改其自己的訂閱。取消註冊不會停止已經執行的處理程序。使用TRY/FINALLY來正常輸出或可處理錯誤；強制停止也會停止對此腳本的進一步輪詢。
- 註冊時，未知的非空事件名稱將被拒絕，並顯示系統訊息。空名稱沒有任何作用。僅在觸發時才檢查處理程序是否存在；最好透過 SubExists 提前檢測其名稱錯誤，並檢查 IDE 中的腳本。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

空的 Procname 會導致通過 SetEvent 跳閘。非空啟用定期訂閱。

傳回 Unit 並且在註冊期間不呼叫處理程序。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetEvent

透過 CaptureLegacyEventSnapshot 標準化名稱並保存初始快照。

不受支援的事件不會保持活動狀態；新處理程序將取代該名稱的舊處理程序。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 3. CaptureLegacyEventSnapshot

讀取 HP、mana、stamina、dead 並載入 mobiles，不包括 self 和 0。

建立初始值以檢測後續變更。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 4. WaitWithEvents

將等待分成最多 25 毫秒的時間間隔。每次呼叫DispatchLegacyEvents後；零等待也會執行檢查。

該腳本使客戶端能夠更新狀態並處理取消。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 5. DispatchLegacyEvents

將新圖像與前一個圖像進行比較。對於一組新的 mobiles，一個新的 serial 就足夠了。更新快照並檢查該過程是否存在。

當偵測到變化時，請呼叫bridge.Exec(handler)。事件參數不傳遞；定期訂閱仍然存在。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 6. Exec

找到載入的過程並將其傳遞給管理器。

如果未找到該過程，則不會啟動。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 7. RunProcedure

檢查可用性、選項、取消和並發啟動限制。

非同步啟動； Unit 並未確認處理程序已完成。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

以下是獨立的腳本，其中包含處理程序的完整主體、觀察時間和清理。上傳一個完整的範例；處理程序必須在流程清單 IDE 中可見。


## 範例

### 監控運轉狀況變化 10 秒

```vb
SUB OnHealthChanged()
    # 分別進行。我們再次讀取 HP，沒有收到任何參數。
    VAR hp = UO.HP()
    IF hp < 40 THEN
        UO.Print("Low health: " + CStr(hp) + ". Check healing or retreat.")
    ELSE
        UO.Print("Health changed: " + CStr(hp))
    END IF
END SUB

SUB Main()
    # 處理程序中的40是我們選擇的閾值，而不是事件參數。
    UO.SetEventProc("ChangeHitPoints", "OnHealthChanged")
    TRY
        # 40 * 250 ms = 10 觀測秒數。
        FOR tick = 1 TO 40
            UO.Wait(250)
        NEXT
    FINALLY
        UO.SetEventProc("ChangeHitPoints", "")
    END TRY
END SUB
```

**參數與執行說明:**

- ChangeHitPoints 觀看 HP 的角色。 OnHealthChanged - 在同一上傳檔案中，在 Main 下方/上方命名 SUB。 UO.Wait 服務活動；第二個參數為空將停用重複。
- 處理程序僅發出警告，不會自動選擇治療。當改變 HP 60 → 50 → 70 時，執行兩個反應；這不是一個點擊計數器。

### 在準備過程中監控你的法力和耐力

```vb
SUB OnManaChanged()
    # 劇本本身的門檻並不能保證任何演員陣容的可能性。
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: postpone expensive spells")
    END IF
END SUB

SUB OnStaminaChanged()
    IF UO.Stamina() < 10 THEN
        UO.Print("Stamina below 10: consider a movement break")
    END IF
END SUB

SUB Main()
    UO.SetEventProc("evChangeMana", "OnManaChanged")
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged")
    TRY
        FOR tick = 1 TO 20
            UO.Wait(250)
        NEXT
    FINALLY
        # 我們從同一個 Main 中刪除兩個訂閱。
        UO.SetEventProc("ChangeMana", "")
        UO.SetEventProc("ChangeStamina", "")
    END TRY
END SUB
```

**參數與執行說明:**

- evChangeMana 和 ChangeMana 是一項事件。有兩個獨立的訂閱和兩個不同的處理程序，而不是同名的兩個處理程序。閾值 20 和 10 可以更改。
- 等待持續 5 秒。也會偵測資源恢復，但當該值已高於閾值時，IF 不會發出警告。

### 注意到新的mobiles，然後關閉監聽

```vb
SUB OnMobileAppeared()
    # 這不一定是玩家，也不一定是對手。
    # 我們得到當前的列表；它不僅僅是新的列表。
    VAR mobiles = UO.GetMobiles()
    UO.Print("Loaded mobiles now: " + CStr(GetArrayLength(mobiles)))
END SUB

SUB Main()
    UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared")
    TRY
        UO.Wait(5000)
    FINALLY
        UO.SetEventProc("SeeNewPlayer", "")
    END TRY
    # 我們再等一秒鐘：此訂閱不再執行處理程序。
    UO.Wait(1000)
END SUB
```

**參數與執行說明:**

- SeeNewPlayer 偵測載入集合 mobiles（包括 NPC）中 serial 的出現。一次加載五個生物並不能保證五個召喚。
- GetMobiles() - 單獨讀取目前設置，而不是從事件中讀取 ID。選擇敵人需要明確的條件；此範例無意攻擊任何人。

---

[ru](API-UO-SetEventProc) · [en](API-UO-SetEventProc-en) · [uk](API-UO-SetEventProc-uk) · [de](API-UO-SetEventProc-de) · [fr](API-UO-SetEventProc-fr) · [it](API-UO-SetEventProc-it) · [es](API-UO-SetEventProc-es) · [zh-tw](API-UO-SetEventProc-zh-tw) · [ja](API-UO-SetEventProc-ja) · [ko](API-UO-SetEventProc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
