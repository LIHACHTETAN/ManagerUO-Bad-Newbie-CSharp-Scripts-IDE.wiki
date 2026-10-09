# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求當前武器可用的能力。

## 完整語法

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## 參數

- `abilityName` — 能力名稱為 Integer ID 1..AbilityData.Abilities.Length。名稱被標準化：僅以大寫形式儲存和比較字母/數字。數位文字表示 ID。
- `abilityId` — 能力名稱為 Integer ID 1..AbilityData.Abilities.Length。名稱被標準化：僅以大寫形式儲存和比較字母/數字。數位文字表示 ID。

## 傳回值

Integer Boolean: 1 — ID 與目前的主要/附加能力一致 Player 以及相應的 GameActions 被稱為； 0 - 不 Player, 未知 ID/名稱或能力不屬於目前武器。

## 行為

- 字串形式採用ResolveAbility；立即數字 bridge.UseAbility。 Bridge 掩蓋 0x80 的兩個當前能力並匹配 ID，然後召喚 UsePrimaryAbility 或 UseSecondaryAbility。
- 這是對本地請求的接受，而不是對點擊、mana 支出或伺服器啟動的確認。可用ID讀作GetWeaponAbilities，有效名稱為GetActiveAbility。
- GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. UseAbility

請求當前武器可用的能力。

字串形式採用ResolveAbility；立即數字 bridge.UseAbility。 Bridge 掩蓋 0x80 的兩個當前能力並匹配 ID，然後召喚 UsePrimaryAbility 或 UseSecondaryAbility。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UseAbility`.

#### 2. ResolveClassicUOAbilityId

字串形式採用ResolveAbility；立即數字 bridge.UseAbility。 Bridge 掩蓋 0x80 的兩個當前能力並匹配 ID，然後召喚 UsePrimaryAbility 或 UseSecondaryAbility。

這是對本地請求的接受，而不是對點擊、mana 支出或伺服器啟動的確認。可用ID讀作GetWeaponAbilities，有效名稱為GetActiveAbility。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ResolveClassicUOAbilityId`.

#### 3. UseAbility

這是對本地請求的接受，而不是對點擊、mana 支出或伺服器啟動的確認。可用ID讀作GetWeaponAbilities，有效名稱為GetActiveAbility。

Integer Boolean: 1 — ID 與目前的主要/附加能力一致 Player 以及相應的 GameActions 被稱為； 0 - 不 Player, 未知 ID/名稱或能力不屬於目前武器。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseAbility`.

#### 4. UsePrimaryAbility

GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

專案來源: `src/ClassicUO.Client/Game/GameActions.cs`; 功能 `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

GameActions 切換選取位元 0x80。已選取時，傳送能力 ID 0 並取消選取；否則先清除兩個選取位元，再傳送所選 ID 並在本機選取。重複呼叫可能停用能力。本機改變不代表攻擊成功或伺服器已確認。

專案來源: `src/ClassicUO.Client/Game/GameActions.cs`; 功能 `UseSecondaryAbility`.

這是對本地請求的接受，而不是對點擊、mana 支出或伺服器啟動的確認。可用ID讀作GetWeaponAbilities，有效名稱為GetActiveAbility。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求當前武器可用的能力。
#
# Integer Boolean：1 - ID 符合目前 Player 的主/次能力，並且
# 呼叫對應的GameActions；0 - 沒有 Player，未知 ID/姓名或能力
# 屬於當前武器。

Sub Main()
    # 請求當前武器可用的能力。

    # 請求當前武器可用的能力。
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**參數與執行說明:**

- 請求當前武器可用的能力。

### 顯式選項

```vb
# 顯式選項
#
# 請求當前武器可用的能力。
#
# Integer Boolean：1 - ID 符合目前 Player 的主/次能力，並且
# 呼叫對應的GameActions；0 - 沒有 Player，未知 ID/姓名或能力
# 屬於當前武器。

Sub Main()
    # 字串形式採用ResolveAbility；立即數字 bridge.UseAbility。 Bridge 口罩
    # 0x80 在兩個目前能力上並匹配 ID，然後呼叫 UsePrimaryAbility 或
    # UseSecondaryAbility.

    # 字串形式採用ResolveAbility；立即數字 bridge.UseAbility。 Bridge 掩蓋 0x80 的兩個當前能力並匹配 ID，然後召喚 UsePrimaryAbility 或 UseSecondaryAbility。
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**參數與執行說明:**

- 字串形式採用ResolveAbility；立即數字 bridge.UseAbility。 Bridge 掩蓋 0x80 的兩個當前能力並匹配 ID，然後召喚 UsePrimaryAbility 或 UseSecondaryAbility。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求當前武器可用的能力。
#
# Integer Boolean：1 - ID 符合目前 Player 的主/次能力，並且
# 呼叫對應的GameActions；0 - 沒有 Player，未知 ID/姓名或能力
# 屬於當前武器。

Sub Main()
    # 這是對本地請求的接受，而不是對點擊、mana 支出或啟動的確認
    # 伺服器。可用ID讀作GetWeaponAbilities，有效名稱為GetActiveAbility。

    # 這是對本地請求的接受，而不是對點擊、mana 支出或伺服器啟動的確認。可用ID讀作GetWeaponAbilities，有效名稱為GetActiveAbility。
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**參數與執行說明:**

- 這是對本地請求的接受，而不是對點擊、mana 支出或伺服器啟動的確認。可用ID讀作GetWeaponAbilities，有效名稱為GetActiveAbility。

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
