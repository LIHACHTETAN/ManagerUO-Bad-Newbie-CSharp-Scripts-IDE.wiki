# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

重複儲存的 legacy 指令 UO。

## 完整語法

```text
UO.UseRec() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和 typed 參數。無/無效條目 - 本機訊息，無操作。有效條目使用已儲存的名稱和參數來呼叫 ExecuteLegacyManualAlias。
- replayingLegacyAction 標誌可防止重播自身寫入，並由 finally 清除，即使出現錯誤也是如此。重複後條目不刪除：UseRec 可以再次呼叫。名稱/serial 根據保存的類型和當前世界進行解析。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。
- 記錄保留 Integer、Decimal、String、遞迴 Array 與 Unit 的參數種類。其他 Object 以 ToString 文字儲存；重播不會還原原本的物件或 handle。
- RecordedAction 是共用的設定檔狀態，但 recordNextLegacyAction/replayingLegacyAction 是此 InjectionApiUO 實例的 private 欄位。只有此實例會記錄自己的下一個 legacy 呼叫。其他腳本可清除或重播共用記錄，但不會消耗此實例的待記錄旗標。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

重複儲存的 legacy 指令 UO。

TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和 typed 參數。無/無效條目 - 本機訊息，無操作。有效條目使用已儲存的名稱和參數來呼叫 ExecuteLegacyManualAlias。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和 typed 參數。無/無效條目 - 本機訊息，無操作。有效條目使用已儲存的名稱和參數來呼叫 ExecuteLegacyManualAlias。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

記錄保留 Integer、Decimal、String、遞迴 Array 與 Unit 的參數種類。其他 Object 以 ToString 文字儲存；重播不會還原原本的物件或 handle。

記錄保留 Integer、Decimal、String、遞迴 Array 與 Unit 的參數種類。其他 Object 以 ToString 文字儲存；重播不會還原原本的物件或 handle。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SerializeRecordedValue`.

replayingLegacyAction 標誌可防止重播自身寫入，並由 finally 清除，即使出現錯誤也是如此。重複後條目不刪除：UseRec 可以再次呼叫。名稱/serial 根據保存的類型和當前世界進行解析。


## 範例

### 直接來電

```vb
# 直接來電
#
# 重複儲存的 legacy 指令 UO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 重複儲存的 legacy 指令 UO。

    # 重複儲存的 legacy 指令 UO。
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**參數與執行說明:**

- 重複儲存的 legacy 指令 UO。

### 顯式選項

```vb
# 顯式選項
#
# 重複儲存的 legacy 指令 UO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和 typed 參數。否/不正確
    # 條目 - 本機訊息，無操作。有效的條目調用
    # ExecuteLegacyManualAlias 已儲存名稱和參數。

    # TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和 typed 參數。無/無效條目 - 本機訊息，無操作。有效條目使用已儲存的名稱和參數來呼叫 ExecuteLegacyManualAlias。
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**參數與執行說明:**

- TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和 typed 參數。無/無效條目 - 本機訊息，無操作。有效條目使用已儲存的名稱和參數來呼叫 ExecuteLegacyManualAlias。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 重複儲存的 legacy 指令 UO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # replayingLegacyAction 標誌可保護重播不被寫入自身，並由 finally 清除，即使
    # 如果發生錯誤。該條目重複後不被刪除：UseRec 可以再次呼叫。姓名/serial
    # 根據保存的類型和當前世界來解決。

    # replayingLegacyAction 標誌可防止重播自身寫入，並由 finally 清除，即使出現錯誤也是如此。重複後條目不刪除：UseRec 可以再次呼叫。名稱/serial 根據保存的類型和當前世界進行解析。
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**參數與執行說明:**

- replayingLegacyAction 標誌可防止重播自身寫入，並由 finally 清除，即使出現錯誤也是如此。重複後條目不刪除：UseRec 可以再次呼叫。名稱/serial 根據保存的類型和當前世界進行解析。

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
