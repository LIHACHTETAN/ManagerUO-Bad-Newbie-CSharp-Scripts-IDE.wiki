# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正 ID。

## 完整語法

```text
UO.GetWeaponAbilities() -> Any
```

## 參數

沒有參數。

## 傳回值

Array 目前武器的正面 Integer ID 能力。高位標誌0x80被移除；零值被排除。沒有 Player - 空數組。

## 行為

- Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正 ID。傳回可用的 ID，而不是活動模式的事實，也不是名稱。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. GetWeaponAbilities

Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正 ID。

Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正 ID。傳回可用的 ID，而不是活動模式的事實，也不是名稱。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正 ID。傳回可用的 ID，而不是活動模式的事實，也不是名稱。

Array 目前武器的正面 Integer ID 能力。高位標誌0x80被移除；零值被排除。沒有 Player - 空數組。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetWeaponAbilities`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，將正 ID 儲存在
# 原始訂單。
#
# Array 目前武器的正面 Integer ID 能力。高位標誌0x80被移除；零
# 排除值。沒有 Player - 空數組。

Sub Main()
    # Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，將正 ID 儲存在
    # 原始訂單。

    # Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正 ID。
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**參數與執行說明:**

- Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正 ID。

### 顯式選項

```vb
# 顯式選項
#
# Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，將正 ID 儲存在
# 原始訂單。
#
# Array 目前武器的正面 Integer ID 能力。高位標誌0x80被移除；零
# 排除值。沒有 Player - 空數組。

Sub Main()
    # Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，將正 ID 儲存在
    # 原始訂單。傳回可用的 ID，而不是活動模式的事實，也不是名稱。

    # Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正 ID。傳回可用的 ID，而不是活動模式的事實，也不是名稱。
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**參數與執行說明:**

- Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正 ID。傳回可用的 ID，而不是活動模式的事實，也不是名稱。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，將正 ID 儲存在
# 原始訂單。
#
# Array 目前武器的正面 Integer ID 能力。高位標誌0x80被移除；零
# 排除值。沒有 Player - 空數組。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
