# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

取消/設定預期目標或傳送明確 target 封包。

## 完整語法

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## 參數

- `object` — 一個參數：serial/alias 透過 WaitTargetObject 設定。無參數 - CancelTarget。
- `targetKey` — 在 2/7 形式中，參數 Integer ID target 請求，通常是 UO.TargetID()。它是直接發送到資料包的，不是keypress。
- `target` — 形式 2：serial/別名或 "lasttile"。形式7：serial物件；"ground" 離開 serial=0。
- `targetType` — 僅形式7：協定類型target，通常為0對象，1 tile。簡化為byte。
- `type` — 僅限 7 形式：graphic 和 tile/未知物體的世界座標；graphic/X/Y 減少為 ushort，Z 減少為 sbyte。對於已知的 entity，bridge 將其替換為實際欄位 entity。
- `x` — 僅限 7 形式：graphic 和 tile/未知物體的世界座標；graphic/X/Y 減少為 ushort，Z 減少為 sbyte。對於已知的 entity，bridge 將其替換為實際欄位 entity。
- `y` — 僅限 7 形式：graphic 和 tile/未知物體的世界座標；graphic/X/Y 減少為 ushort，Z 減少為 sbyte。對於已知的 entity，bridge 將其替換為實際欄位 entity。
- `z` — 僅限 7 形式：graphic 和 tile/未知物體的世界座標；graphic/X/Y 減少為 ushort，Z 減少為 sbyte。對於已知的 entity，bridge 將其替換為實際欄位 entity。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 沒有/只有一個參數的表單轉到 ExecuteLegacyManualAlias 並管理佇列。 2/7 形式直接呼叫 Target 並傳送 Send_TargetObject，而不是下一個目標的佇列。
- 以2 "lasttile"的形式取儲存的tile目標的graphic/X/Y/Z；它的缺席會顯示一則訊息。未知的物件別名也會顯示一則訊息。表單 7 與 targetType=0 嘗試解析 serial；其他類型留下serial=0。
- Bridge.Target 不檢查活動的 cursor/targetKey 匹配；透過目前的ID。請勿使用先前請求中的舊 key。該調用不會等待伺服器接受。
- 明確的 2/7 參數格式直接傳送封包：負 serial 變成 0，targetKey 轉成 uint；此路徑不清除本機目標游標或佇列，也不更新 TicksTarget。TargetToObject/TargetToTile 對目前游標使用另一條路徑。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

取消/設定預期目標或傳送明確 target 封包。

沒有/只有一個參數的表單轉到 ExecuteLegacyManualAlias 並管理佇列。 2/7 形式直接呼叫 Target 並傳送 Send_TargetObject，而不是下一個目標的佇列。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. Target

沒有/只有一個參數的表單轉到 ExecuteLegacyManualAlias 並管理佇列。 2/7 形式直接呼叫 Target 並傳送 Send_TargetObject，而不是下一個目標的佇列。

以2 "lasttile"的形式取儲存的tile目標的graphic/X/Y/Z；它的缺席會顯示一則訊息。未知的物件別名也會顯示一則訊息。表單 7 與 targetType=0 嘗試解析 serial；其他類型留下serial=0。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Target`.

#### 3. Target

以2 "lasttile"的形式取儲存的tile目標的graphic/X/Y/Z；它的缺席會顯示一則訊息。未知的物件別名也會顯示一則訊息。表單 7 與 targetType=0 嘗試解析 serial；其他類型留下serial=0。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Target`.

Bridge.Target 不檢查活動的 cursor/targetKey 匹配；透過目前的ID。請勿使用先前請求中的舊 key。該調用不會等待伺服器接受。


## 範例

### 直接來電

```vb
# 直接來電
#
# 取消/設定預期目標或傳送明確 target 封包。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 取消/設定預期目標或傳送明確 target 封包。

    # 取消/設定預期目標或傳送明確 target 封包。
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**參數與執行說明:**

- 取消/設定預期目標或傳送明確 target 封包。

### 顯式選項

```vb
# 顯式選項
#
# 取消/設定預期目標或傳送明確 target 封包。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 沒有/只有一個參數的表單轉到 ExecuteLegacyManualAlias 並管理佇列。形式 2/7
    # 直接呼叫Target並傳送Send_TargetObject，而不是下一個目標的佇列。

    # 沒有/只有一個參數的表單轉到 ExecuteLegacyManualAlias 並管理佇列。 2/7 形式直接呼叫 Target 並傳送 Send_TargetObject，而不是下一個目標的佇列。
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**參數與執行說明:**

- 沒有/只有一個參數的表單轉到 ExecuteLegacyManualAlias 並管理佇列。 2/7 形式直接呼叫 Target 並傳送 Send_TargetObject，而不是下一個目標的佇列。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 取消/設定預期目標或傳送明確 target 封包。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.Target 不檢查活動的 cursor/targetKey 匹配；透過目前的ID。不
    # 使用先前請求中的舊 key。該調用不會等待伺服器接受。

    # Bridge.Target 不檢查活動的 cursor/targetKey 匹配；透過目前的ID。請勿使用先前請求中的舊 key。該調用不會等待伺服器接受。
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**參數與執行說明:**

- Bridge.Target 不檢查活動的 cursor/targetKey 匹配；透過目前的ID。請勿使用先前請求中的舊 key。該調用不會等待伺服器接受。

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
