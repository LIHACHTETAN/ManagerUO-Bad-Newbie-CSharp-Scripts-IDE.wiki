# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

更改是否允許隊伍成員從屍體上移除物品。

## 完整語法

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## 參數

- `Value` — 0 關閉；任何非零整數包括。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- PartyCanLoot 本地設定 Party.CanLoot 並呼叫 RequestPartyLootState(enabled)。非零 Value 導通，0 關斷。伺服器仍然檢查規則。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

更改是否允許隊伍成員從屍體上移除物品。

PartyCanLoot 本地設定 Party.CanLoot 並呼叫 RequestPartyLootState(enabled)。非零 Value 導通，0 關斷。伺服器仍然檢查規則。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot 本地設定 Party.CanLoot 並呼叫 RequestPartyLootState(enabled)。非零 Value 導通，0 關斷。伺服器仍然檢查規則。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PartyCanLoot`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 更改是否允許隊伍成員從屍體上移除物品。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 更改是否允許隊伍成員從屍體上移除物品。

    # 更改是否允許隊伍成員從屍體上移除物品。
    UO.PartyCanLootMe(1)
End Sub
```

**參數與執行說明:**

- 更改是否允許隊伍成員從屍體上移除物品。

### 顯式選項

```vb
# 顯式選項
#
# 更改是否允許隊伍成員從屍體上移除物品。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # PartyCanLoot 本地設定 Party.CanLoot 並呼叫 RequestPartyLootState(enabled)。
    # 非零 Value 導通，0 截止。伺服器仍然檢查規則。

    # PartyCanLoot 本地設定 Party.CanLoot 並呼叫 RequestPartyLootState(enabled)。非零 Value 導通，0 關斷。伺服器仍然檢查規則。
    UO.PartyCanLootMe(0)
End Sub
```

**參數與執行說明:**

- PartyCanLoot 本地設定 Party.CanLoot 並呼叫 RequestPartyLootState(enabled)。非零 Value 導通，0 關斷。伺服器仍然檢查規則。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 更改是否允許隊伍成員從屍體上移除物品。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode 作為單獨的參數傳遞
    UO.PartyCanLootMe(mode)
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
