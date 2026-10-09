# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。

## 完整語法

```text
UO.PartyMembersList() -> Any
```

## 參數

沒有參數。

## 傳回值

Array Integer serial 來自本地 Party.Members 的成員。排除空白條目/Serial=0。數組可能為空。

## 行為

- Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。該呼叫不會從伺服器更新群組，也不會邀請成員。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。

Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。該呼叫不會從伺服器更新群組，也不會邀請成員。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。該呼叫不會從伺服器更新群組，也不會邀請成員。

Array Integer serial 來自本地 Party.Members 的成員。排除空白條目/Serial=0。數組可能為空。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PartyMembersList`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。
#
# Array Integer serial 來自本地 Party.Members 的成員。空白條目/Serial=0
# 被排除在外。數組可能為空。

Sub Main()
    # Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。

    # Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**參數與執行說明:**

- Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。

### 顯式選項

```vb
# 顯式選項
#
# Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。
#
# Array Integer serial 來自本地 Party.Members 的成員。空白條目/Serial=0
# 被排除在外。數組可能為空。

Sub Main()
    # Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。挑戰
    # 不從伺服器更新群組，也不邀請參與者。

    # Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。該呼叫不會從伺服器更新群組，也不會邀請成員。
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**參數與執行說明:**

- Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。該呼叫不會從伺服器更新群組，也不會邀請成員。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# Bridge 過濾 Party.Members 的非空白條目，並依清單順序儲存 serial。
#
# Array Integer serial 來自本地 Party.Members 的成員。空白條目/Serial=0
# 被排除在外。數組可能為空。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
