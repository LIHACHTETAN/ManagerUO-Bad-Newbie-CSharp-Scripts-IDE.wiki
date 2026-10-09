# UO.Alarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將單字 Alarm 列印到本機系統日誌 ClassicUO。用作腳本中條件發生情況的註解。

## 完整語法

```text
UO.Alarm() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。在單獨的行上執行。這不是 Boolean 或用戶看到該訊息的確認。

## 行為

- 僅註冊不帶參數的 UO.Alarm() 形式。對於您自己的文本，請使用 UO.Print(text)。
- 此指令不會播放聲音、閃爍圖示或啟動視窗。該訊息保留在本地：不會發送到遊戲聊天室。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteClientApiCompatibility

選擇alarm並呼叫SystemMessage("Alarm")。

SystemMessage 向客戶端 bridge 傳送字串並傳回 Unit。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

檢查可用的註冊語法：內部處理程序能夠讀取參數，但形式 Alarm(text) 未註冊且無法呼叫。


## 範例

### 在日記裡標記一下

```vb
# 在日記裡標記一下
#
# 將單字 Alarm 列印到本機系統日誌 ClassicUO。用作腳本中條件發生情況的註解。
#
# Unit - 無值。在單獨的行上執行。這不是 Boolean 或用戶看到該訊息的確認。

SUB Main()
    # 沒有參數；系統日誌中出現「Alarm」一詞。

    # 沒有參數；系統日誌中出現「Alarm」一詞。
    UO.Alarm()
END SUB
```

**參數與執行說明:**

- 沒有參數；系統日誌中出現「Alarm」一詞。

### 健康狀況不佳時發出警告

```vb
# 健康狀況不佳時發出警告
#
# 將單字 Alarm 列印到本機系統日誌 ClassicUO。用作腳本中條件發生情況的註解。
#
# Unit - 無值。在單獨的行上執行。這不是 Boolean 或用戶看到該訊息的確認。

SUB Main()
    # Alarm 沒有文字參數。 Life 回傳數字 HP；Print新增了明確的原因描述。

    # 我們將角色目前的生命值與閾值 30 HP 進行比較。
    IF UO.Life() < 30 THEN
        UO.Alarm()
        UO.Print("Health is below 30")
    END IF
END SUB
```

**參數與執行說明:**

- Alarm 沒有文字參數。 Life 回傳數字 HP；Print新增了明確的原因描述。

### 標記搜尋結果

```vb
# 標記搜尋結果
#
# 將單字 Alarm 列印到本機系統日誌 ClassicUO。用作腳本中條件發生情況的註解。
#
# Unit - 無值。在單獨的行上執行。這不是 Boolean 或用戶看到該訊息的確認。

SUB Main()
    # 0x0EED - 金色型，-1 - 任何顏色，backpack - 背包。僅當找到serial時才呼叫Alarm；不要立即將此類呼叫放入循環中。

    # 0x0EED - 金色型，-1 - 任何顏色，backpack - 背包。僅當找到serial時才呼叫Alarm；不要立即將此類呼叫放入循環中。
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.Alarm()
        UO.Print("Gold stack found: " + CStr(item))
    ELSE
        UO.Print("No gold stack in the loaded backpack")
    END IF
END SUB
```

**參數與執行說明:**

- 0x0EED - 金色型，-1 - 任何顏色，backpack - 背包。僅當找到serial時才呼叫Alarm；不要立即將此類呼叫放入循環中。

---

[ru](API-UO-Alarm) · [en](API-UO-Alarm-en) · [uk](API-UO-Alarm-uk) · [de](API-UO-Alarm-de) · [fr](API-UO-Alarm-fr) · [it](API-UO-Alarm-it) · [es](API-UO-Alarm-es) · [zh-tw](API-UO-Alarm-zh-tw) · [ja](API-UO-Alarm-ja) · [ko](API-UO-Alarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
