# UO.UsePrimaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

召喚武器的主要能力。

## 完整語法

```text
UO.UsePrimaryAbility() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
- GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

召喚武器的主要能力。

UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. UsePrimaryAbility

UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UsePrimaryAbility`.

#### 3. UsePrimaryAbility

GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

專案來源: `src/ClassicUO.Client/Game/GameActions.cs`; 功能 `UsePrimaryAbility`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 召喚武器的主要能力。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 召喚武器的主要能力。

    # 召喚武器的主要能力。
    UO.UsePrimaryAbility()
End Sub
```

**參數與執行說明:**

- 召喚武器的主要能力。

### 顯式選項

```vb
# 顯式選項
#
# 召喚武器的主要能力。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。可退貨
    # 沒有接受的跡象；主動能力單獨檢查。

    # UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
    UO.Print(UO.GetWeaponAbilities())
    UO.UsePrimaryAbility()
End Sub
```

**參數與執行說明:**

- UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 召喚武器的主要能力。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.UsePrimaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-UsePrimaryAbility) · [en](API-UO-UsePrimaryAbility-en) · [uk](API-UO-UsePrimaryAbility-uk) · [de](API-UO-UsePrimaryAbility-de) · [fr](API-UO-UsePrimaryAbility-fr) · [it](API-UO-UsePrimaryAbility-it) · [es](API-UO-UsePrimaryAbility-es) · [zh-tw](API-UO-UsePrimaryAbility-zh-tw) · [ja](API-UO-UsePrimaryAbility-ja) · [ko](API-UO-UsePrimaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
