# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

沿著 serial 轉移一個特定的物品/堆疊：捕獲並放入容器或地面上。

## 完整語法

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

## 參數

- `id` — Serial 特定項目/字元：數字， hex/十進位字串， self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `item` — Serial 特定項目/字元：數字， hex/十進位字串， self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `amount` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制 MassMove 的不是堆疊數量。預設0。
- `targetContainer` — Serial 容器或套件名稱 AddObject；backpack/self/my 選配背包，receiving/catchbag - SetCatchBag，以及不含背包。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 在解析到正確的容器時有效。 ground或0明確選擇陸地；-1是先前的背包選擇器。未知或未指定的名稱會在捕獲項目之前導致錯誤。如果沒有目的地參數，則使用背包。
- `container` — Serial 容器或套件名稱 AddObject；backpack/self/my 選配背包，receiving/catchbag - SetCatchBag，以及不含背包。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 在解析到正確的容器時有效。 ground或0明確選擇陸地；-1是先前的背包選擇器。未知或未指定的名稱會在捕獲項目之前導致錯誤。如果沒有目的地參數，則使用背包。
- `x` — 在 Gump 中使用容器 - X，預設為 65535（自動）。地面-世界X，預設角色X。
- `y` — Y 在阿甘或世界 Y；貨櫃預設為 65535，陸地預設為 Y 字元。
- `z` — 高度，預設為容器中的 0 或地面上角色的 Z。
- `timeout` — 第七個參數：最大等待時間，單位為毫秒，預設1000；負值等於 0。僅與第八個waitConfirmation=true一起使用。
- `waitConfirmation` — 第八個參數：true/1 包括對世界中觀察到的變化的期望；false/0（預設）返回發送請求的結果。

## 傳回值

Integer 1——用戶端接受捕獲並重置請求；0 - 請求無法完成。當 waitConfirmation=true 時，該單元還需要容器/座標的可觀察變化或原始堆疊的減少。這不是新堆疊的serial，也不是傳輸的items 的數量。伺服器可能會拒絕操作。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 支援從 1 到 8 的所有參數長度。當指定 x 時，您可以省略 y/z：對於它們，套用所描述的預設值。
- 已知的目標名稱在捕獲之前已解析。明確用於土地用途ground/0；名稱中的拼字錯誤不應將物品丟到地板上。
- 該物品可以放在箱子、袋子或背包中：ground 將目的地設置在地面上，無論原始容器如何。第一個參數指定物品本身的 serial，而不是箱子或 type。球隊自行鏟斷；無需先用滑鼠抓取該項目。
- 當 DropCheckCoord 啟用時，超過兩個電池的轉儲到地面將被拒絕。伺服器還檢查空間的可用性。 X/Y - 映射單元格，而不是甘普像素； Z — 所選曲面的高度，包括負數。對於容器來說，X/Y 仍然意味著其口內的一個位置。
- 等待確認使用客戶端世界的狀態：對於部分堆疊 - 數量減少，對於整體 - 一個容器，對於地面另一個 X/Y/Z。在容器內，阿甘的確切位置並沒有被這個期望所證實；堆疊消失/合併會使驗證變得複雜。
- 這不是對個體 transaction ID 的確認。如果該物品已經在同一個容器中，則匹配該容器並不能證明阿甘中的新移動。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. MoveItem

沿著 serial 轉移一個特定的物品/堆疊：捕獲並放入容器或地面上。

報名表：
```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

支援從 1 到 8 的所有參數長度。當指定 x 時，您可以省略 y/z：對於它們，套用所描述的預設值。

測試片段C#：
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `MoveItem`.

#### 2. MoveItem

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

已知的目標名稱在捕獲之前已解析。明確用於土地用途ground/0；名稱中的拼字錯誤不應將物品丟到地板上。

測試片段C#：
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `MoveItem`.

#### 3. MoveItem

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

該物品可以放在箱子、袋子或背包中：ground 將目的地設置在地面上，無論原始容器如何。第一個參數指定物品本身的 serial，而不是箱子或 type。球隊自行鏟斷；無需先用滑鼠抓取該項目。

測試片段C#：
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `MoveItem`.

#### 4. MoveItem

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

當 DropCheckCoord 打開時，超過兩個電池的傾倒到地面將被拒絕。伺服器還檢查空間的可用性。 X/Y - 映射單元格，而不是甘普像素； Z — 所選曲面的高度，包括負數。對於容器來說，X/Y 仍然意味著其口內的一個位置。

測試片段C#：
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `MoveItem`.

#### 5. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

等待確認使用客戶端世界的狀態：對於部分堆疊 - 數量減少，對於整體 - 一個容器，對於地面另一個 X/Y/Z。在容器內，阿甘的確切位置並沒有被這個期望所證實；堆疊消失/合併會使驗證變得複雜。

測試片段C#：
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 6. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這不是對個體 transaction ID 的確認。如果該物品已經在同一個容器中，則匹配該容器並不能證明阿甘中的新移動。

測試片段C#：
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 7. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這不是對個體 transaction ID 的確認。如果該物品已經在同一個容器中，則匹配該容器並不能證明阿甘中的新移動。

測試片段C#：
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 8. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這不是對個體 transaction ID 的確認。如果該物品已經在同一個容器中，則匹配該容器並不能證明阿甘中的新移動。

測試片段C#：
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 9. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這不是對個體 transaction ID 的確認。如果該物品已經在同一個容器中，則匹配該容器並不能證明阿甘中的新移動。

測試片段C#：
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

Integer 1——用戶端接受捕獲並重置請求；0 - 請求無法完成。當 waitConfirmation=true 時，該單元還需要容器/座標的可觀察變化或原始堆疊的減少。這不是新堆疊的serial，也不是傳輸的items 的數量。伺服器可能會拒絕操作。


## 範例

### 背包裡的全部物品

```vb
# 背包裡的全部物品
#
# 沿著 serial 轉移一個特定的物品/堆疊：捕獲並放入容器或地面上。
#
# Integer 1——用戶端接受捕獲並重置請求；0 - 請求無法完成。當
# waitConfirmation=true 單位另外需要可觀察到的變化
# 容器/座標或減少原始堆疊。這不是新堆疊的 serial 也不是數字
# 轉items。伺服器可能會拒絕操作。

SUB Main()
    # loot——名稱AddObject；amount 不存在且等於 0，用途 - 背包。
    # 傳輸一個項目/堆疊，而不是給定類型的所有項目。

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**參數與執行說明:**

- loot——名稱AddObject；amount 不存在且等於 0，用途 - 背包。
- 傳輸一個項目/堆疊，而不是給定類型的所有項目。

### 部分堆疊至特定寶箱位置

```vb
# 部分堆疊至特定寶箱位置
#
# 沿著 serial 轉移一個特定的物品/堆疊：捕獲並放入容器或地面上。
#
# Integer 1——用戶端接受捕獲並重置請求；0 - 請求無法完成。當
# waitConfirmation=true 單位另外需要可觀察到的變化
# 容器/座標或減少原始堆疊。這不是新堆疊的 serial 也不是數字
# 轉items。伺服器可能會拒絕操作。

SUB Main()
    # amount=10 一堆單元， chest — 容器名稱， x/y=60/70 在阿甘內， z=0.
    # 數量沒有MassMove採用的「十疊」值。

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**參數與執行說明:**

- amount=10 一堆單元， chest — 容器名稱， x/y=60/70 在阿甘內， z=0.
- 數量沒有MassMove採用的「十疊」值。

### 角色下方的地面

```vb
# 角色下方的地面
#
# 沿著 serial 轉移一個特定的物品/堆疊：捕獲並放入容器或地面上。
#
# Integer 1——用戶端接受捕獲並重置請求；0 - 請求無法完成。當
# waitConfirmation=true 單位另外需要可觀察到的變化
# 容器/座標或減少原始堆疊。這不是新堆疊的 serial 也不是數字
# 轉items。伺服器可能會拒絕操作。

SUB Main()
    # ground明確選擇土地；缺少的 X/Y/Z 取自角色。
    # 對於另一個點，傳遞其世界座標，同時考慮範圍和 DropCheckCoord。

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**參數與執行說明:**

- ground明確選擇土地；缺少的 X/Y/Z 取自角色。
- 對於另一個點，傳遞其世界座標，同時考慮範圍和 DropCheckCoord。

### 從胸部到角色旁邊的地面

```vb
# 從胸部到角色旁邊的地面
#
# 沿著 serial 轉移一個特定的物品/堆疊：捕獲並放入容器或地面上。
#
# Integer 1——用戶端接受捕獲並重置請求；0 - 請求無法完成。當
# waitConfirmation=true 單位另外需要可觀察到的變化
# 容器/座標或減少原始堆疊。這不是新堆疊的 serial 也不是數字
# 轉items。伺服器可能會拒絕操作。

SUB Main()
    # ground_item - 將所選項目的 serial 保存在打開的箱子中。原廠寶箱
    # 不作為單獨的參數傳遞。 amount=0 佔用整個堆疊；例如，10 最多需要 10 個
    # 該堆疊的單位。
    # ground明確選擇了土地。 x/y - 沿著 X 的每個單元的絕對單元座標
    # 性格； z 取自角色，適用於相鄰表面處於相同高度的情況。開
    # 樓梯、桌子或其他地板，設定所需表面的實際 Z。
    # sent=1表示客戶端發送請求；如果沒有第八個參數，則無法進行伺服器確認
    # 預計。值0表示請求失敗。這是 1/0 的檢查，所以
    # 有效 sent = TRUE 和 sent = FALSE。
    # 要直接在腳下重置，UO.MoveItem('ground_item', 0, 'ground') 就足夠了：全部
    # 將從角色中獲取三個座標。要放置在箱子內，請指定而不是 ground
    # serial/胸部名稱和阿甘座標。

    ' Select the item inside the open chest, not the chest itself.
    UO.AddObject('ground_item')
    ' World tile coordinates; use the actual height of the destination surface.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    ' amount=0 moves the complete stack. No preceding Drag is needed.
    VAR sent = UO.MoveItem('ground_item', 0, 'ground', x, y, z)
    IF sent = 1 THEN
        UO.Print('Ground move request sent')
    ELSE
        UO.Print('Ground move request was not sent')
    END IF
END SUB
```

**參數與執行說明:**

- ground_item - 將所選項目的 serial 保存在打開的箱子中。原始箱子不作為單獨的參數傳遞。 amount=0 佔用整個堆疊；例如，10 將佔用該堆疊最多 10 個單元。
- ground明確選擇了土地。 x/y - 絕對單元格座標從字元沿著 X 的一個單元格； z 取自角色，適用於相鄰表面處於相同高度的情況。在樓梯、桌子或其他地板上，設定所需表面的實際 Z。
- sent=1表示客戶端發送請求；如果沒有第八個參數，則不需要伺服器確認。值0表示請求失敗。這是 1/0 檢查，因此 sent = TRUE 和 sent = FALSE 有效。
- 要直接落在你的腳下，UO.MoveItem('ground_item', 0, 'ground') 就足夠了：所有三個座標都將從角色中獲取。要將其放置在箱子內，請指定 serial/箱子的名稱及其口的座標，而不是 ground。

### 請求可觀察的確認

```vb
# 請求可觀察的確認
#
# 沿著 serial 轉移一個特定的物品/堆疊：捕獲並放入容器或地面上。
#
# Integer 1——用戶端接受捕獲並重置請求；0 - 請求無法完成。當
# waitConfirmation=true 單位另外需要可觀察到的變化
# 容器/座標或減少原始堆疊。這不是新堆疊的 serial 也不是數字
# 轉items。伺服器可能會拒絕操作。

SUB Main()
    # 使用 timeout=1500 ms 因為 waitConfirmation=TRUE。 x/y=-1－自動放置。
    # 0 可能表示已發送的請求已逾時。切勿盲目重複轉帳；第一
    # 檢查該項目的當前狀況。

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**參數與執行說明:**

- 使用 timeout=1500 ms 因為 waitConfirmation=TRUE。 x/y=-1－自動放置。
- 0 可能表示已發送的請求已逾時。切勿盲目重複轉帳；請先檢查該物品的當前狀況。

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
