# UO.GetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取項目的數字 graphic 或字元的 body。

## 完整語法

```text
UO.GetType(ObjID:Any) -> Any
```

## 參數

- `ObjID` — 強制 serial/ID 遊戲物件或字串別名 "self"、"backpack"、"lasttarget" 或名稱 AddObject。這不是 graphic/type 或 Basic 這樣的名稱。要閱讀自己，請明確傳遞 "self"；沒有論證就沒有形式。

## 傳回值

Integer - 物品的 graphic/type 或角色的 body，例如 0x0EED (3821) 代表金幣。如果未找到該對象，則傳回值 0。 GetType 不傳回 serial 或文字 "0x…"；字串形式由 GetGraphic 給出。

## 行為

- 此命令讀取客戶端的本機資料。它不發送target，也不更改伺服器上的物件。
- 數字0可能是有效的數據值。透過 Exists(serial) 檢查物件是否不存在，而不僅僅是透過其屬性值。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取項目的數字 graphic 或字元的 body。

報名表：
```text
UO.GetType(ObjID:Any) -> Any
```

此命令讀取客戶端的本機資料。它不會發送 target 並且不會更改伺服器上的物件。

測試片段C#：
```csharp
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetGraphics

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

數字0可能是有效的數據值。透過 Exists(serial) 檢查物件是否不存在，而不僅僅是透過其屬性值。

測試片段C#：
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGraphics`.

Integer - 物品的 graphic/type 或角色的 body，例如 0x0EED (3821) 代表金幣。如果未找到該對象，則傳回值 0。 GetType 不傳回 serial 或文字 "0x…"；字串形式由 GetGraphic 給出。


## 範例

### 將數字 type 與常數進行比較

```vb
# 將數字 type 與常數進行比較
#
# 讀取項目的數字 graphic 或字元的 body。
#
# Integer - 物品的 graphic/type 或角色的 body，例如 0x0EED (3821) 代表金幣。
# 如果未找到該對象，則傳回值 0。 GetType 不返回 serial 或文字 "0x…"；
# 字串形式由 GetGraphic 給出。

SUB Main()
    # ObjID="lastobject" - 特定物件的別名。
    # 0x0EED為graphic的個數；比較不會找出具有此類 serial 的物件。

    VAR graphic = UO.GetType('lastobject')
    IF graphic = 0x0EED THEN
        UO.Print('Gold graphic')
    END IF
END SUB
```

**參數與執行說明:**

- ObjID="lastobject" - 特定物件的別名。
- 0x0EED為graphic的個數；比較不會找出具有此類 serial 的物件。

### 獲得 type 你自己的背包

```vb
# 獲得 type 你自己的背包
#
# 讀取項目的數字 graphic 或字元的 body。
#
# Integer - 物品的 graphic/type 或角色的 body，例如 0x0EED (3821) 代表金幣。
# 如果未找到該對象，則傳回值 0。 GetType 不返回 serial 或文字 "0x…"；
# 字串形式由 GetGraphic 給出。

SUB Main()
    # ObjID="backpack" - 目前背包。
    # CStr 格式化傳回的數字以進行輸出。

    VAR graphic = UO.GetType('backpack')
    UO.Print('Backpack type: ' + CStr(graphic))
END SUB
```

**參數與執行說明:**

- ObjID="backpack" - 目前背包。
- CStr 格式化傳回的數字以進行輸出。

### 讀取 type 之前檢查物件是否存在

```vb
# 讀取 type 之前檢查物件是否存在
#
# 讀取項目的數字 graphic 或字元的 body。
#
# Integer - 物品的 graphic/type 或角色的 body，例如 0x0EED (3821) 代表金幣。
# 如果未找到該對象，則傳回值 0。 GetType 不返回 serial 或文字 "0x…"；
# 字串形式由 GetGraphic 給出。

SUB Main()
    # 在 Exists 之前檢查空字串 FindType。
    # Exists 返回布林值 1/0; GetType 返回數位 graphic。

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.Exists(item) THEN
            UO.Print('Type: ' + CStr(UO.GetType(item)))
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- 在 Exists 之前檢查空字串 FindType。
- Exists 返回布林值 1/0; GetType 返回數位 graphic。

---

[ru](API-UO-GetType) · [en](API-UO-GetType-en) · [uk](API-UO-GetType-uk) · [de](API-UO-GetType-de) · [fr](API-UO-GetType-fr) · [it](API-UO-GetType-it) · [es](API-UO-GetType-es) · [zh-tw](API-UO-GetType-zh-tw) · [ja](API-UO-GetType-ja) · [ko](API-UO-GetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
