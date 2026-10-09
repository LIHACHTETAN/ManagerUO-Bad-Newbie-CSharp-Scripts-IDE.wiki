# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查mobile的戰鬥姿態。

## 完整語法

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## 參數

- `id` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。參數是必需的；為自己傳遞 self.
- `ObjID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。參數是必需的；為自己傳遞 self.
- `MobID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。參數是必需的；為自己傳遞 self.

## 傳回值

Integer 1 - 載入的mobile具有InWarMode屬性。 Integer 0 - 屬性遺失，物件不是 mobile、未知或已刪除。不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。
- 不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

檢查mobile的戰鬥姿態。

報名表：
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。

測試片段C#：
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. WarMode

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

測試片段C#：
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WarMode`.

#### 3. WarMode

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

測試片段C#：
```csharp
public int WarMode() => bridge.WarMode();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WarMode`.

#### 4. IsWarMode

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

測試片段C#：
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsWarMode`.

#### 5. WarMode

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

測試片段C#：
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WarMode`.

#### 6. WarMode

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

測試片段C#：
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WarMode`.

Integer 1 - 載入的mobile具有InWarMode屬性。 Integer 0 - 屬性遺失，物件不是 mobile、未知或已刪除。不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。


## 範例

### 檢查一下自己的狀況

```vb
# 檢查一下自己的狀況
#
# 檢查mobile的戰鬥姿態。
#
# Integer 1 - 載入的mobile具有InWarMode屬性。 Integer 0 - 無符號，
# 該物件不是 mobile、未知或已刪除。沒有告訴角色正在攻擊誰或
# 開啟戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

SUB Main()
    # self 論證顯然選擇了它的特徵。 state - 僅 1/0。
    # 不會告訴您角色正在攻擊誰或打開戰鬥模式。讀別人的模式
    # 受從伺服器接收的資料的限制。

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**參數與執行說明:**

- self 論證顯然選擇了它的特徵。 state - 僅 1/0。
- 不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

### 檢查選定的mobile

```vb
# 檢查選定的mobile
#
# 檢查mobile的戰鬥姿態。
#
# Integer 1 - 載入的mobile具有InWarMode屬性。 Integer 0 - 無符號，
# 該物件不是 mobile、未知或已刪除。沒有告訴角色正在攻擊誰或
# 開啟戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

SUB Main()
    # IsNpc 排除項目和未知物體。 target 保存一個 serial，不是實時鏈接
    # 到不斷變化的lasttarget。
    # 結果引用欄位 InWarMode。資料接收後才更新
    # 客戶端對應的狀態。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**參數與執行說明:**

- IsNpc 排除項目和未知物體。 target 儲存一個 serial，而不是指向不斷變化的 lasttarget 的即時連結。
- 結果引用欄位 InWarMode。僅在客戶端收到適當的狀態後才會更新資料。

### 比較暫停前後的狀態

```vb
# 比較暫停前後的狀態
#
# 檢查mobile的戰鬥姿態。
#
# Integer 1 - 載入的mobile具有InWarMode屬性。 Integer 0 - 無符號，
# 該物件不是 mobile、未知或已刪除。沒有告訴角色正在攻擊誰或
# 開啟戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

SUB Main()
    # WAIT(500) — 暫停（以毫秒為單位）。之後，單獨檢查mobile是否仍然存在。
    # 比較兩張照片。中間的變化可能會被遺漏且不連續
    # 訂閱伺服器事件。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- WAIT(500) — 暫停（以毫秒為單位）。之後，單獨檢查mobile是否仍然存在。
- 比較兩張照片。可能會錯過中間的更改，並且這不是對伺服器事件的連續訂閱。

---

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
