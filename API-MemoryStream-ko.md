# MemoryStream

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

HTTP_Get(URL,stream)와 같은 호환 가능한 명령어를 위해 메모리에 빈 이진 스트림을 생성합니다.

## 정확한 구문

```text
MemoryStream() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Object MemoryStream, Array 및 문자열이 아닙니다. 해당 메서드: Length()/Position()는 Integer 크기/위치를 바이트 단위로 반환합니다. ReadByte() - 끝에 0..255 또는 -1; ToArray() - Array Integer 바이트. Clear(), Rewind(), SaveToFile(fileName)는 Unit를 반환합니다.

## 동작

- 생성자 매개변수가 없습니다. Clear는 길이와 위치를 재설정합니다. Rewind는 0에 포지션을 둡니다. ReadByte는 성공 시 1바이트 전진합니다.
- ToArray는 읽기 위치에 관계없이 모든 바이트의 복사본을 생성합니다. SaveToFile(fileName)는 이러한 바이트를 지정된 파일에 완전히 기록하여 이전 내용을 대체합니다. 상위 폴더가 존재해야 합니다.
- 두 개의 개별 MemoryStream()는 동일한 바이트를 사용하더라도 다른 개체입니다. 두 번째 변수에 할당하면 동일한 개체에 대한 참조가 유지됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

MemoryStream의 생성과 예제의 후속 작업이 분석됩니다. 생성자는 빈 스트림을 생성합니다. 그러면 WriteLn 및 ReadNumber가 개체에 대해 명시적으로 호출됩니다.

#### 1. MemoryStream

HTTP_Get(URL,stream)와 같은 호환 가능한 명령어를 위해 메모리에 빈 이진 스트림을 생성합니다. 생성자 매개변수가 없습니다. Clear는 길이와 위치를 재설정합니다. Rewind는 0에 포지션을 둡니다. ReadByte는 성공 시 1바이트 전진합니다. ToArray는 읽기 위치에 관계없이 모든 바이트의 복사본을 생성합니다. SaveToFile(fileName)는 이러한 바이트를 지정된 파일에 완전히 기록하여 이전 내용을 대체합니다. 상위 폴더가 존재해야 합니다. 두 개의 개별 MemoryStream()는 동일한 바이트를 사용하더라도 다른 개체입니다. 두 번째 변수에 할당하면 동일한 개체에 대한 참조가 유지됩니다.

```csharp
public InjectionValue MemoryStream() => new InjectionValue(new MemoryStreamObject());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `MemoryStream`.

#### 2. MemoryStreamObject

`MemoryStreamObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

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

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs`; 기능 `MemoryStreamObject`.

외부 명령의 결과는 Array가 아니라 문자열이 아닌 Object MemoryStream입니다. 해당 메서드: Length()/Position()는 Integer 크기/위치를 바이트 단위로 반환합니다. ReadByte() - 끝에 0..255 또는 -1; ToArray() - Array Integer 바이트. Clear(), Rewind(), SaveToFile(fileName)는 Unit를 반환합니다.


## 예제

### 빈 스트림 확인

```vb
# 빈 스트림 확인
#
# HTTP_Get(URL,stream)와 같은 호환 가능한 명령어를 위해 메모리에 빈 이진 스트림을 생성합니다.
#
# Object MemoryStream, Array 및 문자열이 아닙니다. 해당 메서드: Length()/Position()는 Integer 크기/위치를 바이트 단위로
# 반환합니다. ReadByte() - 끝에 0..255 또는 -1; ToArray() - Array Integer 바이트. Clear(), Rewind(),
# SaveToFile(fileName)는 Unit를 반환합니다.

SUB Main()
    # 논쟁이 없습니다. 새 스트림이 비어 있습니다.
    # Length()는 0를 제공하고, ReadByte()는 -1를 제공합니다. -1는 유효한 바이트가 아닙니다.

    # 논쟁이 없습니다. 새 스트림이 비어 있습니다.
    VAR stream = MemoryStream()
    UO.Print(STR(stream.Length()))
    UO.Print(STR(stream.ReadByte()))
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. 새 스트림이 비어 있습니다.
- Length()는 0를 제공하고, ReadByte()는 -1를 제공합니다. -1는 유효한 바이트가 아닙니다.

### HTTP로 바이너리 데이터 가져오기

```vb
# HTTP로 바이너리 데이터 가져오기
#
# HTTP_Get(URL,stream)와 같은 호환 가능한 명령어를 위해 메모리에 빈 이진 스트림을 생성합니다.
#
# Object MemoryStream, Array 및 문자열이 아닙니다. 해당 메서드: Length()/Position()는 Integer 크기/위치를 바이트 단위로
# 반환합니다. ReadByte() - 끝에 0..255 또는 -1; ToArray() - Array Integer 바이트. Clear(), Rewind(),
# SaveToFile(fileName)는 Unit를 반환합니다.

SUB Main()
    # HTTP_Get는 URL와 객체 stream를 받습니다. 원하는 URL를 사용하세요. 이 예제를 실행하면 네트워크에 액세스합니다.
    # ToArray는 디코딩된 텍스트가 아닌 바이트 복사본을 반환합니다. 0의 크기 자체가 성공적인 HTTP 응답을 확인하지는 않습니다. HTTP_Get 계약을 고려하세요.

    # HTTP_Get는 URL와 객체 stream를 받습니다. 원하는 URL를 사용하세요. 이 예제를 실행하면 네트워크에 액세스합니다.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    VAR bytes = stream.ToArray()
    UO.Print('Downloaded bytes: ' + STR(GetArrayLength(bytes)))
END SUB
```

**매개변수 및 실행 설명:**

- HTTP_Get는 URL와 객체 stream를 받습니다. 원하는 URL를 사용하세요. 이 예제를 실행하면 네트워크에 액세스합니다.
- ToArray는 디코딩된 텍스트가 아닌 바이트 복사본을 반환합니다. 0의 크기 자체가 성공적인 HTTP 응답을 확인하지는 않습니다. HTTP_Get 계약을 고려하세요.

### 첫 번째 바이트를 다시 읽은 후 지우기

```vb
# 첫 번째 바이트를 다시 읽은 후 지우기
#
# HTTP_Get(URL,stream)와 같은 호환 가능한 명령어를 위해 메모리에 빈 이진 스트림을 생성합니다.
#
# Object MemoryStream, Array 및 문자열이 아닙니다. 해당 메서드: Length()/Position()는 Integer 크기/위치를 바이트 단위로
# 반환합니다. ReadByte() - 끝에 0..255 또는 -1; ToArray() - Array Integer 바이트. Clear(), Rewind(),
# SaveToFile(fileName)는 Unit를 반환합니다.

SUB Main()
    # HTTP_Get 이후에는 읽기 전에 바이트 존재 여부를 확인합니다. Rewind는 위치를 처음으로 되돌립니다.
    # 첫 번째 바이트의 두 판독값은 동일합니다. Clear는 마지막에 모든 스트림 데이터를 삭제합니다. 객체 자체는 다음 요청에 계속 사용할 수 있습니다.

    # HTTP_Get 이후에는 읽기 전에 바이트 존재 여부를 확인합니다. Rewind는 위치를 처음으로 되돌립니다.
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

**매개변수 및 실행 설명:**

- HTTP_Get 이후에는 읽기 전에 바이트 존재 여부를 확인합니다. Rewind는 위치를 처음으로 되돌립니다.
- 첫 번째 바이트의 두 판독값은 동일합니다. Clear는 마지막에 모든 스트림 데이터를 삭제합니다. 객체 자체는 다음 요청에 계속 사용할 수 있습니다.

---

[ru](API-MemoryStream) · [en](API-MemoryStream-en) · [uk](API-MemoryStream-uk) · [de](API-MemoryStream-de) · [fr](API-MemoryStream-fr) · [it](API-MemoryStream-it) · [es](API-MemoryStream-es) · [zh-tw](API-MemoryStream-zh-tw) · [ja](API-MemoryStream-ja) · [ko](API-MemoryStream-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
