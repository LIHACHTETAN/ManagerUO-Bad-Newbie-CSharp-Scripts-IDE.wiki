# MemoryStream

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在記憶體中為相容指令建立空的二進位流，例如 HTTP_Get(URL,stream)。

## 完整語法

```text
MemoryStream() -> Any
```

## 參數

沒有參數。

## 傳回值

Object MemoryStream， 不是 Array 而不是字串。他的方法： Length()/Position（） 返回 Integer 大小/位置（以位元組為單位）； ReadByte() — 0..255 或者 -1 在最後; ToArray() — Array Integer-位元組. Clear(), Rewind(), SaveToFile(fileName） 返回 Unit.

## 行為

- 沒有建構函數參數。 Clear 重置長度和位置； Rewind 在 0 上建倉；ReadByte 成功時將其向前推進一個位元組。
- ToArray 建立所有位元組的副本，無論讀取位置為何。 SaveToFile(fileName)將這些位元組完整寫入指定文件，取代先前的內容。父資料夾必須存在。
- 即使具有相同的位元組，兩個單獨的 MemoryStream() 也是不同的物件。分配給第二個變數會保留對同一物件的參考。

### 內部函數：參數、狀態與實際實現

分析了實例MemoryStream的創建及後續操作。建構函式建立一個空流；然後在物件上明確呼叫 WriteLn 和 ReadNumber。

#### 1. MemoryStream

在記憶體中為相容指令建立空的二進位流，例如 HTTP_Get(URL,stream)。沒有建構函數參數。 Clear 重置長度和位置；Rewind在0上建倉；ReadByte 成功時將其推進一位位元組。 ToArray 建立所有位元組的副本，無論讀取位置為何。 SaveToFile(fileName)將這些位元組完整寫入指定文件，取代先前的內容。父資料夾必須存在。即使具有相同的位元組，兩個單獨的 MemoryStream() 也是不同的物件。分配給第二個變數會保留對同一物件的參考。

```csharp
public InjectionValue MemoryStream() => new InjectionValue(new MemoryStreamObject());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `MemoryStream`.

#### 2. MemoryStreamObject

`MemoryStreamObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal MemoryStreamObject() : base("MemoryStream")
        {
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Length", (Func<int>)Length));
            Register(new NativeSubrutineDefinition("Position", (Func<int>)Position));
            Register(new NativeSubrutineDefinition("Rewind", (Action)Rewind));
            Register(new NativeSubrutineDefinition("ReadByte", (Func<int>)ReadByte));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue>)ToArray));
            Register(new NativeSubrutineDefinition("SaveToFile", (Action<string>)SaveToFile));
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs`; 功能 `MemoryStreamObject`.

外部命令總結： Object MemoryStream， 不是 Array 而不是字串。他的方法： Length()/Position（） 返回 Integer 大小/位置（以位元組為單位）； ReadByte() — 0..255 或者 -1 在最後; ToArray() — Array Integer-位元組. Clear(), Rewind(), SaveToFile(fileName） 返回 Unit.


## 範例

### 檢查空流

```vb
# 檢查空流
#
# 在記憶體中為相容指令建立空的二進位流，例如 HTTP_Get(URL,stream)。
#
# Object MemoryStream， 不是 Array 而不是字串。他的方法： Length()/Position（） 返回 Integer 大小/位置（以位元組為單位）；
# ReadByte() — 0..255 或者 -1 在最後; ToArray() — Array Integer-位元組. Clear(), Rewind(),
# SaveToFile(fileName） 返回 Unit.

SUB Main()
    # 沒有爭論；新流是空的。
    # Length() 給出 0，ReadByte() 給出 -1。 -1 不是有效位元組。

    # 沒有爭論；新流是空的。
    VAR stream = MemoryStream()
    UO.Print(STR(stream.Length()))
    UO.Print(STR(stream.ReadByte()))
END SUB
```

**參數與執行說明:**

- 沒有爭論；新流是空的。
- Length() 給出 0，ReadByte() 給出 -1。 -1 不是有效位元組。

### 透過HTTP取得二進位數據

```vb
# 透過HTTP取得二進位數據
#
# 在記憶體中為相容指令建立空的二進位流，例如 HTTP_Get(URL,stream)。
#
# Object MemoryStream， 不是 Array 而不是字串。他的方法： Length()/Position（） 返回 Integer 大小/位置（以位元組為單位）；
# ReadByte() — 0..255 或者 -1 在最後; ToArray() — Array Integer-位元組. Clear(), Rewind(),
# SaveToFile(fileName） 返回 Unit.

SUB Main()
    # HTTP_Get 接收 URL 和物件 stream。使用您自己想要的URL；運行時，此範例存取網路。
    # ToArray 傳回位元組的副本，而不是解碼後的文字。 0 的大小本身並不確認 HTTP 回應成功；考慮合約 HTTP_Get。

    # HTTP_Get 接收 URL 和物件 stream。使用您自己想要的URL；運行時，此範例存取網路。
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    VAR bytes = stream.ToArray()
    UO.Print('Downloaded bytes: ' + STR(GetArrayLength(bytes)))
END SUB
```

**參數與執行說明:**

- HTTP_Get 接收 URL 和物件 stream。使用您自己想要的URL；運行時，此範例存取網路。
- ToArray 傳回位元組的副本，而不是解碼後的文字。 0 的大小本身並不確認 HTTP 回應成功；考慮合約 HTTP_Get。

### 重讀第一個位元組然後清除

```vb
# 重讀第一個位元組然後清除
#
# 在記憶體中為相容指令建立空的二進位流，例如 HTTP_Get(URL,stream)。
#
# Object MemoryStream， 不是 Array 而不是字串。他的方法： Length()/Position（） 返回 Integer 大小/位置（以位元組為單位）；
# ReadByte() — 0..255 或者 -1 在最後; ToArray() — Array Integer-位元組. Clear(), Rewind(),
# SaveToFile(fileName） 返回 Unit.

SUB Main()
    # 在 HTTP_Get 之後，在讀取之前檢查位元組是否存在。 Rewind 將位置回到開頭。
    # 兩次讀取第一個位元組相同；Clear 最後刪除所有流資料。該物件本身仍然可用於下一個請求。

    # 在 HTTP_Get 之後，在讀取之前檢查位元組是否存在。 Rewind 將位置回到開頭。
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    IF stream.Length() > 0 THEN
        VAR first = stream.ReadByte()
        stream.Rewind()
        UO.Print(STR(first = stream.ReadByte()))
    END IF
    stream.Clear()
END SUB
```

**參數與執行說明:**

- 在 HTTP_Get 之後，在讀取之前檢查位元組是否存在。 Rewind 將位置回到開頭。
- 兩次讀取第一個位元組相同；Clear 最後刪除所有流資料。該物件本身仍然可用於下一個請求。

---

[ru](API-MemoryStream) · [en](API-MemoryStream-en) · [uk](API-MemoryStream-uk) · [de](API-MemoryStream-de) · [fr](API-MemoryStream-fr) · [it](API-MemoryStream-it) · [es](API-MemoryStream-es) · [zh-tw](API-MemoryStream-zh-tw) · [ja](API-MemoryStream-ja) · [ko](API-MemoryStream-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
