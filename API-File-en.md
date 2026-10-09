# File

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Creates an object for line-by-line reading of integers and writing to a local file. The call File itself does not open the file.

## Exact syntax

```text
File(fileName:Any) -> Any
```

## Parameters

- `fileName` — Path to the file as a string. An absolute path selects an exact location; relative is resolved from the client process's working directory. The parent folder must exist.

## Returns

Object with methods Open(), Create(), Close(), WriteLn(value), ReadNumber(). This is a script object, not a serial, not a content text, or a Integer handle. Path/access errors occur when opening or writing.

## Behavior

- Open() opens an existing file for reading from the beginning. Create() creates a file for writing or completely resets the previous contents; this is not append. Repeated Open/Create first closes the previous mode.
- WriteLn(value) writes the string representation of the value and a newline, then flushes the buffer. The method returns Unit. Without the mode, Create causes an error rather than silently losing the record.
- ReadNumber() reads the next line and returns Integer. A non-numeric string, empty string, overflow, or end of file gives 0. This method does not have a separate feature EOF; use a known number of records.
- Open/Create/Close return Unit. Close releases the file; repeated Close is safe. Explicitly close the file when finished. Opening the script in the IDE editor is performed by separate buttons File/Open, and not by this object.

### Internal functions: parameters, state and actual implementation

The creation of File and subsequent operations of the examples are analyzed. File(path) creates a private handle. Open, Create, and Close are separate calls to methods on this object.

#### 1. File

Creates an object for line-by-line reading of integers and writing to a local file. The call File itself does not open the file. Open() opens an existing file for reading from the beginning. Create() creates a file for writing or completely resets the previous contents; this is not append. Repeated Open/Create first closes the previous mode. WriteLn(value) writes the string representation of the value and a newline, then flushes the buffer. The method returns Unit. Without mode, Create causes an error rather than silently losing the record. ReadNumber() reads the next line and returns Integer. A non-numeric string, empty string, overflow, or end of file gives 0. This method does not have a separate sign EOF; use a known number of records. Open/Create/Close return Unit. Close releases the file; repeat Close is safe. Explicitly close the file when finished. Opening the script in the IDE editor is performed by separate buttons File/Open, and not by this object.

```csharp
public InjectionValue File(InjectionValue fileName) => new InjectionValue(FileObject.Create((string)fileName));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `File`.

#### 2. Create

The `Create` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal static FileObject Create(string fileName)
            => new FileObject(fileName);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; function `Create`.

#### 3. Create

The `Create` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void Create()
        {
            Close();
            stream = File.Create(fileName);
            writer = new StreamWriter(stream);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; function `Create`.

#### 4. Open

The `Open` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void Open()
        {
            Close();
            stream = File.OpenRead(fileName);
            reader = new StreamReader(stream);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; function `Open`.

#### 5. Close

The `Close` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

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

Project source: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; function `Close`.

Result of the external command: Object with methods Open(), Create(), Close(), WriteLn(value), ReadNumber(). This is a script object, not a serial, not a content text, or a Integer handle. Path/access errors occur when opening or writing.


## Examples

### Create a file with two number strings

```vb
# Create a file with two number strings
#
# Creates an object for line-by-line reading of integers and writing to a local file. The call
# File itself does not open the file.
#
# Object with methods Open(), Create(), Close(), WriteLn(value), ReadNumber(). This is a script
# object, not a serial, not a content text, or a Integer handle. Path/access errors occur when
# opening or writing.

SUB Main()
    # fileName is a relative approximate path. Create completely overwrites this file; select a name
    # that does not contain the required data.
    # Two WriteLn create the strings 50 and 350. These methods do not return the number of rows
    # written. Close exits.

    # fileName is a relative approximate path. Create completely overwrites this file; select a name that does not contain the required data.
    VAR file = File('yoko-counts-example.txt')
    file.Create()
    file.WriteLn(50)
    file.WriteLn(350)
    file.Close()
END SUB
```

**Parameter and execution notes:**

- fileName is a relative approximate path. Create completely overwrites this file; select a name that does not contain the required data.
- Two WriteLn create the strings 50 and 350. These methods do not return the number of rows written. Close exits.

### Read the famous two lines

```vb
# Read the famous two lines
#
# Creates an object for line-by-line reading of integers and writing to a local file. The call
# File itself does not open the file.
#
# Object with methods Open(), Create(), Close(), WriteLn(value), ReadNumber(). This is a script
# object, not a serial, not a content text, or a Integer handle. Path/access errors occur when
# opening or writing.

SUB Main()
    # Before running, the file must contain two numeric strings, as in the previous example.
    # ReadNumber returns the number of each row in turn. 0 does not prove success: it also means EOF
    # or an invalid string.

    # Before running, the file must contain two numeric strings, as in the previous example.
    VAR file = File('yoko-counts-example.txt')
    file.Open()
    VAR count = file.ReadNumber()
    VAR delay = file.ReadNumber()
    file.Close()
    UO.Print('Count=' + STR(count) + '; delay=' + STR(delay))
END SUB
```

**Parameter and execution notes:**

- Before running, the file must contain two numeric strings, as in the previous example.
- ReadNumber returns the number of each row in turn. 0 does not prove success: it also means EOF or an invalid string.

### Switch from writing to reading by the same object

```vb
# Switch from writing to reading by the same object
#
# Creates an object for line-by-line reading of integers and writing to a local file. The call
# File itself does not open the file.
#
# Object with methods Open(), Create(), Close(), WriteLn(value), ReadNumber(). This is a script
# object, not a serial, not a content text, or a Integer handle. Path/access errors occur when
# opening or writing.

SUB Main()
    # Create overwrites a separate example file, WriteLn overwrites 7.
    # Open closes write mode and opens reading mode from the beginning. value receives 7. There is
    # no need to create a second File object for the same path.

    # Create overwrites a separate example file, WriteLn overwrites 7.
    VAR file = File('yoko-switch-example.txt')
    file.Create()
    file.WriteLn(7)
    file.Open()
    VAR value = file.ReadNumber()
    file.Close()
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- Create overwrites a separate example file, WriteLn overwrites 7.
- Open closes write mode and opens reading mode from the beginning. value receives 7. There is no need to create a second File object for the same path.

---

[ru](API-File) · [en](API-File-en) · [uk](API-File-uk) · [de](API-File-de) · [fr](API-File-fr) · [it](API-File-it) · [es](API-File-es) · [zh-tw](API-File-zh-tw) · [ja](API-File-ja) · [ko](API-File-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
