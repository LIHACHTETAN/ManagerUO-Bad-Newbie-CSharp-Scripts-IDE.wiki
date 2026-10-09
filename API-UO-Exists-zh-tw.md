# UO.Exists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查客戶端本地世界中是否存在未刪除的物件。

## 完整語法

```text
UO.Exists(id:Integer) -> Integer
UO.Exists(id:String) -> Integer
```

## 參數

- `id` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。
- `ObjID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。

## 傳回值

Integer 1 - serial 現在解析為已載入的物品或 mobile。 Integer 0 - 用戶端未知物件、已刪除或未設定別名。這不是關於物件存在的伺服器回應：伺服器上可能存在可見區域之外的項目，並在此處給出 0。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Exists

檢查客戶端本地世界中是否存在未刪除的物件。讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

```csharp
public int Exists(string id) => Exists(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Exists`.

#### 2. Exists

`Exists` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Exists`。

```csharp
public int Exists(int id) => bridge.Exists(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Exists`.

#### 3. Exists

`Exists` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Exists`.

外部指令摘要：Integer 1 - serial 現在解析為已載入專案或 mobile。 Integer 0 - 用戶端未知物件、已刪除或未設定別名。這不是關於物件存在的伺服器回應：伺服器上可能存在可見區域之外的項目，並在此處給出 0。


## 範例

### 檢查背包是否可用

```vb
# 檢查背包是否可用
#
# 檢查客戶端本地世界中是否存在未刪除的物件。
#
# Integer 1 - serial 現在解析為已載入的物品或 mobile。 Integer 0 -
# 用戶端未知物件、已刪除或未設定別名。這不是關於物件存在的伺服器回應：伺服器上可能存在可見區域之外的項目，並在此處給出 0。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # 參數 backpack 是您自己角色的背包 serial 的別名。
    # 1不代表背包裡的東西已經全部收到或已經打開。

    # 參數 backpack 是您自己角色的背包 serial 的別名。
    VAR present = UO.Exists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- 參數 backpack 是您自己角色的背包 serial 的別名。
- 1不代表背包裡的東西已經全部收到或已經打開。

### 重新檢查已儲存的serial

```vb
# 重新檢查已儲存的serial
#
# 檢查客戶端本地世界中是否存在未刪除的物件。
#
# Integer 1 - serial 現在解析為已載入的物品或 mobile。 Integer 0 -
# 用戶端未知物件、已刪除或未設定別名。這不是關於物件存在的伺服器回應：伺服器上可能存在可見區域之外的項目，並在此處給出 0。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # target儲存具體的serial。新值 lasttarget 不會取代它。
    # 暫停 500 毫秒後，物件可能會消失，因此會再次執行檢查。

    # target儲存具體的serial。新值 lasttarget 不會取代它。
    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.Exists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**參數與執行說明:**

- target儲存具體的serial。新值 lasttarget 不會取代它。
- 暫停 500 毫秒後，物件可能會消失，因此會再次執行檢查。

### 區分 ID 格式和物件的存在

```vb
# 區分 ID 格式和物件的存在
#
# 檢查客戶端本地世界中是否存在未刪除的物件。
#
# Integer 1 - serial 現在解析為已載入的物品或 mobile。 Integer 0 -
# 用戶端未知物件、已刪除或未設定別名。這不是關於物件存在的伺服器回應：伺服器上可能存在可見區域之外的項目，並在此處給出 0。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # 即使沒有對象，GetSerial 將數位 1073746484 格式化為 0x40001234。
    # 只有下一次檢查才會報告該 serial 在當前本地世界中的存在。

    # 即使沒有對象，GetSerial 將數位 1073746484 格式化為 0x40001234。
    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.Exists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**參數與執行說明:**

- 即使沒有對象，GetSerial 將數位 1073746484 格式化為 0x40001234。
- 只有下一次檢查才會報告該 serial 在當前本地世界中的存在。

---

[ru](API-UO-Exists) · [en](API-UO-Exists-en) · [uk](API-UO-Exists-uk) · [de](API-UO-Exists-de) · [fr](API-UO-Exists-fr) · [it](API-UO-Exists-it) · [es](API-UO-Exists-es) · [zh-tw](API-UO-Exists-zh-tw) · [ja](API-UO-Exists-ja) · [ko](API-UO-Exists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
