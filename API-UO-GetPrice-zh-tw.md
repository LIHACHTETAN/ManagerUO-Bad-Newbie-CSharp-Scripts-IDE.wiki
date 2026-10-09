# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取 serial 專案的客戶端已知 Item.Price。

## 完整語法

```text
UO.GetPrice(ObjID:Any) -> Any
```

## 參數

- `ObjID` — Serial 物件或支援的名稱 self/backpack/lasttarget/ 儲存的物件；runtime 允許使用數字字串和 0x 字串。

## 傳回值

Integer - uint Item.Price 到 int 的 unchecked 轉換。缺少物品給出 0；高於 2147483647 的價格顯示為負 int。

## 行為

- 該團隊不請求供應商提案。該值取決於客戶端先前收到的資料。零可以表示未知/零價格或缺少商品；要檢查對象，請使用 Exists。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

讀取 serial 專案的客戶端已知 Item.Price。此階段稱為`GetPrice`。該團隊不請求供應商提案。該值取決於客戶端先前收到的資料。零可以表示未知/零價格或缺少商品；要檢查對象，請使用 Exists。

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetPrice

`GetPrice` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetPrice`.

外部指令的結果：Integer - unchecked - uint Item.Price 到 int 的轉換。缺少物品給出 0；高於 2147483647 的價格顯示為負 int。


## 範例

### 所選商品的價格

```vb
# 所選商品的價格
#
# 讀取 serial 專案的客戶端已知 Item.Price。
#
# Integer - uint Item.Price 到 int 的 unchecked 轉換。缺少物品給出 0；高於 2147483647 的價格顯示為負 int。

SUB Main()
    # 結果被快取為Item.Price。

    # 結果被快取為Item.Price。
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**參數與執行說明:**

- 結果被快取為Item.Price。

### 零serial

```vb
# 零serial
#
# 讀取 serial 專案的客戶端已知 Item.Price。
#
# Integer - uint Item.Price 到 int 的 unchecked 轉換。缺少物品給出 0；高於 2147483647 的價格顯示為負 int。

SUB Main()
    # 缺少的物品為 0。

    # 缺少的物品為 0。
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**參數與執行說明:**

- 缺少的物品為 0。

### 價格快照

```vb
# 價格快照
#
# 讀取 serial 專案的客戶端已知 Item.Price。
#
# Integer - uint Item.Price 到 int 的 unchecked 轉換。缺少物品給出 0；高於 2147483647 的價格顯示為負 int。

SUB Main()
    # 只有新的呼叫才會重新讀取模型；暫停本身並不要求代價。

    # 只有新的呼叫才會重新讀取模型；暫停本身並不要求代價。
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**參數與執行說明:**

- 只有新的呼叫才會重新讀取模型；暫停本身並不要求代價。

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
