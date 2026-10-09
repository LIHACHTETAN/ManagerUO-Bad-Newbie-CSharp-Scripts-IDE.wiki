# UO.RenameMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求更改角色/寵物名稱。

## 完整語法

```text
UO.RenameMobile(MobID:Any, NewName:Any) -> Unit
```

## 參數

- `mobile` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `MobID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `newName` — 透過 ToString 發送簡訊；儲存為已發送。
- `NewName` — 透過 ToString 發送簡訊；儲存為已發送。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 順序是serial，然後是新名稱。 Bridge.RenameMobile 呼叫 GameActions.Rename(serial, name)。 API不檢查CanChangeName，也不改變本地Name本身。
- 伺服器檢查重命名的權限。對於寵物，先檢查MobileCanBeRenamed；該請求並不保證該名稱被接受。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求更改角色/寵物名稱。

順序是serial，然後是新名稱。 Bridge.RenameMobile 呼叫 GameActions.Rename(serial, name)。 API不檢查CanChangeName，也不改變本地Name本身。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. RenameMobile

順序是serial，然後是新名稱。 Bridge.RenameMobile 呼叫 GameActions.Rename(serial, name)。 API不檢查CanChangeName，也不改變本地Name本身。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RenameMobile`.

伺服器檢查重命名的權限。對於寵物，先檢查MobileCanBeRenamed；該請求並不保證該名稱被接受。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求更改角色/寵物名稱。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求更改角色/寵物名稱。

    # 請求更改角色/寵物名稱。
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Companion")
    End If
End Sub
```

**參數與執行說明:**

- 請求更改角色/寵物名稱。

### 顯式選項

```vb
# 顯式選項
#
# 請求更改角色/寵物名稱。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 順序是serial，然後是新名稱。 Bridge.RenameMobile 呼叫 GameActions.Rename(serial,
    # name）。 API不檢查CanChangeName，也不改變本地Name本身。

    # 順序是serial，然後是新名稱。 Bridge.RenameMobile 呼叫 GameActions.Rename(serial, name)。 API不檢查CanChangeName，也不改變本地Name本身。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Guardian")
    End If
End Sub
```

**參數與執行說明:**

- 順序是serial，然後是新名稱。 Bridge.RenameMobile 呼叫 GameActions.Rename(serial, name)。 API不檢查CanChangeName，也不改變本地Name本身。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求更改角色/寵物名稱。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 伺服器檢查重命名的權限。寵物，先檢查MobileCanBeRenamed；
    # 該請求並不保證該名稱被接受。

    # 伺服器檢查重命名的權限。對於寵物，先檢查MobileCanBeRenamed；該請求並不保證該名稱被接受。
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # 本地屬性檢查允許發送請求
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.RenameMobile(id, name)
    End If
End Sub
```

**參數與執行說明:**

- 伺服器檢查重命名的權限。對於寵物，先檢查MobileCanBeRenamed；該請求並不保證該名稱被接受。

---

[ru](API-UO-RenameMobile) · [en](API-UO-RenameMobile-en) · [uk](API-UO-RenameMobile-uk) · [de](API-UO-RenameMobile-de) · [fr](API-UO-RenameMobile-fr) · [it](API-UO-RenameMobile-it) · [es](API-UO-RenameMobile-es) · [zh-tw](API-UO-RenameMobile-zh-tw) · [ja](API-UO-RenameMobile-ja) · [ko](API-UO-RenameMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
