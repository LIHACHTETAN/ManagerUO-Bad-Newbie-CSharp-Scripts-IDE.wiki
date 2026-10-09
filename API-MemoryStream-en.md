# MemoryStream

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Creates an empty binary stream in memory for compatible instructions, such as HTTP_Get(URL,stream).

## Exact syntax

```text
MemoryStream() -> Any
```

## Parameters

No parameters.

## Returns

Object MemoryStream, not Array and not a string. Its methods: Length()/Position() return Integer size/position in bytes; ReadByte() - 0..255 or -1 at the end; ToArray() - Array Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) return Unit.

## Behavior

- There are no constructor parameters. Clear resets length and position; Rewind places a position on 0; ReadByte advances it one byte on success.
- ToArray creates a copy of all bytes regardless of read position. SaveToFile(fileName) writes these bytes completely to the specified file, replacing the previous contents. The parent folder must exist.
- Two separate MemoryStream() are different objects even with the same bytes. Assigning to a second variable preserves a reference to the same object.

### Internal functions: parameters, state and actual implementation

The creation of MemoryStream and subsequent operations of the examples are analyzed. The constructor creates an empty stream; WriteLn and ReadNumber are then called explicitly on the object.

#### 1. MemoryStream

Creates an empty binary stream in memory for compatible instructions, such as HTTP_Get(URL,stream). There are no constructor parameters. Clear resets length and position; Rewind places a position on 0; ReadByte advances it one byte on success. ToArray creates a copy of all bytes regardless of read position. SaveToFile(fileName) writes these bytes completely to the specified file, replacing the previous contents. The parent folder must exist. Two separate MemoryStream() are different objects even with the same bytes. Assigning to a second variable preserves a reference to the same object.

```csharp
public InjectionValue MemoryStream() => new InjectionValue(new MemoryStreamObject());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `MemoryStream`.

#### 2. MemoryStreamObject

The `MemoryStreamObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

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

Project source: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs`; function `MemoryStreamObject`.

The result of the external command is Object MemoryStream, not Array and not a string. Its methods: Length()/Position() return Integer size/position in bytes; ReadByte() - 0..255 or -1 at the end; ToArray() - Array Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) return Unit.


## Examples

### Check for empty stream

```vb
# Check for empty stream
#
# Creates an empty binary stream in memory for compatible instructions, such as
# HTTP_Get(URL,stream).
#
# Object MemoryStream, not Array and not a string. Its methods: Length()/Position() return
# Integer size/position in bytes; ReadByte() - 0..255 or -1 at the end; ToArray() - Array
# Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) return Unit.

SUB Main()
    # There are no arguments; the new stream is empty.
    # Length() gives 0, ReadByte() gives -1. -1 is not a valid byte.

    # There are no arguments; the new stream is empty.
    VAR stream = MemoryStream()
    UO.Print(STR(stream.Length()))
    UO.Print(STR(stream.ReadByte()))
END SUB
```

**Parameter and execution notes:**

- There are no arguments; the new stream is empty.
- Length() gives 0, ReadByte() gives -1. -1 is not a valid byte.

### Get binary data by HTTP

```vb
# Get binary data by HTTP
#
# Creates an empty binary stream in memory for compatible instructions, such as
# HTTP_Get(URL,stream).
#
# Object MemoryStream, not Array and not a string. Its methods: Length()/Position() return
# Integer size/position in bytes; ReadByte() - 0..255 or -1 at the end; ToArray() - Array
# Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) return Unit.

SUB Main()
    # HTTP_Get receives URL and object stream. Use your own desired URL; When run, this example
    # accesses the network.
    # ToArray returns a copy of the bytes, not the decoded text. The size of 0 does not in itself
    # confirm a successful HTTP response; take into account the contract HTTP_Get.

    # HTTP_Get receives URL and object stream. Use your own desired URL; When run, this example accesses the network.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    VAR bytes = stream.ToArray()
    UO.Print('Downloaded bytes: ' + STR(GetArrayLength(bytes)))
END SUB
```

**Parameter and execution notes:**

- HTTP_Get receives URL and object stream. Use your own desired URL; When run, this example accesses the network.
- ToArray returns a copy of the bytes, not the decoded text. The size of 0 does not in itself confirm a successful HTTP response; take into account the contract HTTP_Get.

### Reread the first byte and then clear

```vb
# Reread the first byte and then clear
#
# Creates an empty binary stream in memory for compatible instructions, such as
# HTTP_Get(URL,stream).
#
# Object MemoryStream, not Array and not a string. Its methods: Length()/Position() return
# Integer size/position in bytes; ReadByte() - 0..255 or -1 at the end; ToArray() - Array
# Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) return Unit.

SUB Main()
    # After HTTP_Get, the presence of bytes is checked before reading. Rewind returns the position
    # to the beginning.
    # The two readings of the first byte are the same; Clear deletes all stream data at the end. The
    # object itself remains available for the next request.

    # After HTTP_Get, the presence of bytes is checked before reading. Rewind returns the position to the beginning.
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

**Parameter and execution notes:**

- After HTTP_Get, the presence of bytes is checked before reading. Rewind returns the position to the beginning.
- The two readings of the first byte are the same; Clear deletes all stream data at the end. The object itself remains available for the next request.

---

[ru](API-MemoryStream) · [en](API-MemoryStream-en) · [uk](API-MemoryStream-uk) · [de](API-MemoryStream-de) · [fr](API-MemoryStream-fr) · [it](API-MemoryStream-it) · [es](API-MemoryStream-es) · [zh-tw](API-MemoryStream-zh-tw) · [ja](API-MemoryStream-ja) · [ko](API-MemoryStream-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
