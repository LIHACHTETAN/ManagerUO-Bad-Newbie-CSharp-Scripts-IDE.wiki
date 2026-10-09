# UO.LoadHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

載入已儲存的巨集和熱鍵。

## 完整語法

```text
UO.LoadHotkeys() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- LoadHotkeys 透過 Invoke 呼叫 _world.Macros.Load。當前巨集表被本機設定檔資料取代。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

載入已儲存的巨集和熱鍵。

LoadHotkeys 透過 Invoke 呼叫 _world.Macros.Load。當前巨集表被本機設定檔資料取代。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. LoadHotkeys

LoadHotkeys 透過 Invoke 呼叫 _world.Macros.Load。當前巨集表被本機設定檔資料取代。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `LoadHotkeys`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 載入已儲存的巨集和熱鍵。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 載入已儲存的巨集和熱鍵。

    # 載入已儲存的巨集和熱鍵。
    UO.LoadHotkeys()
End Sub
```

**參數與執行說明:**

- 載入已儲存的巨集和熱鍵。

### 顯式選項

```vb
# 顯式選項
#
# 載入已儲存的巨集和熱鍵。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # LoadHotkeys 透過 Invoke 呼叫 _world.Macros.Load。當前宏表被替換
    # 本地設定檔資料。

    # LoadHotkeys 透過 Invoke 呼叫 _world.Macros.Load。當前巨集表被本機設定檔資料取代。
    UO.Print(UO.ProfileName())
    UO.LoadHotkeys()
End Sub
```

**參數與執行說明:**

- LoadHotkeys 透過 Invoke 呼叫 _world.Macros.Load。當前巨集表被本機設定檔資料取代。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 載入已儲存的巨集和熱鍵。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.LoadHotkeys()
    UO.Print("Macros loaded")
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-LoadHotkeys) · [en](API-UO-LoadHotkeys-en) · [uk](API-UO-LoadHotkeys-uk) · [de](API-UO-LoadHotkeys-de) · [fr](API-UO-LoadHotkeys-fr) · [it](API-UO-LoadHotkeys-it) · [es](API-UO-LoadHotkeys-es) · [zh-tw](API-UO-LoadHotkeys-zh-tw) · [ja](API-UO-LoadHotkeys-ja) · [ko](API-UO-LoadHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
