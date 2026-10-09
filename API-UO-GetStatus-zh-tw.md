# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

向指定的mobile發送伺服器狀態請求。

## 完整語法

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## 參數

- `id` — Serial 物件或支援的名稱 self/backpack/lasttarget/ 儲存的物件；runtime 允許使用數字字串和 0x 字串。

## 傳回值

Unit - 沒有回傳值。

## 行為

- String-形式透過GetObject解析名稱；Integer形式直接轉serial。 Bridge 稱為 GameActions.RequestMobileStatus(world,serial,true)。該命令不返回數據，也不等待回應。世界更新後分別讀取GetHP/GetMaxHP和其他getters。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetStatus

向指定的mobile發送伺服器狀態請求。 String-形式透過GetObject解析名稱；Integer形式直接轉serial。 Bridge 稱為 GameActions.RequestMobileStatus(world,serial,true)。該命令不返回數據，也不等待回應。世界更新後分別讀取GetHP/GetMaxHP和其他getters。

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetStatus`.

#### 2. GetStatus

`GetStatus` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetStatus`。

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetStatus`.

#### 3. GetStatus

`GetStatus` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetStatus`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 請求您的狀態

```vb
# 請求您的狀態
#
# 向指定的mobile發送伺服器狀態請求。
#
# Unit - 沒有回傳值。

SUB Main()
    # 發送狀態請求而不等待回應。

    # 發送狀態請求而不等待回應。
    UO.GetStatus('self')
END SUB
```

**參數與執行說明:**

- 發送狀態請求而不等待回應。

### 請求 serial

```vb
# 請求 serial
#
# 向指定的mobile發送伺服器狀態請求。
#
# Unit - 沒有回傳值。

SUB Main()
    # Integer 表單發送相同的請求。

    # Integer 表單發送相同的請求。
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**參數與執行說明:**

- Integer 表單發送相同的請求。

### 休息後閱讀

```vb
# 休息後閱讀
#
# 向指定的mobile發送伺服器狀態請求。
#
# Unit - 沒有回傳值。

SUB Main()
    # 暫停並不能保證得到新的答案；getters 返回目前本地模型。

    # 暫停並不能保證得到新的答案；getters 返回目前本地模型。
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**參數與執行說明:**

- 暫停並不能保證得到新的答案；getters 返回目前本地模型。

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
