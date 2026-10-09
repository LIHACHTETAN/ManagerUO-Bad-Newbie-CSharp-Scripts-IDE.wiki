# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

要求運用美德。

## 完整語法

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## 參數

- `VirtueName` — 姓名 honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality 不區分大小寫，刪除尾隨空格，或者 decimal-文字 ID 1..8.

## 傳回值

Integer Boolean：1 - 透過 Send_InvokeVirtueRequest 發送的有效 ID 1..8; 0 - 未知名稱/無效 ID。這不是對伺服器效果的確認。

## 行為

- 名字匹配 ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 使用這個功能 int.TryParse，不是 0x 轉換。
- 團隊本身不設定後續目標或檢查美德點/可用性；這是由伺服器決定的。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

要求運用美德。

名字匹配 ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 使用這個功能 int.TryParse，不是 0x 轉換。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

名字匹配 ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 使用這個功能 int.TryParse，不是 0x 轉換。

Integer Boolean：1 - 透過 Send_InvokeVirtueRequest 發送的有效 ID 1..8; 0 - 未知名稱/無效 ID。這不是對伺服器效果的確認。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseVirtue`.

團隊本身不設定後續目標或檢查美德點/可用性；這是由伺服器決定的。


## 範例

### 直接來電

```vb
# 直接來電
#
# 要求運用美德。
#
# Integer Boolean：1 - 透過 Send_InvokeVirtueRequest 發送的有效 ID 1..8; 0—
# 未知名稱/無效 ID。這不是對伺服器效果的確認。

Sub Main()
    # 要求運用美德。

    # 要求運用美德。
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**參數與執行說明:**

- 要求運用美德。

### 顯式選項

```vb
# 顯式選項
#
# 要求運用美德。
#
# Integer Boolean：1 - 透過 Send_InvokeVirtueRequest 發送的有效 ID 1..8; 0—
# 未知名稱/無效 ID。這不是對伺服器效果的確認。

Sub Main()
    # 名字匹配 ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6,
    # Justice=7，Spirituality=8。 Numeric parsing 此函數使用int.TryParse，不是
    # 0x 轉換。

    # 名字匹配 ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 使用這個功能 int.TryParse，不是 0x 轉換。
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**參數與執行說明:**

- 名字匹配 ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 使用這個功能 int.TryParse，不是 0x 轉換。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 要求運用美德。
#
# Integer Boolean：1 - 透過 Send_InvokeVirtueRequest 發送的有效 ID 1..8; 0—
# 未知名稱/無效 ID。這不是對伺服器效果的確認。

Sub Main()
    # 團隊本身不設定後續目標或檢查美德點/可用性；這是
    # 定義伺服器。

    # 團隊本身不設定後續目標或檢查美德點/可用性；這是由伺服器決定的。
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**參數與執行說明:**

- 團隊本身不設定後續目標或檢查美德點/可用性；這是由伺服器決定的。

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
