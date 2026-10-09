# UO.SetSeason

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

局部更改顯示的季節。

## 完整語法

```text
UO.SetSeason(season:Any) -> Unit
```

## 參數

- `season` — Integer：0..4;0以下/4以上的值僅限於最近的邊界。此號碼對應客戶端的enum Season。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.SetSeason 呼叫 _world.ChangeSeason((Season)clamp(season,0,4), -1)。這是客戶端世界的展示，而不是更改伺服器季節的請求。
- 伺服器資料稍後可能會再次改變季節。該命令不會更改地圖、伺服器天氣或日曆日期。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

局部更改顯示的季節。

Bridge.SetSeason 呼叫 _world.ChangeSeason((Season)clamp(season,0,4), -1)。這是客戶端世界的展示，而不是更改伺服器季節的請求。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. SetSeason

Bridge.SetSeason 呼叫 _world.ChangeSeason((Season)clamp(season,0,4), -1)。這是客戶端世界的展示，而不是更改伺服器季節的請求。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetSeason`.

伺服器資料稍後可能會再次改變季節。該命令不會更改地圖、伺服器天氣或日曆日期。


## 範例

### 直接來電

```vb
# 直接來電
#
# 局部更改顯示的季節。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 局部更改顯示的季節。

    # 局部更改顯示的季節。
    UO.SetSeason(0)
End Sub
```

**參數與執行說明:**

- 局部更改顯示的季節。

### 顯式選項

```vb
# 顯式選項
#
# 局部更改顯示的季節。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.SetSeason 呼叫 _world.ChangeSeason((Season)clamp(season,0,4), -1)。這是一個展示
    # 客戶端的世界，而不是更改伺服器季節的請求。

    # Bridge.SetSeason 呼叫 _world.ChangeSeason((Season)clamp(season,0,4), -1)。這是客戶端世界的展示，而不是更改伺服器季節的請求。
    UO.SetSeason(4)
End Sub
```

**參數與執行說明:**

- Bridge.SetSeason 呼叫 _world.ChangeSeason((Season)clamp(season,0,4), -1)。這是客戶端世界的展示，而不是更改伺服器季節的請求。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 局部更改顯示的季節。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 伺服器資料稍後可能會再次改變季節。該命令不會更改地圖或伺服器天氣
    # 或日曆日期。

    # 伺服器資料稍後可能會再次改變季節。該命令不會更改地圖、伺服器天氣或日曆日期。
    UO.SetSeason(99)
    UO.Print("Season clamped to 4")
End Sub
```

**參數與執行說明:**

- 伺服器資料稍後可能會再次改變季節。該命令不會更改地圖、伺服器天氣或日曆日期。

---

[ru](API-UO-SetSeason) · [en](API-UO-SetSeason-en) · [uk](API-UO-SetSeason-uk) · [de](API-UO-SetSeason-de) · [fr](API-UO-SetSeason-fr) · [it](API-UO-SetSeason-it) · [es](API-UO-SetSeason-es) · [zh-tw](API-UO-SetSeason-zh-tw) · [ja](API-UO-SetSeason-ja) · [ko](API-UO-SetSeason-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
