# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

嘗試將文字寫入目前 gump 的 textentry。

## 完整語法

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## 參數

- `Value` — 透過 ToString 發送簡訊；儲存為已發送。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1、"textentry"、-1、Text(0))。 key=-1 不是普通的空索引：僅當現有欄位對應到 gump 實作中的此類 ID 時才可以寫入。
- 未來的gump不等待，不開啟prompt，也不註冊hook。如果沒有匹配字段，SetGumpValue 將顯示一條訊息。對於已知字段，使用帶有明確 ID/index 的 SetGump。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

嘗試將文字寫入目前 gump 的 textentry。

ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1、"textentry"、-1、Text(0))。 key=-1 不是普通的空索引：僅當現有欄位對應到 gump 實作中的此類 ID 時才可以寫入。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1、"textentry"、-1、Text(0))。 key=-1 不是普通的空索引：僅當現有欄位對應到 gump 實作中的此類 ID 時才可以寫入。

未來的gump不等待，不開啟prompt，也不註冊hook。如果沒有匹配字段，SetGumpValue 將顯示一條訊息。對於已知字段，使用帶有明確 ID/index 的 SetGump。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

未來的gump不等待，不開啟prompt，也不註冊hook。如果沒有匹配字段，SetGumpValue 將顯示一條訊息。對於已知字段，使用帶有明確 ID/index 的 SetGump。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TrySetGumpValueUnsafe`.

未來的gump不等待，不開啟prompt，也不註冊hook。如果沒有匹配字段，SetGumpValue 將顯示一條訊息。對於已知字段，使用帶有明確 ID/index 的 SetGump。


## 範例

### 直接來電

```vb
# 直接來電
#
# 嘗試將文字寫入目前 gump 的 textentry。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 嘗試將文字寫入目前 gump 的 textentry。

    # 嘗試將文字寫入目前 gump 的 textentry。
    UO.WaitTextEntry("Example")
End Sub
```

**參數與執行說明:**

- 嘗試將文字寫入目前 gump 的 textentry。

### 顯式選項

```vb
# 顯式選項
#
# 嘗試將文字寫入目前 gump 的 textentry。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1、"textentry"、-1、Text(0))。 key=-1 不是
    # 是正常的零索引：只有現有欄位可以寫入
    # 映射到 gump 實作中的此類 ID。

    # ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1、"textentry"、-1、Text(0))。 key=-1 不是普通的空索引：僅當現有欄位對應到 gump 實作中的此類 ID 時才可以寫入。
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**參數與執行說明:**

- ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1、"textentry"、-1、Text(0))。 key=-1 不是普通的空索引：僅當現有欄位對應到 gump 實作中的此類 ID 時才可以寫入。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 嘗試將文字寫入目前 gump 的 textentry。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 未來的gump不等待，不開啟prompt，也不註冊hook。如果沒有合適的領域，
    # SetGumpValue 顯示一則訊息。對於已知字段，使用帶有明確 ID/index 的 SetGump。

    # 未來的gump不等待，不開啟prompt，也不註冊hook。如果沒有匹配字段，SetGumpValue 將顯示一條訊息。對於已知字段，使用帶有明確 ID/index 的 SetGump。
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**參數與執行說明:**

- 未來的gump不等待，不開啟prompt，也不註冊hook。如果沒有匹配字段，SetGumpValue 將顯示一條訊息。對於已知字段，使用帶有明確 ID/index 的 SetGump。

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
