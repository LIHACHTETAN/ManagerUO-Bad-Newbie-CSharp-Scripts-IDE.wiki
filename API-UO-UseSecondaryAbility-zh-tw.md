# UO.UseSecondaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

召喚額外的武器能力。

## 完整語法

```text
UO.UseSecondaryAbility() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
- GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

召喚額外的武器能力。

UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. UseSecondaryAbility

UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseSecondaryAbility`.

#### 3. UseSecondaryAbility

GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

專案來源: `src/ClassicUO.Client/Game/GameActions.cs`; 功能 `UseSecondaryAbility`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 召喚額外的武器能力。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 召喚額外的武器能力。

    # 召喚額外的武器能力。
    UO.UseSecondaryAbility()
End Sub
```

**參數與執行說明:**

- 召喚額外的武器能力。

### 顯式選項

```vb
# 顯式選項
#
# 召喚額外的武器能力。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。
    # 未返回驗收簽收；主動能力單獨檢查。

    # UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
    UO.Print(UO.GetWeaponAbilities())
    UO.UseSecondaryAbility()
End Sub
```

**參數與執行說明:**

- UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 召喚額外的武器能力。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.UseSecondaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-UseSecondaryAbility) · [en](API-UO-UseSecondaryAbility-en) · [uk](API-UO-UseSecondaryAbility-uk) · [de](API-UO-UseSecondaryAbility-de) · [fr](API-UO-UseSecondaryAbility-fr) · [it](API-UO-UseSecondaryAbility-it) · [es](API-UO-UseSecondaryAbility-es) · [zh-tw](API-UO-UseSecondaryAbility-zh-tw) · [ja](API-UO-UseSecondaryAbility-ja) · [ko](API-UO-UseSecondaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
