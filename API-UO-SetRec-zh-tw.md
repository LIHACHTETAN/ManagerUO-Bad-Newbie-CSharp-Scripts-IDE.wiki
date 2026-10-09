# UO.SetRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

準備記錄下一個 legacy 指令 UO。

## 完整語法

```text
UO.SetRec() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 清零 state.RecordedAction 並設定 recordNextLegacyAction=true。下次呼叫相同的 legacy-dispatcher（SetRec/UseRec 除外）時，會在執行指令之前先序列化名稱和參數，然後清除標誌。
- 這不會記錄所有滑鼠操作、任何 UO getters 或伺服器事件。僅重複支援的 legacy-dispatcher 的一個指令。舊的保存會立即被刪除。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。
- 記錄保留 Integer、Decimal、String、遞迴 Array 與 Unit 的參數種類。其他 Object 以 ToString 文字儲存；重播不會還原原本的物件或 handle。
- RecordedAction 是共用的設定檔狀態，但 recordNextLegacyAction/replayingLegacyAction 是此 InjectionApiUO 實例的 private 欄位。只有此實例會記錄自己的下一個 legacy 呼叫。其他腳本可清除或重播共用記錄，但不會消耗此實例的待記錄旗標。
- 只註冊完全不帶參數的 SetRec()。它立即清除 RecordedAction，因此此實例記錄後續 legacy 操作前，remain() 傳回 0；啟用待記錄狀態不會建立已儲存操作。remain() 只讀取、不消耗待記錄旗標。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

準備記錄下一個 legacy 指令 UO。

ExecuteLegacyManualAlias 清零 state.RecordedAction 並設定 recordNextLegacyAction=true。下次呼叫相同的 legacy-dispatcher（SetRec/UseRec 除外）時，會在執行指令之前先序列化名稱和參數，然後清除標誌。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. SerializeRecordedLegacyAction

ExecuteLegacyManualAlias 清零 state.RecordedAction 並設定 recordNextLegacyAction=true。下次呼叫相同的 legacy-dispatcher（SetRec/UseRec 除外）時，會在執行指令之前先序列化名稱和參數，然後清除標誌。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SerializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

記錄保留 Integer、Decimal、String、遞迴 Array 與 Unit 的參數種類。其他 Object 以 ToString 文字儲存；重播不會還原原本的物件或 handle。

記錄保留 Integer、Decimal、String、遞迴 Array 與 Unit 的參數種類。其他 Object 以 ToString 文字儲存；重播不會還原原本的物件或 handle。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SerializeRecordedValue`.

#### 4. RecordedActionRemain

只註冊完全不帶參數的 SetRec()。它立即清除 RecordedAction，因此此實例記錄後續 legacy 操作前，remain() 傳回 0；啟用待記錄狀態不會建立已儲存操作。remain() 只讀取、不消耗待記錄旗標。

只註冊完全不帶參數的 SetRec()。它立即清除 RecordedAction，因此此實例記錄後續 legacy 操作前，remain() 傳回 0；啟用待記錄狀態不會建立已儲存操作。remain() 只讀取、不消耗待記錄旗標。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `RecordedActionRemain`.

這不會記錄所有滑鼠操作、任何 UO getters 或伺服器事件。僅重複支援的 legacy-dispatcher 的一個指令。舊的保存會立即被刪除。


## 範例

### 直接來電

```vb
# 直接來電
#
# 準備記錄下一個 legacy 指令 UO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 準備記錄下一個 legacy 指令 UO。

    # 準備記錄下一個 legacy 指令 UO。
    UO.SetRec()
    UO.Light(15)
End Sub
```

**參數與執行說明:**

- 準備記錄下一個 legacy 指令 UO。

### 顯式選項

```vb
# 顯式選項
#
# 準備記錄下一個 legacy 指令 UO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 清零 state.RecordedAction 並設定 recordNextLegacyAction=true。
    # 下一次調用相同的 legacy-dispatcher（SetRec/UseRec 除外）將名稱和參數序列化為
    # 執行命令，然後清除標誌。

    # ExecuteLegacyManualAlias 清零 state.RecordedAction 並設定 recordNextLegacyAction=true。下次呼叫相同的 legacy-dispatcher（SetRec/UseRec 除外）時，會在執行指令之前先序列化名稱和參數，然後清除標誌。
    UO.SetRec()
    UO.Sound(0x0040)
    UO.UseRec()
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 清零 state.RecordedAction 並設定 recordNextLegacyAction=true。下次呼叫相同的 legacy-dispatcher（SetRec/UseRec 除外）時，會在執行指令之前先序列化名稱和參數，然後清除標誌。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 準備記錄下一個 legacy 指令 UO。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 這不會記錄所有滑鼠操作、任何 UO getters 或伺服器事件。僅重複
    # legacy-dispatcher 支援一條指令。舊的保存會立即被刪除。

    # 這不會記錄所有滑鼠操作、任何 UO getters 或伺服器事件。僅重複支援的 legacy-dispatcher 的一個指令。舊的保存會立即被刪除。
    UO.SetRec()
    UO.TextPrint("This is not a legacy recording route")
    UO.Light(15)
    UO.UseRec()
End Sub
```

**參數與執行說明:**

- 這不會記錄所有滑鼠操作、任何 UO getters 或伺服器事件。僅重複支援的 legacy-dispatcher 的一個指令。舊的保存會立即被刪除。

---

[ru](API-UO-SetRec) · [en](API-UO-SetRec-en) · [uk](API-UO-SetRec-uk) · [de](API-UO-SetRec-de) · [fr](API-UO-SetRec-fr) · [it](API-UO-SetRec-it) · [es](API-UO-SetRec-es) · [zh-tw](API-UO-SetRec-zh-tw) · [ja](API-UO-SetRec-ja) · [ko](API-UO-SetRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
