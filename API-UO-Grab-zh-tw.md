# UO.Grab

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將項目傳輸到指定/接收容器，或開啟項目選擇。

## 完整語法

```text
UO.Grab() -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(id:Any) -> Integer
```

## 參數

- `id` — Serial/專案別名。沒有參數，互動式選擇就開始了；透過一個參數，該項目的單位恰好為 1。
- `item` — Serial/專案別名。沒有參數，互動式選擇就開始了；透過一個參數，該項目的單位恰好為 1。
- `ObjID` — Serial/專案別名。沒有參數，互動式選擇就開始了；透過一個參數，該項目的單位恰好為 1。
- `amount` — 在 2..4 形式中，數量是第一個參數，然後是 item。 0表示依照MoveItem規則的整個堆疊；請勿更改 Grab(item) 形式的訂單。
- `Count` — 在 2..4 形式中，數量是第一個參數，然後是 item。 0表示依照MoveItem規則的整個堆疊；請勿更改 Grab(item) 形式的訂單。
- `container` — 僅形式 3/4：顯式賦值。沒有它 - state.ReceivingContainer，如果 >0，否則 backpack。目的地中的self/my/backpack 這幾行表示背包；ground——接地。
- `timeout` — 只有4的形式，毫秒。發送至CompactMoveItem等待確認；座標 ground 取自 self，容器 - 0xFFFF/0xFFFF/0。

## 傳回值

Integer Boolean：1－接受互動選擇，或依照選擇的形式接受/確認轉帳；0 - 失敗/沒有適當的項目。無爭議結果並不意味著該項目已被轉移。

## 行為

- CompactGrab 保留歷史形式 Grab(item)=1 單位。沒有 timeout 的表單使用 CompactMoveItem 而不強制確認等待；timeout 的形式指定 wait=true。
- Serial 0 立即給出 0。未解決/不適當的物件由 MoveItem 進一步檢查。伺服器規則、stack amount 和目前容器影響結果。三/四個參數不是 drop 座標。
- amount<=0 要求整疊。使用 timeout 時，負值變成 0，但至少檢查一次本機狀態；輪詢間等待 10 ms。部分搬移檢查來源數量減少，整疊搬移檢查目的地及地面 X/Y/Z。這是世界狀態觀察，不是配對的新協定確認；已符合的狀態可能立即成功。逾時傳回 0，即使請求可能已送出。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. CompactGrab

將項目傳輸到指定/接收容器，或開啟項目選擇。

CompactGrab 保留歷史形式 Grab(item)=1 單位。沒有 timeout 的表單使用 CompactMoveItem 而不強制確認等待；timeout 的形式指定 wait=true。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CompactGrab`.

#### 2. CompactMoveItem

CompactGrab 保留歷史形式 Grab(item)=1 單位。沒有 timeout 的表單使用 CompactMoveItem 而不強制確認等待；timeout 的形式指定 wait=true。

Serial 0 立即給出 0。未解決/不適當的物件由 MoveItem 進一步檢查。伺服器規則、stack amount 和目前容器影響結果。三/四個參數不是 drop 座標。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CompactMoveItem`.

#### 3. RequestInteractiveGrabTarget

Serial 0 立即給出 0。未解決/不適當的物件由 MoveItem 進一步檢查。伺服器規則、stack amount 和目前容器影響結果。三/四個參數不是 drop 座標。

Integer Boolean：1－接受互動選擇，或依照選擇的形式接受/確認轉帳；0 - 失敗/沒有適當的項目。無爭議結果並不意味著該項目已被轉移。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequestInteractiveGrabTarget`.

#### 4. WaitForMoveConfirmation

amount<=0 要求整疊。使用 timeout 時，負值變成 0，但至少檢查一次本機狀態；輪詢間等待 10 ms。部分搬移檢查來源數量減少，整疊搬移檢查目的地及地面 X/Y/Z。這是世界狀態觀察，不是配對的新協定確認；已符合的狀態可能立即成功。逾時傳回 0，即使請求可能已送出。

amount<=0 要求整疊。使用 timeout 時，負值變成 0，但至少檢查一次本機狀態；輪詢間等待 10 ms。部分搬移檢查來源數量減少，整疊搬移檢查目的地及地面 X/Y/Z。這是世界狀態觀察，不是配對的新協定確認；已符合的狀態可能立即成功。逾時傳回 0，即使請求可能已送出。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitForMoveConfirmation`.

Serial 0 立即給出 0。未解決/不適當的物件由 MoveItem 進一步檢查。伺服器規則、stack amount 和目前容器影響結果。三/四個參數不是 drop 座標。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將項目傳輸到指定/接收容器，或開啟項目選擇。
#
# Integer Boolean：1 - 接受互動選擇，或根據傳輸接受/確認
# 選定的表格； 0 - 失敗/沒有適當的項目。不確定的結果並不意味著
# 該項目已被轉移。

Sub Main()
    # 將項目傳輸到指定/接收容器，或開啟項目選擇。

    # 將項目傳輸到指定/接收容器，或開啟項目選擇。
    Dim accepted = UO.Grab()
    UO.Print(accepted)
End Sub
```

**參數與執行說明:**

- 將項目傳輸到指定/接收容器，或開啟項目選擇。

### 顯式選項

```vb
# 顯式選項
#
# 將項目傳輸到指定/接收容器，或開啟項目選擇。
#
# Integer Boolean：1 - 接受互動選擇，或根據傳輸接受/確認
# 選定的表格； 0 - 失敗/沒有適當的項目。不確定的結果並不意味著
# 該項目已被轉移。

Sub Main()
    # CompactGrab 保留歷史形式 Grab(item)=1 單位。不使用 timeout 的表格
    # CompactMoveItem 無須強制等待確認；timeout 的形式指定 wait=true。

    # CompactGrab 保留歷史形式 Grab(item)=1 單位。沒有 timeout 的表單使用 CompactMoveItem 而不強制確認等待；timeout 的形式指定 wait=true。
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab("lastobject"))
    End If
End Sub
```

**參數與執行說明:**

- CompactGrab 保留歷史形式 Grab(item)=1 單位。沒有 timeout 的表單使用 CompactMoveItem 而不強制確認等待；timeout 的形式指定 wait=true。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將項目傳輸到指定/接收容器，或開啟項目選擇。
#
# Integer Boolean：1 - 接受互動選擇，或根據傳輸接受/確認
# 選定的表格； 0 - 失敗/沒有適當的項目。不確定的結果並不意味著
# 該項目已被轉移。

Sub Main()
    # Serial 0 立即給出 0。未解決/不適當的物件由 MoveItem 進一步檢查。
    # 伺服器規則、stack、amount 和目前容器會影響結果。三/四個參數
    # 不是 drop 座標。

    # Serial 0 立即給出 0。未解決/不適當的物件由 MoveItem 進一步檢查。伺服器規則、stack amount 和目前容器影響結果。三/四個參數不是 drop 座標。
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab(0, "lastobject", "backpack", 2000))
    End If
End Sub
```

**參數與執行說明:**

- Serial 0 立即給出 0。未解決/不適當的物件由 MoveItem 進一步檢查。伺服器規則、stack amount 和目前容器影響結果。三/四個參數不是 drop 座標。

---

[ru](API-UO-Grab) · [en](API-UO-Grab-en) · [uk](API-UO-Grab-uk) · [de](API-UO-Grab-de) · [fr](API-UO-Grab-fr) · [it](API-UO-Grab-it) · [es](API-UO-Grab-es) · [zh-tw](API-UO-Grab-zh-tw) · [ja](API-UO-Grab-ja) · [ko](API-UO-Grab-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
