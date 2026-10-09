# UO.Morph

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

局部更改目前字元的 graphic。

## 完整語法

```text
UO.Morph(type:Integer) -> Unit
UO.Morph(type:String) -> Unit
```

## 參數

- `type` — Integer body graphic 或由 ResolveType 解析的字串 type。 0 恢復第一個 Morph 期間保存的 graphic；非零數減少為 ushort。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.Morph 沒有 Player 不會改變任何東西。第一個呼叫儲存 _originalGraphic，然後分配 Player.Graphic。即使 Player 缺失，Runtime 也會更新 ticksAnim=Timer。
- 這是本地外觀，而不是伺服器改造或種族/可用技能的變化。 ushort 以外的值不會被該 bridge 函數檢查，而是轉換為 16 位元。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Morph

局部更改目前字元的 graphic。

Bridge.Morph 沒有 Player 不會改變任何東西。第一個呼叫儲存 _originalGraphic，然後分配 Player.Graphic。即使 Player 缺失，Runtime 也會更新 ticksAnim=Timer。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Morph`.

#### 2. Morph

Bridge.Morph 沒有 Player 不會改變任何東西。第一個呼叫儲存 _originalGraphic，然後分配 Player.Graphic。即使 Player 缺失，Runtime 也會更新 ticksAnim=Timer。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Morph`.

這是本地外觀，而不是伺服器改造或種族/可用技能的變化。 ushort 以外的值不會被該 bridge 函數檢查，而是轉換為 16 位元。


## 範例

### 直接來電

```vb
# 直接來電
#
# 局部更改目前字元的 graphic。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 局部更改目前字元的 graphic。

    # 局部更改目前字元的 graphic。
    UO.Morph("0x0190")
End Sub
```

**參數與執行說明:**

- 局部更改目前字元的 graphic。

### 顯式選項

```vb
# 顯式選項
#
# 局部更改目前字元的 graphic。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.Morph 沒有 Player 不會改變任何東西。第一次呼叫時儲存_originalGraphic，然後
    # 分配 Player.Graphic。即使 Player 缺失，Runtime 也會更新 ticksAnim=Timer。

    # Bridge.Morph 沒有 Player 不會改變任何東西。第一個呼叫儲存 _originalGraphic，然後分配 Player.Graphic。即使 Player 缺失，Runtime 也會更新 ticksAnim=Timer。
    UO.Morph(0)
End Sub
```

**參數與執行說明:**

- Bridge.Morph 沒有 Player 不會改變任何東西。第一個呼叫儲存 _originalGraphic，然後分配 Player.Graphic。即使 Player 缺失，Runtime 也會更新 ticksAnim=Timer。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 局部更改目前字元的 graphic。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 這是本地外觀，而不是伺服器改造或種族/可用技能的變化。
    # bridge 函數不會檢查 ushort 以外的值，而是將其轉換為 16 位元。

    # 這是本地外觀，而不是伺服器改造或種族/可用技能的變化。 ushort 以外的值不會被該 bridge 函數檢查，而是轉換為 16 位元。
    UO.Morph("0x0190")
    UO.Wait(500)
    UO.Morph(0)
End Sub
```

**參數與執行說明:**

- 這是本地外觀，而不是伺服器改造或種族/可用技能的變化。 ushort 以外的值不會被該 bridge 函數檢查，而是轉換為 16 位元。

---

[ru](API-UO-Morph) · [en](API-UO-Morph-en) · [uk](API-UO-Morph-uk) · [de](API-UO-Morph-de) · [fr](API-UO-Morph-fr) · [it](API-UO-Morph-it) · [es](API-UO-Morph-es) · [zh-tw](API-UO-Morph-zh-tw) · [ja](API-UO-Morph-ja) · [ko](API-UO-Morph-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
