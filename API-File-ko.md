# File

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

정수를 한 줄씩 읽고 로컬 파일에 쓰기 위한 개체를 만듭니다. File 호출 자체는 파일을 열지 않습니다.

## 정확한 구문

```text
File(fileName:Any) -> Any
```

## 매개변수

- `fileName` — 문자열 형식의 파일 경로입니다. 절대 경로는 정확한 위치를 선택합니다. 상대는 클라이언트 프로세스의 작업 디렉터리에서 확인됩니다. 상위 폴더가 존재해야 합니다.

## 반환값

Open(), Create(), Close(), WriteLn(value), ReadNumber() 메서드를 사용하는 Object. 이는 serial, 콘텐츠 텍스트 또는 Integer 핸들이 아닌 스크립트 개체입니다. 열거나 쓸 때 경로/액세스 오류가 발생합니다.

## 동작

- Open()는 처음부터 읽기 위해 기존 파일을 엽니다. Create()는 쓰기용 파일을 생성하거나 이전 내용을 완전히 재설정합니다. 이것은 append가 아닙니다. Open/Create를 반복하면 먼저 이전 모드가 닫힙니다.
- WriteLn(value)는 값의 문자열 표현과 개행 문자를 쓴 다음 버퍼를 플러시합니다. 이 메서드는 Unit를 반환합니다. 모드가 없으면 Create는 자동으로 기록을 잃는 대신 오류를 발생시킵니다.
- ReadNumber()는 다음 줄을 읽고 Integer를 반환합니다. 숫자가 아닌 문자열, 빈 문자열, 오버플로 또는 파일 끝은 0를 제공합니다. 이 방법에는 별도의 기능인 EOF가 없습니다. 알려진 수의 레코드를 사용합니다.
- Open/Create/Close는 Unit를 반환합니다. Close가 파일을 릴리스합니다. 반복적으로 Close는 안전합니다. 완료되면 파일을 명시적으로 닫습니다. IDE 편집기에서 스크립트를 여는 작업은 이 개체가 아닌 별도의 File/Open 버튼을 통해 수행됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

File의 생성과 예제의 후속 작업이 분석됩니다. File(path)는 개인 핸들을 생성합니다. Open, Create 및 Close는 이 개체의 메서드에 대한 별도의 호출입니다.

#### 1. File

정수를 한 줄씩 읽고 로컬 파일에 쓰기 위한 개체를 만듭니다. File 호출 자체는 파일을 열지 않습니다. Open()는 처음부터 읽기 위해 기존 파일을 엽니다. Create()는 쓰기용 파일을 생성하거나 이전 내용을 완전히 재설정합니다. 이것은 append가 아닙니다. Open/Create를 반복하면 먼저 이전 모드가 닫힙니다. WriteLn(value)는 값의 문자열 표현과 개행 문자를 쓴 다음 버퍼를 플러시합니다. 이 메서드는 Unit를 반환합니다. 모드가 없으면 Create는 자동으로 기록을 잃는 것이 아니라 오류를 발생시킵니다. ReadNumber()는 다음 줄을 읽고 Integer를 반환합니다. 숫자가 아닌 문자열, 빈 문자열, 오버플로 또는 파일 끝은 0를 제공합니다. 이 방법에는 별도의 부호 EOF가 없습니다. 알려진 수의 레코드를 사용합니다. Open/Create/Close는 Unit를 반환합니다. Close가 파일을 릴리스합니다. 반복 Close는 안전합니다. 완료되면 파일을 명시적으로 닫습니다. IDE 편집기에서 스크립트를 여는 것은 이 개체가 아닌 별도의 File/Open 버튼으로 수행됩니다.

```csharp
public InjectionValue File(InjectionValue fileName) => new InjectionValue(FileObject.Create((string)fileName));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `File`.

#### 2. Create

`Create` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal static FileObject Create(string fileName)
            => new FileObject(fileName);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 기능 `Create`.

#### 3. Create

`Create` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void Create()
        {
            Close();
            stream = File.Create(fileName);
            writer = new StreamWriter(stream);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 기능 `Create`.

#### 4. Open

`Open` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void Open()
        {
            Close();
            stream = File.OpenRead(fileName);
            reader = new StreamReader(stream);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 기능 `Open`.

#### 5. Close

`Close` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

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

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 기능 `Close`.

외부 명령의 결과: Open(), Create(), Close(), WriteLn(value), ReadNumber() 메소드를 사용하는 Object. 이는 serial, 콘텐츠 텍스트 또는 Integer 핸들이 아닌 스크립트 개체입니다. 열거나 쓸 때 경로/액세스 오류가 발생합니다.


## 예제

### 두 개의 숫자 문자열이 포함된 파일 만들기

```vb
# 두 개의 숫자 문자열이 포함된 파일 만들기
#
# 정수를 한 줄씩 읽고 로컬 파일에 쓰기 위한 개체를 만듭니다. File 호출 자체는 파일을 열지 않습니다.
#
# Open(), Create(), Close(), WriteLn(value), ReadNumber() 메서드를 사용하는 Object. 이는 serial, 콘텐츠 텍스트
# 또는 Integer 핸들이 아닌 스크립트 개체입니다. 열거나 쓸 때 경로/액세스 오류가 발생합니다.

SUB Main()
    # fileName는 상대 근사 경로입니다. Create는 이 파일을 완전히 덮어씁니다. 필요한 데이터가 포함되지 않은 이름을 선택하십시오.
    # 두 개의 WriteLn는 문자열 50 및 350를 생성합니다. 이러한 메서드는 작성된 행 수를 반환하지 않습니다. Close가 종료됩니다.

    # fileName는 상대 근사 경로입니다. Create는 이 파일을 완전히 덮어씁니다. 필요한 데이터가 포함되지 않은 이름을 선택하십시오.
    VAR file = File('yoko-counts-example.txt')
    file.Create()
    file.WriteLn(50)
    file.WriteLn(350)
    file.Close()
END SUB
```

**매개변수 및 실행 설명:**

- fileName는 상대 근사 경로입니다. Create는 이 파일을 완전히 덮어씁니다. 필요한 데이터가 포함되지 않은 이름을 선택하십시오.
- 두 개의 WriteLn는 문자열 50 및 350를 생성합니다. 이러한 메서드는 작성된 행 수를 반환하지 않습니다. Close가 종료됩니다.

### 유명한 두 줄을 읽어보세요

```vb
# 유명한 두 줄을 읽어보세요
#
# 정수를 한 줄씩 읽고 로컬 파일에 쓰기 위한 개체를 만듭니다. File 호출 자체는 파일을 열지 않습니다.
#
# Open(), Create(), Close(), WriteLn(value), ReadNumber() 메서드를 사용하는 Object. 이는 serial, 콘텐츠 텍스트
# 또는 Integer 핸들이 아닌 스크립트 개체입니다. 열거나 쓸 때 경로/액세스 오류가 발생합니다.

SUB Main()
    # 실행하기 전에 파일에는 이전 예제와 같이 두 개의 숫자 문자열이 포함되어야 합니다.
    # ReadNumber는 각 행의 번호를 차례로 반환합니다. 0는 성공을 증명하지 않습니다. 이는 EOF 또는 잘못된 문자열을 의미하기도 합니다.

    # 실행하기 전에 파일에는 이전 예제와 같이 두 개의 숫자 문자열이 포함되어야 합니다.
    VAR file = File('yoko-counts-example.txt')
    file.Open()
    VAR count = file.ReadNumber()
    VAR delay = file.ReadNumber()
    file.Close()
    UO.Print('Count=' + STR(count) + '; delay=' + STR(delay))
END SUB
```

**매개변수 및 실행 설명:**

- 실행하기 전에 파일에는 이전 예제와 같이 두 개의 숫자 문자열이 포함되어야 합니다.
- ReadNumber는 각 행의 번호를 차례로 반환합니다. 0는 성공을 증명하지 않습니다. 이는 EOF 또는 잘못된 문자열을 의미하기도 합니다.

### 동일한 객체로 쓰기에서 읽기로 전환

```vb
# 동일한 객체로 쓰기에서 읽기로 전환
#
# 정수를 한 줄씩 읽고 로컬 파일에 쓰기 위한 개체를 만듭니다. File 호출 자체는 파일을 열지 않습니다.
#
# Open(), Create(), Close(), WriteLn(value), ReadNumber() 메서드를 사용하는 Object. 이는 serial, 콘텐츠 텍스트
# 또는 Integer 핸들이 아닌 스크립트 개체입니다. 열거나 쓸 때 경로/액세스 오류가 발생합니다.

SUB Main()
    # Create는 별도의 예제 파일을 덮어쓰고, WriteLn는 7를 덮어씁니다.
    # Open는 쓰기 모드를 닫고 처음부터 읽기 모드를 엽니다. value는 7를 수신합니다. 동일한 경로에 대해 두 번째 File 객체를 생성할 필요가 없습니다.

    # Create는 별도의 예제 파일을 덮어쓰고, WriteLn는 7를 덮어씁니다.
    VAR file = File('yoko-switch-example.txt')
    file.Create()
    file.WriteLn(7)
    file.Open()
    VAR value = file.ReadNumber()
    file.Close()
    UO.Print(STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- Create는 별도의 예제 파일을 덮어쓰고, WriteLn는 7를 덮어씁니다.
- Open는 쓰기 모드를 닫고 처음부터 읽기 모드를 엽니다. value는 7를 수신합니다. 동일한 경로에 대해 두 번째 File 객체를 생성할 필요가 없습니다.

---

[ru](API-File) · [en](API-File-en) · [uk](API-File-uk) · [de](API-File-de) · [fr](API-File-fr) · [it](API-File-it) · [es](API-File-es) · [zh-tw](API-File-zh-tw) · [ja](API-File-ja) · [ko](API-File-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
