# UO.WaitTargetObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

準備一兩個連續的 serial 對伺服器目標的回應。

## 完整語法

```text
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
UO.WaitTargetObject(id:String) -> Unit
```

## 參數

- `id` — 項目或字元的 Serial/ID、數字或 hex/十進位字串、self/backpack/lasttarget/lastobject 或已儲存的名稱 AddObject。這不是type。在對命名物件進行操作之前，請檢查 Exists；未解析的別名給出 serial 0。單一參數指定一個目標。數字和字串形式以相同的方式更新TicksTarget。
- `ObjID` — 項目或字元的 Serial/ID、數字或 hex/十進位字串、self/backpack/lasttarget/lastobject 或已儲存的名稱 AddObject。這不是type。在對命名物件進行操作之前，請檢查 Exists；未解析的別名給出 serial 0。單一參數指定一個目標。數字和字串形式以相同的方式更新TicksTarget。
- `id1` — 項目或字元的 Serial/ID、數字或 hex/十進位字串、self/backpack/lasttarget/lastobject 或已儲存的名稱 AddObject。這不是type。在對命名物件進行操作之前，請檢查 Exists；未解析的別名給出 serial 0。形式的第一個目標是兩條線。
- `id2` — 項目或字元的 Serial/ID、數字或 hex/十進位字串、self/backpack/lasttarget/lastobject 或已儲存的名稱 AddObject。這不是type。在對命名物件進行操作之前，請檢查 Exists；未解析的別名給出 serial 0。該表格的第二個目的是使用兩條線；適用於下一個單獨的範圍。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

## 行為

- 團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。
- 連續的呼叫形成一個公共的客戶端隊列。物件和座標目標一次處理一個；本地選擇視窗 ClientRequest*/Info/container 不消耗它。
- CancelWaitTarget 清除佇列。 TerminateAll 徹底清潔；停止仍在運作的過程也會使其自身的待處理回應無效。完成一個簡短的程序通常不會取消準備好的目標。
- 發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitTargetObject

準備一個或兩個連續的 serial 對伺服器目標的回應。

報名表：
```text
UO.WaitTargetObject(id:String) -> Unit
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
```

團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。

測試片段C#：
```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObject`.

#### 2. WaitTargetObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

連續的呼叫形成一個公共的客戶端隊列。物件和座標目標一次處理一個；本地選擇視窗 ClientRequest*/Info/container 不消耗它。

測試片段C#：
```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObject`.

#### 3. WaitTargetObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

CancelWaitTarget 清除佇列。 TerminateAll 徹底清潔；停止仍在運作的過程也會使其自身的待處理回應無效。完成一個簡短的程序通常不會取消準備好的目標。

測試片段C#：
```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObject`.

#### 4. WaitTargetObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObject`.

#### 5. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 6. WaitTargetObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

#### 7. WaitTargetObject

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

測試片段C#：
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。


## 範例

### 預先選擇自己的技能

```vb
# 預先選擇自己的技能
#
# 準備一兩個連續的 serial 對伺服器目標的回應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # id="self" - 你的角色的serial。 CancelWaitTarget 刪除之前準備的答案。
    # UseSkill 請求技能；他的伺服器瞄準器接收到一個準備好的目標。

    UO.CancelWaitTarget()
    UO.WaitTargetObject('self')
    UO.UseSkill('Anatomy')
END SUB
```

**參數與執行說明:**

- id="self" - 你的角色的serial。 CancelWaitTarget 刪除之前準備的答案。
- UseSkill 請求技能；他的伺服器瞄準器接收到一個準備好的目標。

### 透過數位 serial 選擇已知對象

```vb
# 透過數位 serial 選擇已知對象
#
# 準備一兩個連續的 serial 對伺服器目標的回應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # objectId - 範例 serial：替換為您的。這不是 graphic/type。
    # 這裡目標剛剛準備好。腳本的下一步應該呼叫一個操作
    # 真的很期待target。

    VAR objectId = 0x40001234
    IF UO.Exists(objectId) THEN
        UO.WaitTargetObject(objectId)
        UO.Print('Object target prepared')
    END IF
END SUB
```

**參數與執行說明:**

- objectId - 範例 serial：替換為您的。這不是 graphic/type。
- 這裡目標剛剛準備好。腳本中的下一步應該呼叫實際需要 target 的操作。

### 兩個視線：第一個物體和第二個物體

```vb
# 兩個視線：第一個物體和第二個物體
#
# 準備一兩個連續的 serial 對伺服器目標的回應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # source 和 destination 是 AddObject 的預定義名稱。 GetSerial 返回行
    # 適用於形狀 id1/id2。
    # 第一台伺服器瞄準器使用 first，第二台伺服器瞄準器使用 second。只適合兩人一起行動
    # 連續的景點；在採取另一個行動之前清除不必要的第二個目標。

    VAR first = UO.GetSerial('source')
    VAR second = UO.GetSerial('destination')
    IF UO.Exists(first) AND UO.Exists(second) THEN
        UO.CancelWaitTarget()
        UO.WaitTargetObject(first, second)
    END IF
END SUB
```

**參數與執行說明:**

- source 和 destination 是 AddObject 的預定義名稱。 GetSerial 傳回適合 id1/id2 形式的行。
- 第一台伺服器瞄準器使用 first，第二台伺服器瞄準器使用 second。僅適用於具有兩個連續瞄準鏡的動作；在採取另一個行動之前清除不必要的第二個目標。

---

[ru](API-UO-WaitTargetObject) · [en](API-UO-WaitTargetObject-en) · [uk](API-UO-WaitTargetObject-uk) · [de](API-UO-WaitTargetObject-de) · [fr](API-UO-WaitTargetObject-fr) · [it](API-UO-WaitTargetObject-it) · [es](API-UO-WaitTargetObject-es) · [zh-tw](API-UO-WaitTargetObject-zh-tw) · [ja](API-UO-WaitTargetObject-ja) · [ko](API-UO-WaitTargetObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
