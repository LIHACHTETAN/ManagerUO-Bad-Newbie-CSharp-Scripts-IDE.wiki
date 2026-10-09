# UO.IsYellowHits

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查黃色生命條標誌 mobile。

## 完整語法

```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

## 參數

- `id` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。參數是必需的；為自己傳遞 self.
- `ObjID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。參數是必需的；為自己傳遞 self.
- `MobID` — 必需的 serial/ID 具體對象： Integer, hex- 字串或別名 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 或姓名 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;沒有新的 target 該命令打不開。參數是必需的；為自己傳遞 self.

## 傳回值

Integer 1 - 載入的mobile具有IsYellowHits屬性。 Integer 0 - 屬性遺失，物件不是 mobile、未知或已刪除。這是伺服器/相容標誌，而不是 IDE 主題顏色或 HP 數量。沒有標誌並不證明存在漏洞：伺服器可能會以不同的方式指示保護。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。
- 這是伺服器/相容標誌，而不是 IDE 主題顏色或 HP 數量。沒有標誌並不證明存在漏洞：伺服器可能會以不同的方式指示保護。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

檢查黃色生命條標誌 mobile。

報名表：
```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。

測試片段C#：
```csharp
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetYellowBar

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

測試片段C#：
```csharp
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetYellowBar`.

Integer 1 - 載入的mobile具有IsYellowHits屬性。 Integer 0 - 屬性遺失，物件不是 mobile、未知或已刪除。這是伺服器/相容標誌，而不是 IDE 主題顏色或 HP 數量。沒有標誌並不證明存在漏洞：伺服器可能會以不同的方式指示保護。


## 範例

### 檢查一下自己的狀況

```vb
# 檢查一下自己的狀況
#
# 檢查黃色生命條標誌 mobile。
#
# Integer 1 - 載入的mobile具有IsYellowHits屬性。 Integer 0 - 無符號，
# 該物件不是 mobile、未知或已刪除。這是伺服器/相容標誌，而不是顏色
# 主題 IDE 而不是數量 HP。沒有標誌並不能證明有漏洞：伺服器可以
# 指定不同的保護。

SUB Main()
    # self 論證顯然選擇了它的特徵。 state - 僅 1/0。
    # 這是伺服器/相容標誌，而不是 IDE 主題顏色或 HP 數量。無旗幟
    # 證明漏洞：伺服器可能會以不同的方式指示保護。

    VAR state = UO.IsYellowHits('self')
    VAR hp = UO.GetHP('self')
    UO.Print('Yellow flag: ' + STR(state))
    UO.Print('Known HP: ' + STR(hp))
END SUB
```

**參數與執行說明:**

- self 論證顯然選擇了它的特徵。 state - 僅 1/0。
- 這是伺服器/相容標誌，而不是 IDE 主題顏色或 HP 數量。沒有標誌並不證明存在漏洞：伺服器可能會以不同的方式指示保護。

### 檢查選定的mobile

```vb
# 檢查選定的mobile
#
# 檢查黃色生命條標誌 mobile。
#
# Integer 1 - 載入的mobile具有IsYellowHits屬性。 Integer 0 - 無符號，
# 該物件不是 mobile、未知或已刪除。這是伺服器/相容標誌，而不是顏色
# 主題 IDE 而不是數量 HP。沒有標誌並不能證明有漏洞：伺服器可以
# 指定不同的保護。

SUB Main()
    # IsNpc 排除項目和未知物體。 target 保存一個 serial，不是實時鏈接
    # 到不斷變化的lasttarget。
    # 結果引用欄位 IsYellowHits。資料接收後才更新
    # 客戶端對應的狀態。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsYellowHits(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**參數與執行說明:**

- IsNpc 排除項目和未知物體。 target 儲存一個 serial，而不是指向不斷變化的 lasttarget 的即時連結。
- 結果引用欄位 IsYellowHits。僅在客戶端收到適當的狀態後才會更新資料。

### 比較暫停前後的狀態

```vb
# 比較暫停前後的狀態
#
# 檢查黃色生命條標誌 mobile。
#
# Integer 1 - 載入的mobile具有IsYellowHits屬性。 Integer 0 - 無符號，
# 該物件不是 mobile、未知或已刪除。這是伺服器/相容標誌，而不是顏色
# 主題 IDE 而不是數量 HP。沒有標誌並不能證明有漏洞：伺服器可以
# 指定不同的保護。

SUB Main()
    # WAIT(500) — 暫停（以毫秒為單位）。之後，單獨檢查mobile是否仍然存在。
    # 比較兩張照片。中間的變化可能會被遺漏且不連續
    # 訂閱伺服器事件。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsYellowHits(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsYellowHits(target)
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

[ru](API-UO-IsYellowHits) · [en](API-UO-IsYellowHits-en) · [uk](API-UO-IsYellowHits-uk) · [de](API-UO-IsYellowHits-de) · [fr](API-UO-IsYellowHits-fr) · [it](API-UO-IsYellowHits-it) · [es](API-UO-IsYellowHits-es) · [zh-tw](API-UO-IsYellowHits-zh-tw) · [ja](API-UO-IsYellowHits-ja) · [ko](API-UO-IsYellowHits-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
