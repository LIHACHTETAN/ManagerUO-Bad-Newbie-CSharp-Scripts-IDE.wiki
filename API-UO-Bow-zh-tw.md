# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過GameActions.EmoteAction發送角色bow的動作。

## 完整語法

```text
UO.Bow() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 這是角色的動畫/動作。該命令不會返回伺服器確認，也不會等待動畫完成。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

透過 GameActions.EmoteAction 傳送角色 bow 的動作。此階段稱為`Bow`。這是角色的動畫/動作。該命令不會返回伺服器確認，也不會等待動畫完成。

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. Bow

`Bow` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Bow`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 弓

```vb
# 弓
#
# 透過GameActions.EmoteAction發送角色bow的動作。
#
# Unit - 沒有回傳值。

SUB Main()
    # 送一弓。

    # 送一弓。
    UO.Bow()
END SUB
```

**參數與執行說明:**

- 送一弓。

### 連接處弓形

```vb
# 連接處弓形
#
# 透過GameActions.EmoteAction發送角色bow的動作。
#
# Unit - 沒有回傳值。

SUB Main()
    # 在發送操作之前檢查連接。

    # 在發送操作之前檢查連接。
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**參數與執行說明:**

- 在發送操作之前檢查連接。

### 歡迎程序

```vb
# 歡迎程序
#
# 透過GameActions.EmoteAction發送角色bow的動作。
#
# Unit - 沒有回傳值。

SUB Greet()
    # 無需等待動畫即可發送一把弓。
    UO.Bow()
END SUB

SUB Main()
    # 完全聲明的過程會調度相同的操作。

    Greet()
END SUB
```

**參數與執行說明:**

- 完全聲明的過程會調度相同的操作。

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
