# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從本地已知物件讀取位元遮罩 Entity.Flags。

## 完整語法

```text
UO.GetFlags(id:Any) -> Integer
```

## 參數

- `id` — Serial 物件或支援的名稱 self/backpack/lasttarget/ 儲存的物件；runtime 允許使用數字字串和 0x 字串。

## 傳回值

Integer - 原廠 Entity.Flags。未知/缺失 Entity 返回 0；它是一個面具，而不是一個邏輯結果。

## 行為

- GetObject 解析鏈接，然後 bridge.World.Get 讀取遊戲流上的 Entity.Flags。空值可能意味著沒有標誌或沒有模型的物件； Exists 將這些情況分開。該命令不請求狀態更新。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetFlags

從本地已知物件讀取位元遮罩 Entity.Flags。此階段稱為`GetFlags`。 GetObject 解析鏈接，然後 bridge.World.Get 讀取遊戲流上的 Entity.Flags。空值可能意味著沒有標誌或沒有模型的物件； Exists 將這些情況分開。該命令不請求狀態更新。

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetFlags`.

#### 2. GetFlags

`GetFlags` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetFlags`.

外部指令的結果：Integer - 原始Entity.Flags。未知/缺失 Entity 返回 0；它是一個面具，而不是一個邏輯結果。


## 範例

### 標記自己

```vb
# 標記自己
#
# 從本地已知物件讀取位元遮罩 Entity.Flags。
#
# Integer - 原廠 Entity.Flags。未知/缺失 Entity 返回 0；它是一個面具，而不是一個邏輯結果。

SUB Main()
    # 顯示目前角色的遮罩。

    # 顯示目前角色的遮罩。
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**參數與執行說明:**

- 顯示目前角色的遮罩。

### 已知目標標誌

```vb
# 已知目標標誌
#
# 從本地已知物件讀取位元遮罩 Entity.Flags。
#
# Integer - 原廠 Entity.Flags。未知/缺失 Entity 返回 0；它是一個面具，而不是一個邏輯結果。

SUB Main()
    # Exists 檢查可區分遺失的型號。

    # Exists 檢查可區分遺失的型號。
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**參數與執行說明:**

- Exists 檢查可區分遺失的型號。

### 缺少serial

```vb
# 缺少serial
#
# 從本地已知物件讀取位元遮罩 Entity.Flags。
#
# Integer - 原廠 Entity.Flags。未知/缺失 Entity 返回 0；它是一個面具，而不是一個邏輯結果。

SUB Main()
    # 空的 serial 通常與 Entity 不匹配並返回 0。

    # 空的 serial 通常與 Entity 不匹配並返回 0。
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**參數與執行說明:**

- 空的 serial 通常與 Entity 不匹配並返回 0。

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
