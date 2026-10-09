# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求重新裝備上次保存的右手和左手物品。

## 完整語法

```text
UO.EquipLastWeapon() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- Bridge 儲存 _lastRightHand 和 _lastLeftHand。非零右serial被傳送到Equip(OneHanded)，非零左1被傳送到Equip(TwoHanded)。空條目將被跳過。這是兩個可能的請求，而不是伺服器確認的原子恢復。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

請求重新裝備上次保存的右手和左手物品。此階段稱為`EquipLastWeapon`。 Bridge 儲存 _lastRightHand 和 _lastLeftHand。非零右serial被傳送到Equip(OneHanded)，非零左1被傳送到Equip(TwoHanded)。空條目將被跳過。這是兩個可能的請求，而不是伺服器確認的原子恢復。

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

`EquipLastWeapon` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `EquipLastWeapon`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 恢復武器

```vb
# 恢復武器
#
# 請求重新裝備上次保存的右手和左手物品。
#
# Unit - 沒有回傳值。

SUB Main()
    # 僅使用已儲存的 bridge serial 牌。

    # 僅使用已儲存的 bridge serial 牌。
    UO.EquipLastWeapon()
END SUB
```

**參數與執行說明:**

- 僅使用已儲存的 bridge serial 牌。

### 如果有連接

```vb
# 如果有連接
#
# 請求重新裝備上次保存的右手和左手物品。
#
# Unit - 沒有回傳值。

SUB Main()
    # 連線測試在發送請求之前執行。

    # 連線測試在發送請求之前執行。
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**參數與執行說明:**

- 連線測試在發送請求之前執行。

### 恢復程式

```vb
# 恢復程式
#
# 請求重新裝備上次保存的右手和左手物品。
#
# Unit - 沒有回傳值。

SUB RestoreWeapons()
    # 不返回裝備確認。
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # 完全聲明的 helper 會導致恢復一組手。

    RestoreWeapons()
END SUB
```

**參數與執行說明:**

- 完全聲明的 helper 會導致恢復一組手。

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
