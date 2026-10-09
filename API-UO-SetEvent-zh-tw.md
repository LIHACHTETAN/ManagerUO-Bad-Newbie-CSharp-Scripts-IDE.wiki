# UO.SetEvent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

啟用或停用對角色狀態變化的監控，並允許您選擇一次性或重複反應。例如，您可以在死亡後取消一次剩餘的target或收到體力低的警告。處理程序與條件分開指定；主腳本應繼續執行UO.Wait。

## 完整語法

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```

## 參數

- `name` — 具有以下五個名稱之一的字串：ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大小寫並不重要；前綴 ev 是可接受的，例如 evChangeMana。邊緣周圍的空白被刪除。沒有事件的數字目錄；任意名稱不會建立新事件。
- `nameValue` — 事件名稱與 name 相同；這是四參數形式中第一個參數的名稱，而不是可選值。
- `stateValue` — True/1開啟監聽，False/0取消訂閱。傳遞不帶引號的布林值。在數值轉換中，任何非零整數都包含觀察值。停用不會等待或停止已執行的處理程序。
- `repeatOrHandler` — 第三個參數有兩個目的。非數字非空字串（例如 "OnManaChanged"）指定自動重複處理程序。 Number/Boolean 指定僅重複：False/0 — 一次操作，True/1 — 重複；此表單中未指派任何處理程序。字串 "1" 也是數字，不是過程的名稱。對於一次性處理程序，請使用四個參數。
- `repeatValue` — 採用具有四個參數的形式： False/0 — 在第一次偵測到轉換後刪除訂閱，True/1 — 將其保留以供下一次變更。當找不到處理程序或管理器拒絕其啟動時，一次性訂閱也會被取消；不要將事件的偵測與程式的成功完成混為一談。
- `subNameValue` — 該字串是載入的可存取程序 SUB 的名稱，不含任何必需參數，例如 "OnHealthChanged"。傳遞的是名稱，而不是括號的呼叫。帶有 stateValue=True 的空/空白字串可以在沒有處理程序的情況下進行觀察。若要停用，請傳遞 stateValue=False。刪除有效相容前綴 "exec " 和 "_exec "；最好使用簡單的名稱。程式必須存在於載入的腳本中，而不是Private，並成功通過測試。

## 傳回值

Unit - 無值。作為單獨的線路調用，不含 VAR result = 且不與 True/1 進行比較。完成註冊並不確認處理程序已找到、啟動，或伺服器已採取操作。如果在事件中找不到過程名稱，則不會發生呼叫。

## 行為

- 兩個參數：False 停用該事件；True 無需處理程序即可實現可重複觀察。任何具有匹配名稱的過程都不會被自動替換。此表格不會回傳結果，也不會取代 HP/Mana/Dead 檢查。
- 三個參數：非空字串，不被識別為整數，被視為過程名稱並包含重複；數值/Boolean 指定沒有處理程序的 repeat。為了獲得清晰的工作場景，請傳遞名稱 SUB 或使用所有四個參數。
- 這四個參數明確指定事件名稱、啟用、重複和處理程序。兩個布林參數均不含引號寫入。 FALSE/0 = one-shot：在偵測到第一次轉換後取消訂閱，而不是在處理程序結束後。
- 重新註冊一個事件會取代其先前的設置，並將當前狀態記住為新的參考點。對一個腳本內的一個規範化名稱的訂閱 SetEvent 和 SetEventProc 使用一筆記錄並且不會累積。
- ChangeHitPoints 將目前的 HP self 與先前的快照進行比較；在失去和恢復生命值時都會觸發。 ChangeMana 和 ChangeStamina 在兩個方向上的反應類似。這不僅僅是傷害、法力消耗或疲勞。
- Death 在活→死轉變時被觸發。註冊一個已經死亡的角色不會立即呼叫處理程序；復活後再次死亡可以再次觸發。
- SeeNewPlayer 比較載入的 mobiles 的集合，不包括 0 和 self。這個名字並不意味著測試實際的玩家：這包括 NPC 和生物。每次檢查一個或多個新的 serial 都會導致一次啟動嘗試。離開的mobile從加載組中回歸也可以被認為是新的外觀。 ID 不會傳遞給處理程序 - 必須單獨找到必要的物件。
- UO.Wait 將等待分成最多 25 ms 的時間間隔，並在每個時間間隔後檢查事件；Wait(0) 也執行檢查。這是輪詢可用狀態而不是攔截每個網路封包：可能會錯過檢查之間的快速變更和返回。在沒有 UO.Wait 的計算週期中或在 Main 完成後，沒有持續監控。
- 此處理程序透過過程管理器啟動，與等待的 Main 分開。不要指望它會同步完成或共享本地 VAR。重新啟動已執行的程式並將程式設定為禁止重疊程式可能會阻止啟動。保持處理程序簡短；當禁止並行程序啟用時，直接在主循環中檢查狀態。
- 訂閱是指正在運行的腳本的實例。在創建它的 Main 中拍攝它：單獨啟動的處理程序內的同名命令將更改其自己的訂閱。取消註冊不會停止已經執行的處理程序。使用TRY/FINALLY來正常輸出或可處理錯誤；強制停止也會停止對此腳本的進一步輪詢。
- 註冊時，未知的非空事件名稱將被拒絕，並顯示系統訊息。空名稱沒有任何作用。僅在觸發時才檢查處理程序是否存在；最好透過 SubExists 提前檢測其名稱錯誤，並檢查 IDE 中的腳本。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. SetEvent

透過 CaptureLegacyEventSnapshot 標準化名稱並保存初始快照。

不受支援的事件不會保持活動狀態；新處理程序將取代該名稱的舊處理程序。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 2. CaptureLegacyEventSnapshot

讀取 HP、mana、stamina、dead 並載入 mobiles，不包括 self 和 0。

建立初始值以檢測後續變更。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 3. WaitWithEvents

將等待分成最多 25 毫秒的時間間隔。每次呼叫DispatchLegacyEvents後；零等待也會執行檢查。

該腳本使客戶端能夠更新狀態並處理取消。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 4. DispatchLegacyEvents

將新圖像與前一個圖像進行比較。對於一組新的 mobiles，一個新的 serial 就足夠了。更新快照並檢查該過程是否存在。

當偵測到變化時，請呼叫bridge.Exec(handler)。事件參數不傳遞；定期訂閱仍然存在。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 5. Exec

找到載入的過程並將其傳遞給管理器。

如果未找到該過程，則不會啟動。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 6. RunProcedure

檢查可用性、選項、取消和並發啟動限制。

非同步啟動； Unit 並未確認處理程序已完成。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

具有兩個和三個參數的形式被簡化為 SetEvent(name, state, repeat, handler)。下面的範例包含所有處理程序並在退出時停用訂閱。


## 範例

### 死後取消一次未完成的target

```vb
SUB OnFirstDeath()
    # 此處理程序單獨運作並且不接收任何參數。
    IF UO.Targeting() THEN
        UO.CancelTarget()
        UO.Print("Death detected: active targeting cancelled")
    ELSE
        UO.Print("Death detected: no active target")
    END IF
END SUB

SUB Main()
    # True——啟用；False - 只有第一次變化活著->死亡。
    UO.SetEvent("Death", True, False, "OnFirstDeath")
    TRY
        UO.Wait(8000)
    FINALLY
        # 如果沒有死亡，它也很有用：我們不會讓訂閱處於活動狀態。
        UO.SetEvent("Death", False)
    END TRY
END SUB
```

**參數與執行說明:**

- 觀察持續八秒。 Death 不會立即為已經死亡的角色呼叫處理程序。本例不再處理復活後的第二次死亡事件。
- 處理程序在執行時檢查目標的活動遊標，然後呼叫 CancelTarget。在此範例中，不會取消沒有活動遊標的準備佇列。劇本不會復活角色，不會停止所有腳本，也不會終止Main。如果您想讓目標保持活動狀態，請不要執行該範例。

### 反覆耐力警告：簡短形式

```vb
SUB OnFatigue()
    # 事件表示任何變化，IF 選擇較低值。
    VAR staminaNow = UO.Stamina()
    IF staminaNow < 10 THEN
        UO.Print("Stamina is " + CStr(staminaNow) + ": consider resting")
    END IF
END SUB

SUB Main()
    # 第三個參數中的字串指定SUB；重複啟用。
    UO.SetEvent("evChangeStamina", True, "OnFatigue")
    TRY
        FOR tick = 1 TO 24
            UO.Wait(250)
        NEXT
    FINALLY
        # evChangeStamina 和 ChangeStamina 是一個標準化名稱。
        UO.SetEvent("ChangeStamina", False)
    END TRY
END SUB
```

**參數與執行說明:**

- 24 × 250 ms - 六秒。 10 是處理程序中的閾值，而不是附加參數 SetEvent。耐力的增加也是由處理程序引起的，但對於 10 的值，不會顯示該訊息。
- True、"OnFatigue" 與 True、True 不同：後一個選項指定重複而無需過程。該腳本不會增加耐力或改變伺服器速度。

### 切換法力處理程序而不累積訂閱

```vb
SUB OnManaLog()
    UO.Print("Mana now: " + CStr(UO.Mana()))
END SUB

SUB OnLowMana()
    # 在第二階段，我們僅對較低值發出警告。
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: check the cost before casting")
    END IF
END SUB

SUB Main()
    UO.SetEvent("ChangeMana", True, True, "OnManaLog")
    TRY
        UO.Wait(2000)
        # 更換處理程序； OnManaLog 不再啟動。
        UO.SetEvent("ChangeMana", True, True, "OnLowMana")
        UO.Wait(3000)
    FINALLY
        UO.SetEvent("ChangeMana", False)
    END TRY
END SUB
```

**參數與執行說明:**

- 在前兩秒內，每個偵測到的變更都會觸發 OnManaLog。在接下來的三秒內，使用 OnLowMana。註冊第二個處理程序本身不會觸發它。
- 替換不會中斷已經運行的舊過程。這些短處理程序不使用局部變數 Main。如果禁止強制執行程序，則管理員可以拒絕啟動 - 對於此模式，直接在 Main 中檢查 Mana。

---

[ru](API-UO-SetEvent) · [en](API-UO-SetEvent-en) · [uk](API-UO-SetEvent-uk) · [de](API-UO-SetEvent-de) · [fr](API-UO-SetEvent-fr) · [it](API-UO-SetEvent-it) · [es](API-UO-SetEvent-es) · [zh-tw](API-UO-SetEvent-zh-tw) · [ja](API-UO-SetEvent-ja) · [ko](API-UO-SetEvent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
