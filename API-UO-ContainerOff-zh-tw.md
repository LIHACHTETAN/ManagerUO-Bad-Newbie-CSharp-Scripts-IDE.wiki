# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

重設指定接收容器runtime。

## 完整語法

```text
UO.ContainerOff() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 呼叫UnsetReceivingContainer並寫入State.ReceivingContainer=0。如果背包可用，則以下沒有明確分配的 Grab 操作將使用背包。項目不會移動，容器視窗也不會關閉。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. UnsetReceivingContainer

重設指定接收容器runtime。此階段稱為`UnsetReceivingContainer`。呼叫 UnsetReceivingContainer 並寫入 State.ReceivingContainer=0。如果背包可用，則以下沒有明確分配的 Grab 操作將使用背包。項目不會移動，容器視窗也不會關閉。

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

`UnsetReceivingContainer` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `ReceivingContainer` 的狀態被讀取或改變。

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UnsetReceivingContainer`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 重置分配

```vb
# 重置分配
#
# 重設指定接收容器runtime。
#
# Unit - 沒有回傳值。

SUB Main()
    # 狀態 ReceivingContainer 變成 0。

    # 狀態 ReceivingContainer 變成 0。
    UO.ContainerOff()
END SUB
```

**參數與執行說明:**

- 狀態 ReceivingContainer 變成 0。

### 分配後重置

```vb
# 分配後重置
#
# 重設指定接收容器runtime。
#
# Unit - 沒有回傳值。

SUB Main()
    # 任務已清除；該操作不會移動內容。

    # 任務已清除；該操作不會移動內容。
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**參數與執行說明:**

- 任務已清除；該操作不會移動內容。

### 重置

```vb
# 重置
#
# 重設指定接收容器runtime。
#
# Unit - 沒有回傳值。

SUB Main()
    # 空狀態允許重複重置。

    # 空狀態允許重複重置。
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**參數與執行說明:**

- 空狀態允許重複重置。

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
