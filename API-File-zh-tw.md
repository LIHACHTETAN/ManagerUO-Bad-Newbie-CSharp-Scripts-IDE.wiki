# File

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

建立一個對象，用於逐行讀取整數並寫入本機檔案。呼叫 File 本身並不開啟檔案。

## 完整語法

```text
File(fileName:Any) -> Any
```

## 參數

- `fileName` — 字串形式的檔案路徑。絕對路徑選擇精確位置； relative 是從客戶端進程的工作目錄解析的。父資料夾必須存在。

## 傳回值

Object 具有方法 Open()、Create()、Close()、WriteLn(value)、ReadNumber()。這是一個腳本對象，不是 serial，不是內容文本，也不是 Integer 句柄。開啟或寫入時發生路徑/存取錯誤。

## 行為

- Open() 開啟一個現有檔案以從頭開始讀取。 Create() 建立一個用於寫入的檔案或完全重置先前的內容；這不是append。重複Open/Create先關閉前一個模式。
- WriteLn(value) 寫入值的字串表示形式和換行符，然後刷新緩衝區。此方法傳回 Unit。如果沒有該模式，Create 會導致錯誤，而不是默默地遺失記錄。
- ReadNumber() 讀取下一行並回傳 Integer。非數字字串、空字串、溢出或檔案結尾給出 0。此方法沒有單獨的特徵EOF；使用已知數量的記錄。
- Open/Create/Close 返回 Unit。 Close 釋放檔；重複Close是安全的。完成後明確關閉文件。在 IDE 編輯器中開啟腳本是透過單獨的按鈕 File/Open 執行的，而不是透過該物件執行的。

### 內部函數：參數、狀態與實際實現

分析了實例File的創建及後續操作。 File(path) 建立私有句柄。 Open、Create 和 Close 是對此物件上的方法的單獨呼叫。

#### 1. File

建立一個對象，用於逐行讀取整數並寫入本機檔案。呼叫 File 本身並不開啟檔案。 Open() 開啟一個現有檔案以從頭開始讀取。 Create() 建立一個用於寫入的檔案或完全重置先前的內容；這不是append。重複Open/Create先關閉之前的模式。 WriteLn(value) 寫入值的字串表示形式和換行符，然後刷新緩衝區。此方法傳回 Unit。如果沒有模式，Create 會導致錯誤，而不是默默地遺失記錄。 ReadNumber() 讀取下一行並回傳 Integer。非數字字串、空字串、溢出或檔案結尾給出 0。此方法沒有單獨的標誌EOF；使用已知數量的記錄。 Open/Create/Close 返回Unit。 Close 釋放檔；重複Close是安全的。完成後明確關閉文件。在 IDE 編輯器中開啟腳本是透過單獨的按鈕 File/Open 執行的，而不是透過該物件執行的。

```csharp
public InjectionValue File(InjectionValue fileName) => new InjectionValue(FileObject.Create((string)fileName));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `File`.

#### 2. Create

`Create` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal static FileObject Create(string fileName)
            => new FileObject(fileName);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 功能 `Create`.

#### 3. Create

`Create` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void Create()
        {
            Close();
            stream = File.Create(fileName);
            writer = new StreamWriter(stream);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 功能 `Create`.

#### 4. Open

`Open` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void Open()
        {
            Close();
            stream = File.OpenRead(fileName);
            reader = new StreamReader(stream);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 功能 `Open`.

#### 5. Close

`Close` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void Close()
        {
            try
            {
                // Dispose the wrappers before the underlying stream: a writer
                // still needs its stream to flush when changing access mode.
                writer?.Dispose();
                reader?.Dispose();
            }
            finally
            {
                stream?.Dispose();
                stream = null;
                reader = null;
                writer = null;
            }
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 功能 `Close`.

外部指令的結果：Object，方法為 Open()、Create()、Close()、WriteLn(value)、ReadNumber()。這是一個腳本對象，不是 serial，不是內容文本，也不是 Integer 句柄。開啟或寫入時發生路徑/存取錯誤。


## 範例

### 建立一個包含兩個數字字串的文件

```vb
# 建立一個包含兩個數字字串的文件
#
# 建立一個對象，用於逐行讀取整數並寫入本機檔案。呼叫 File 本身並不開啟檔案。
#
# Object 具有方法 Open()、Create()、Close()、WriteLn(value)、ReadNumber()。這是一個腳本對象，不是 serial，不是內容文本，也不是
# Integer 句柄。開啟或寫入時發生路徑/存取錯誤。

SUB Main()
    # fileName 是相對近似路徑。 Create 完全覆蓋該檔案；選擇不包含所需資料的名稱。
    # 兩個 WriteLn 建立字串 50 和 350。這些方法不傳回寫入的行數。 Close 退出。

    # fileName 是相對近似路徑。 Create 完全覆蓋該檔案；選擇不包含所需資料的名稱。
    VAR file = File('yoko-counts-example.txt')
    file.Create()
    file.WriteLn(50)
    file.WriteLn(350)
    file.Close()
END SUB
```

**參數與執行說明:**

- fileName 是相對近似路徑。 Create 完全覆蓋該檔案；選擇不包含所需資料的名稱。
- 兩個 WriteLn 建立字串 50 和 350。這些方法不傳回寫入的行數。 Close 退出。

### 讀一讀著名的兩行詩

```vb
# 讀一讀著名的兩行詩
#
# 建立一個對象，用於逐行讀取整數並寫入本機檔案。呼叫 File 本身並不開啟檔案。
#
# Object 具有方法 Open()、Create()、Close()、WriteLn(value)、ReadNumber()。這是一個腳本對象，不是 serial，不是內容文本，也不是
# Integer 句柄。開啟或寫入時發生路徑/存取錯誤。

SUB Main()
    # 在運行之前，該檔案必須包含兩個數字字串，如前面的範例所示。
    # ReadNumber 依序傳回每行的編號。 0 不證明成功：它還意味著 EOF 或無效字串。

    # 在運行之前，該檔案必須包含兩個數字字串，如前面的範例所示。
    VAR file = File('yoko-counts-example.txt')
    file.Open()
    VAR count = file.ReadNumber()
    VAR delay = file.ReadNumber()
    file.Close()
    UO.Print('Count=' + STR(count) + '; delay=' + STR(delay))
END SUB
```

**參數與執行說明:**

- 在運行之前，該檔案必須包含兩個數字字串，如前面的範例所示。
- ReadNumber 依序傳回每行的編號。 0 不證明成功：它還意味著 EOF 或無效字串。

### 透過同一個物件從寫入切換到讀取

```vb
# 透過同一個物件從寫入切換到讀取
#
# 建立一個對象，用於逐行讀取整數並寫入本機檔案。呼叫 File 本身並不開啟檔案。
#
# Object 具有方法 Open()、Create()、Close()、WriteLn(value)、ReadNumber()。這是一個腳本對象，不是 serial，不是內容文本，也不是
# Integer 句柄。開啟或寫入時發生路徑/存取錯誤。

SUB Main()
    # Create 覆蓋單獨的範例文件，WriteLn 覆蓋 7。
    # Open 關閉寫入模式並從頭開始開啟讀取模式。 value 接收 7。無需為同一路徑建立第二個 File 物件。

    # Create 覆蓋單獨的範例文件，WriteLn 覆蓋 7。
    VAR file = File('yoko-switch-example.txt')
    file.Create()
    file.WriteLn(7)
    file.Open()
    VAR value = file.ReadNumber()
    file.Close()
    UO.Print(STR(value))
END SUB
```

**參數與執行說明:**

- Create 覆蓋單獨的範例文件，WriteLn 覆蓋 7。
- Open 關閉寫入模式並從頭開始開啟讀取模式。 value 接收 7。無需為同一路徑建立第二個 File 物件。

---

[ru](API-File) · [en](API-File-en) · [uk](API-File-uk) · [de](API-File-de) · [fr](API-File-fr) · [it](API-File-it) · [es](API-File-es) · [zh-tw](API-File-zh-tw) · [ja](API-File-ja) · [ko](API-File-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
