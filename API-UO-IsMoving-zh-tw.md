# UO.IsMoving

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查角色的動作。

## 完整語法

```text
UO.IsMoving() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer Boolean (1/0): 1 - 自動 Pathfinder 處於活動狀態或角色佇列中仍有步驟；0 - 兩者皆缺失或角色未載入。這並不是對實現目標或步驟數量的確認。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. IsMoving

檢查角色的動作。

報名表：
```text
UO.IsMoving() -> Integer
```

讀取已經接收到的本地資料。該請求不會開啟status，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。

測試片段C#：
```csharp
public int IsMoving() => bridge.IsMoving();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `IsMoving`.

#### 2. IsMoving

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

測試片段C#：
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsMoving`.

Integer Boolean (1/0): 1 - 自動 Pathfinder 處於活動狀態或角色佇列中仍有步驟；0 - 兩者皆缺失或角色未載入。這並不是對實現目標或步驟數量的確認。


## 範例

### 檢查一下自己的狀況

```vb
# 檢查一下自己的狀況
#
# 檢查角色的動作。
#
# Integer Boolean (1/0)：1 - 自動 Pathfinder 處於活動狀態或佇列中仍有字符
# 步驟； 0 - 兩者皆缺失或角色未載入。這不是對目標實現的確認，也不構成
# 步數。

SUB Main()
    # 空括號讀作 self。 active－編號1或0；訊息文字作為處理的範例
    # 分支機構。
    # 1 - 自動 Pathfinder 已啟動或角色佇列中仍有步驟； 0 - 兩者
    # 缺失或角色未載入。這不是對目標實現或數量的確認
    # 步驟。

    VAR active = UO.IsMoving()
    IF active THEN
        UO.Print('State is active')
    ELSE
        UO.Print('State is inactive or unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- 空括號讀作 self。 active－編號1或0；訊息文字用作分支處理的範例。
- 1 - 自動 Pathfinder 已啟動或角色佇列中仍有步驟； 0 - 兩者皆缺失或角色未載入。這並不是對實現目標或步驟數量的確認。

### 根據角色可用性進行檢查

```vb
# 根據角色可用性進行檢查
#
# 檢查角色的動作。
#
# Integer Boolean (1/0)：1 - 自動 Pathfinder 處於活動狀態或佇列中仍有字符
# 步驟； 0 - 兩者皆缺失或角色未載入。這不是對目標實現的確認，也不構成
# 步數。

SUB Main()
    # 這個指令沒有物件參數：即使在 Exists(self) 之後，它也只讀取自己的
    # 條件。
    # Exists(self) 與要求的標誌分開檢查玩家的工作量。檢查之間
    # 世界可以改變。

    IF UO.Exists('self') THEN
        VAR state = UO.IsMoving()
        UO.Print('State 1/0: ' + STR(state))
    END IF
END SUB
```

**參數與執行說明:**

- 此指令沒有物件參數：即使在 Exists(self) 之後，它也只會讀取自己的狀態。
- Exists(self) 與要求的標誌分開檢查玩家的工作量。世界可能會在支票之間發生變化。

### 無需無休止的等待即可注意到狀態的變化

```vb
# 無需無休止的等待即可注意到狀態的變化
#
# 檢查角色的動作。
#
# Integer Boolean (1/0)：1 - 自動 Pathfinder 處於活動狀態或佇列中仍有字符
# 步驟； 0 - 兩者皆缺失或角色未載入。這不是對目標實現的確認，也不構成
# 步數。

SUB Main()
    # 兩次不帶參數的呼叫讀取self；WAIT(500) - 暫停半秒。
    # 比較兩個標誌快照。鏡頭之間的過渡可能會被跳過；這不是訂閱
    # 對於所有伺服器事件。

    VAR before = UO.IsMoving()
    WAIT(500)
    VAR after = UO.IsMoving()
    IF before <> after THEN
        UO.Print('State changed from ' + STR(before) + ' to ' + STR(after))
    END IF
END SUB
```

**參數與執行說明:**

- 兩次不帶參數的呼叫讀取self；WAIT(500) - 暫停半秒。
- 比較兩個標誌快照。鏡頭之間的過渡可能會被跳過；它不是對所有伺服器事件的訂閱。

---

[ru](API-UO-IsMoving) · [en](API-UO-IsMoving-en) · [uk](API-UO-IsMoving-uk) · [de](API-UO-IsMoving-de) · [fr](API-UO-IsMoving-fr) · [it](API-UO-IsMoving-it) · [es](API-UO-IsMoving-es) · [zh-tw](API-UO-IsMoving-zh-tw) · [ja](API-UO-IsMoving-ja) · [ko](API-UO-IsMoving-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
