# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

僅建立或修改本機客戶端專案。

## 完整語法

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## 參數

- `type` — 強制 graphic 1..65535；透過 ResolveType 未命名 type：此 legacy 分支使用 Arg/Integer。
- `serial` — 可選項目 serial。 0（預設）從0x7FFEFFFF周圍的本地範圍分配一個空閒的ID；明確的 item serial 可以匹配已載入的項目並更改其本地模型。
- `count` — 數量可選，預設1。非正數變成1；最大65535。
- `color` — 可選hue，預設0；僅限於0..65535。
- `x` — 可選世界座標，預設self；負數使用 self，然後將自己限制為 0..65535。 Z 始終是目前的 Player.Z。
- `y` — 可選世界座標，預設self；負數使用 self，然後將自己限制為 0..65535。 Z 始終是目前的 Player.Z。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- CreateFakeItem 需要 Player 並且可以接受 graphic/item serial. GetOrCreateItem 返回本地模型；如果它在容器中，則刪除連接。任命 ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false 和 IsMulti=false.
- Legacy 指令丟棄回傳的 serial。當 0 顯示錯誤訊息。伺服器不創建物品：此操作不提供真實物品、戰利品或轉讓權。例如，保留 serial=0。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

僅建立或修改本機客戶端專案。

CreateFakeItem 需要 Player 並且可以接受 graphic/item serial. GetOrCreateItem 返回本地模型；如果它在容器中，則刪除連接。任命 ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false 和 IsMulti=false.

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem 需要 Player 並且可以接受 graphic/item serial. GetOrCreateItem 返回本地模型；如果它在容器中，則刪除連接。任命 ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false 和 IsMulti=false.

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CreateFakeItem`.

Legacy 指令丟棄回傳的 serial。當 0 顯示錯誤訊息。伺服器不創建物品：此操作不提供真實物品、戰利品或轉讓權。例如，保留 serial=0。


## 範例

### 直接來電

```vb
# 直接來電
#
# 僅建立或修改本機客戶端專案。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅建立或修改本機客戶端專案。

    # 僅建立或修改本機客戶端專案。
    UO.MakeFakeItem(0x0E21)
End Sub
```

**參數與執行說明:**

- 僅建立或修改本機客戶端專案。

### 顯式選項

```vb
# 顯式選項
#
# 僅建立或修改本機客戶端專案。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # CreateFakeItem 需要 Player 和有效的 graphic/item serial。 GetOrCreateItem返回
    # 本地模型；如果它在容器中，則刪除連接。分配 ground container 0xFFFFFFFF，
    # graphic/amount/hue/X/Y/Z、Layer.Invalid、AllowedToDraw=true、IsDamageable=false 和
    # IsMulti=false.

    # CreateFakeItem 需要 Player 並且可以接受 graphic/item serial. GetOrCreateItem 返回本地模型；如果它在容器中，則刪除連接。任命 ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false 和 IsMulti=false.
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**參數與執行說明:**

- CreateFakeItem 需要 Player 並且可以接受 graphic/item serial. GetOrCreateItem 返回本地模型；如果它在容器中，則刪除連接。任命 ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false 和 IsMulti=false.

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 僅建立或修改本機客戶端專案。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Legacy 指令丟棄回傳的 serial。當0顯示錯誤訊息。伺服器
    # 物品不創造：此操作不提供實際的物品、戰利品或攜帶權。對於
    # 例如，保留 serial=0。

    # Legacy 指令丟棄回傳的 serial。當 0 顯示錯誤訊息。伺服器不創建物品：此操作不提供真實物品、戰利品或轉讓權。例如，保留 serial=0。
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**參數與執行說明:**

- Legacy 指令丟棄回傳的 serial。當 0 顯示錯誤訊息。伺服器不創建物品：此操作不提供真實物品、戰利品或轉讓權。例如，保留 serial=0。

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
