# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將角色動作/動畫的字串名稱傳送到 GameActions.EmoteAction。

## 完整語法

```text
UO.EmoteAction(action:Any) -> Unit
```

## 參數

- `action` — 動作名稱，例如bow或salute；轉換為 String。動作辨識由GameActions執行。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 這是一個角色動作，而不是把一句話印在雜誌上。該命令不返回伺服器確認，也不等待動畫。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

將角色動作/動畫的字串名稱傳送到 GameActions.EmoteAction。此階段稱為`EmoteAction`。這是一個角色動作，而不是把一句話印在雜誌上。該命令不返回伺服器確認，也不等待動畫。

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

`EmoteAction` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `EmoteAction`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 弓

```vb
# 弓
#
# 將角色動作/動畫的字串名稱傳送到 GameActions.EmoteAction。
#
# Unit - 沒有回傳值。

SUB Main()
    # 傳遞操作名稱 bow。

    # 傳遞操作名稱 bow。
    UO.EmoteAction('bow')
END SUB
```

**參數與執行說明:**

- 傳遞操作名稱 bow。

### 問候

```vb
# 問候
#
# 將角色動作/動畫的字串名稱傳送到 GameActions.EmoteAction。
#
# Unit - 沒有回傳值。

SUB Main()
    # 傳遞操作名稱 salute。

    # 傳遞操作名稱 salute。
    UO.EmoteAction('salute')
END SUB
```

**參數與執行說明:**

- 傳遞操作名稱 salute。

### 變數的名稱

```vb
# 變數的名稱
#
# 將角色動作/動畫的字串名稱傳送到 GameActions.EmoteAction。
#
# Unit - 沒有回傳值。

SUB Main()
    # 傳遞字串 action 時未指派物件目標。

    # 傳遞字串 action 時未指派物件目標。
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**參數與執行說明:**

- 傳遞字串 action 時未指派物件目標。

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
