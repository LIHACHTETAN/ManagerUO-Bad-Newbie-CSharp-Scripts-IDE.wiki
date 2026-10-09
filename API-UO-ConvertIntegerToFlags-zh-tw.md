# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將數位遮罩 tile flags 解析為枚舉名稱 TileFlag 的陣列。

## 完整語法

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## 參數

- `Group` — Integer：僅1或2啟用轉換；任何其他值都會導致空數組。
- `Value` — Arg 轉換為有符號 32 位元 Integer 的掩碼，然後 bridge 導致 ulong。對於高 64 位元標誌，此形式不保留完整遮罩。

## 傳回值

Array 名稱稱為非零 TileFlag 的字串，其位元完全存在於遮罩中。遮罩 0 給定一個空數組。

## 行為

- Group 1 和 2 使用相同的 Enum.GetValues<TileFlag>，而不是不同的目錄。這是局部掩模變換；不要求 tiledata 資料。
- API註冊使用Any，但調度程式Arg(1)發送int。當減少到 ulong 時，負 int sign-extends。 GetTileFlags 也僅傳回 32 的低位，如 signed Integer：此相容對不提供 tiledata 的完整 64 位元合約。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

將數位遮罩 tile flags 解析為枚舉名稱 TileFlag 的陣列。此階段稱為`ConvertTileFlags`。 Group 1 和 2 使用相同的 Enum.GetValues<TileFlag>，而不是不同的目錄。這是局部掩模變換；不要求 tiledata 資料。 API註冊使用Any，但調度員Arg(1)發送int。當減少到 ulong 時，負 int sign-extends。 GetTileFlags 也只傳回 32 的低位，如 signed Integer：此相容對不提供 tiledata 的完整 64 位元合約。

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

`ConvertTileFlags` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ConvertTileFlags`.

外部指令的結果：名稱為非零 TileFlag 的 Array 行，其位元完全存在於遮罩中。遮罩 0 給定一個空數組。


## 範例

### 空遮罩

```vb
# 空遮罩
#
# 將數位遮罩 tile flags 解析為枚舉名稱 TileFlag 的陣列。
#
# Array 名稱稱為非零 TileFlag 的字串，其位元完全存在於遮罩中。遮罩 0 給定一個空數組。

SUB Main()
    # 遮罩 0 中不存在非零 flag。

    # 遮罩 0 中不存在非零 flag。
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**參數與執行說明:**

- 遮罩 0 中不存在非零 flag。

### 低位掩碼

```vb
# 低位掩碼
#
# 將數位遮罩 tile flags 解析為枚舉名稱 TileFlag 的陣列。
#
# Array 名稱稱為非零 TileFlag 的字串，其位元完全存在於遮罩中。遮罩 0 給定一個空數組。

SUB Main()
    # 此陣列包含所選遮罩的真實姓名 TileFlag。

    # 此陣列包含所選遮罩的真實姓名 TileFlag。
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**參數與執行說明:**

- 此陣列包含所選遮罩的真實姓名 TileFlag。

### 組錯了

```vb
# 組錯了
#
# 將數位遮罩 tile flags 解析為枚舉名稱 TileFlag 的陣列。
#
# Array 名稱稱為非零 TileFlag 的字串，其位元完全存在於遮罩中。遮罩 0 給定一個空數組。

SUB Main()
    # 此指令不接受組 0 並傳回空數組。

    # 此指令不接受組 0 並傳回空數組。
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**參數與執行說明:**

- 此指令不接受組 0 並傳回空數組。

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
