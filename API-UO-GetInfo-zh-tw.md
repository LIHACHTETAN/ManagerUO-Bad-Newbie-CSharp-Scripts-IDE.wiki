# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

僅傳回精確選擇器 character 的角色名稱。

## 完整語法

```text
UO.GetInfo(arg:String) -> String
```

## 參數

- `arg` — String。精確區分大小寫的值 character 呼叫 GetName("self")；任何其他值均不被辨識。

## 傳回值

String - character 的角色名稱；所有其他參數的字串文字 UNKNOWN。如果沒有字符，則名稱可能為空。

## 行為

- StringComparison.Ordinal 比較區分大小寫。僅支援選擇器 character。該命令不會發出網路請求：它從本地字元模型讀取名稱。視窗FillInfoWindow單獨控制。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetInfo

僅傳回精確選擇器 character 的角色名稱。比較 StringComparison.Ordinal 區分大小寫。僅支援 character 選擇器。該命令不會發出網路請求：它從本地字元模型讀取名稱。 FillInfoWindow 視窗單獨控制。

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetInfo`.

外部指令的結果：String - character 的角色名稱；所有其他參數的字串文字 UNKNOWN。如果沒有字符，則名稱可能為空。


## 範例

### 角色名稱

```vb
# 角色名稱
#
# 僅傳回精確選擇器 character 的角色名稱。
#
# String - character 的角色名稱；所有其他參數的字串文字 UNKNOWN。如果沒有字符，則名稱可能為空。

SUB Main()
    # 確切的文字 character 讀取為 self。

    # 確切的文字 character 讀取為 self。
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**參數與執行說明:**

- 確切的文字 character 讀取為 self。

### 不同暫存器

```vb
# 不同暫存器
#
# 僅傳回精確選擇器 character 的角色名稱。
#
# String - character 的角色名稱；所有其他參數的字串文字 UNKNOWN。如果沒有字符，則名稱可能為空。

SUB Main()
    # Character 不匹配，返回 UNKNOWN。

    # Character 不匹配，返回 UNKNOWN。
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**參數與執行說明:**

- Character 不匹配，返回 UNKNOWN。

### 未知選擇器

```vb
# 未知選擇器
#
# 僅傳回精確選擇器 character 的角色名稱。
#
# String - character 的角色名稱；所有其他參數的字串文字 UNKNOWN。如果沒有字符，則名稱可能為空。

SUB Main()
    # 此實作不支援 profile。

    # 此實作不支援 profile。
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**參數與執行說明:**

- 此實作不支援 profile。

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
