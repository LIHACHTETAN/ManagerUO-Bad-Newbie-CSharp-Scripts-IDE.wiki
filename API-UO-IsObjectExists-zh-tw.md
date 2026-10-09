# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查客戶端本地世界中是否存在未刪除的物件。

## 完整語法

```text
UO.IsObjectExists(ObjID:Any) -> Integer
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

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

檢查客戶端本地世界中是否存在未刪除的物件。

報名表：
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。

測試片段C#：
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. Exists

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

測試片段C#：
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Exists`.

Integer 1 - serial 現在解析為已載入的物品或 mobile。 Integer 0 - 用戶端未知物件、已刪除或未設定別名。這不是關於物件存在的伺服器回應：伺服器上可能存在可見區域之外的項目，並在此處給出 0。


## 範例

### 檢查背包是否可用

```vb
# 檢查背包是否可用
#
# 檢查客戶端本地世界中是否存在未刪除的物件。
#
# Integer 1 - serial 現在解析為已載入的物品或 mobile。 Integer 0 - 對象
# 客戶端未知、已刪除或未安裝別名。這不是關於存在的伺服器回應
# 對象：伺服器上可以存在可見區域之外的對象，此處給出 0。

SUB Main()
    # 參數 backpack 是您自己角色的背包 serial 的別名。
    # 1不代表背包裡的東西已經全部收到或已經打開。

    VAR present = UO.IsObjectExists('backpack')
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
# Integer 1 - serial 現在解析為已載入的物品或 mobile。 Integer 0 - 對象
# 客戶端未知、已刪除或未安裝別名。這不是關於存在的伺服器回應
# 對象：伺服器上可以存在可見區域之外的對象，此處給出 0。

SUB Main()
    # target儲存具體的serial。新值 lasttarget 不會取代它。
    # 暫停 500 毫秒後，物件可能會消失，因此會再次執行檢查。

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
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
# Integer 1 - serial 現在解析為已載入的物品或 mobile。 Integer 0 - 對象
# 客戶端未知、已刪除或未安裝別名。這不是關於存在的伺服器回應
# 對象：伺服器上可以存在可見區域之外的對象，此處給出 0。

SUB Main()
    # 即使沒有對象，GetSerial 將數位 1073746484 格式化為 0x40001234。
    # 只有下一次檢查才會報告該 serial 在當前本地世界中的存在。

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**參數與執行說明:**

- 即使沒有對象，GetSerial 將數位 1073746484 格式化為 0x40001234。
- 只有下一次檢查才會報告該 serial 在當前本地世界中的存在。

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
