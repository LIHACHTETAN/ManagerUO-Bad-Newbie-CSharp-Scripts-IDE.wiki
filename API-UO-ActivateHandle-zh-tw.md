# UO.ActivateHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

發送 Windows/SDL 請求，將目前客戶端的視窗置於前面。沒有爭論或結果。這是一個視窗命令，而不是專案、技能或目標應用程式；實際焦點取決於視窗系統。

## 完整語法

```text
UO.ActivateHandle() -> Unit
```

## 參數

沒有參數。

## 傳回值

`Unit`。該呼叫僅請求啟動視窗；它不承認視窗系統將其帶到前台。

## 行為

- 客戶端透過SDL調出遊戲視圖視窗。該命令不會發送遊戲資料包或在世界中執行操作。最小化的視窗或視窗系統的限制可能會妨礙實際焦點。
- RequireGameView 需要 Client.Game。如果 ClassicUO 圖形視窗未打開，則 bridge 會拋出 InvalidOperationException。 SDL_RaiseWindow 要求升起現有視窗；關於焦點的決定留給視窗系統。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ActivateHandle

發送 Windows/SDL 請求，將目前客戶端的視窗置於前面。沒有爭論或結果。這是一個視窗命令，而不是專案、技能或目標應用程式；實際焦點取決於視窗系統。此階段稱為`ActivateHandle`。客戶端透過SDL升起遊戲視圖視窗。該命令不會發送遊戲資料包或在世界中執行操作。最小化的視窗或視窗系統的限制可能會妨礙實際焦點。

```csharp
public void ActivateHandle() => bridge.ActivateHandle();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ActivateHandle`.

#### 2. ActivateHandle

`ActivateHandle` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ActivateHandle() => Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ActivateHandle`.

#### 3. RequireGameView

RequireGameView 需要 Client.Game。如果 ClassicUO 圖形視窗未打開，則 bridge 會拋出 InvalidOperationException。 SDL_RaiseWindow 要求升起現有視窗；關於焦點的決定留給視窗系統。

```csharp
private static GameController RequireGameView(string command) => Client.Game
            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequireGameView`.

外部指令結果：`Unit`。該呼叫僅請求啟動視窗；它不承認視窗系統將其帶到前台。


## 範例

### 請求將客戶端視窗置於前台。

```vb
# 請求將客戶端視窗置於前台。
#
# 發送 Windows/SDL 請求，將目前客戶端的視窗置於前面。沒有爭論或結果。這是一個視窗命令，而不是專案、技能或目標應用程式；實際焦點取決於視窗系統。
#
# `Unit`。該呼叫僅請求啟動視窗；它不承認視窗系統將其帶到前台。

SUB Main()
    # 請求將客戶端視窗置於前台。

    # 請求將客戶端視窗置於前台。
    UO.ActivateHandle()
END SUB
```

**參數與執行說明:**

- 請求將客戶端視窗置於前台。

### 連接到遊戲之前不要請求視窗焦點。

```vb
# 連接到遊戲之前不要請求視窗焦點。
#
# 發送 Windows/SDL 請求，將目前客戶端的視窗置於前面。沒有爭論或結果。這是一個視窗命令，而不是專案、技能或目標應用程式；實際焦點取決於視窗系統。
#
# `Unit`。該呼叫僅請求啟動視窗；它不承認視窗系統將其帶到前台。

SUB Main()
    # 連接到遊戲之前不要請求視窗焦點。

    # 連接到遊戲之前不要請求視窗焦點。
    IF UO.Connected THEN
        UO.ActivateHandle()
    END IF
END SUB
```

**參數與執行說明:**

- 連接到遊戲之前不要請求視窗焦點。

### 將視窗操作包裝到可重複使用的過程。

```vb
# 將視窗操作包裝到可重複使用的過程。
#
# 發送 Windows/SDL 請求，將目前客戶端的視窗置於前面。沒有爭論或結果。這是一個視窗命令，而不是專案、技能或目標應用程式；實際焦點取決於視窗系統。
#
# `Unit`。該呼叫僅請求啟動視窗；它不承認視窗系統將其帶到前台。

SUB RunAction()
    # 將視窗操作包裝到可重複使用的過程。
    UO.ActivateHandle()
END SUB

SUB Main()
    # 將視窗操作包裝到可重複使用的過程。
    # 透過輔助過程執行請求。

    # 透過輔助過程執行請求。
    RunAction()
END SUB
```

**參數與執行說明:**

- 將視窗操作包裝到可重複使用的過程。
- 透過輔助過程執行請求。

---

[ru](API-UO-ActivateHandle) · [en](API-UO-ActivateHandle-en) · [uk](API-UO-ActivateHandle-uk) · [de](API-UO-ActivateHandle-de) · [fr](API-UO-ActivateHandle-fr) · [it](API-UO-ActivateHandle-it) · [es](API-UO-ActivateHandle-es) · [zh-tw](API-UO-ActivateHandle-zh-tw) · [ja](API-UO-ActivateHandle-ja) · [ko](API-UO-ActivateHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
