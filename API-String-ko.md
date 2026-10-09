# String

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

한 문자를 지정된 횟수만큼 반복합니다.

## 정확한 구문

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

## 매개변수

- `count` — 반복 횟수 <=0는 빈 문자열을 제공합니다. 매우 큰 숫자에는 많은 메모리가 필요합니다.
- `value` — 문자열 형식은 value에서 첫 번째 UTF-16만 취하고, 빈 문자열은 NUL를 선택합니다. 숫자 형식은 characterCode를 0..65535 범위로 제한합니다. 이는 전체 Unicode 코드가 있는 Chr와 달리 하나의 UTF-16 char입니다.
- `characterCode` — 문자열 형식은 value에서 첫 번째 UTF-16만 취하고, 빈 문자열은 NUL를 선택합니다. 숫자 형식은 characterCode를 0..65535 범위로 제한합니다. 이는 전체 Unicode 코드가 있는 Chr와 달리 하나의 UTF-16 char입니다.

## 반환값

String - char 하나의 count 반복입니다. "abc" 줄은 전체 텍스트가 아닌 "a"만 반복합니다. BMP 외부의 전체 Unicode 문자의 경우 이 명령은 Chr를 대체하지 않습니다.

## 동작

- 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다.
- 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. BasicString

한 문자를 지정된 횟수만큼 반복합니다. 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다. 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

```csharp
private static string BasicString(int count, string value)
            => new string(string.IsNullOrEmpty(value) ? '\0' : value[0], Math.Max(0, count));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicString`.

#### 2. BasicString

`BasicString` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private static string BasicString(int count, int characterCode)
            => new string((char)Math.Max(char.MinValue, Math.Min(char.MaxValue, characterCode)), Math.Max(0, count));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicString`.

외부 명령의 결과: String - char 하나의 count 반복. "abc" 줄은 전체 텍스트가 아닌 "a"만 반복합니다. BMP 외부의 전체 Unicode 문자의 경우 이 명령은 Chr를 대체하지 않습니다.


## 예제

### 구분선

```vb
# 구분선
#
# 한 문자를 지정된 횟수만큼 반복합니다.
#
# String - char 하나의 count 반복입니다. "abc" 줄은 전체 텍스트가 아닌 "a"만 반복합니다. BMP 외부의 전체 Unicode 문자의 경우 이 명령은
# Chr를 대체하지 않습니다.

SUB Main()
    # count=5, value="-".
    # 예상 결과: 문자열 -----. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # count=5, value="-".
    VAR result = String(5, '-')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- count=5, value="-".
- 예상 결과: 문자열 -----. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 숫자 문자 코드

```vb
# 숫자 문자 코드
#
# 한 문자를 지정된 횟수만큼 반복합니다.
#
# String - char 하나의 count 반복입니다. "abc" 줄은 전체 텍스트가 아닌 "a"만 반복합니다. BMP 외부의 전체 Unicode 문자의 경우 이 명령은
# Chr를 대체하지 않습니다.

SUB Main()
    # characterCode=65는 A, count=3를 의미합니다.
    # 예상 결과: 문자열 AAA. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # characterCode=65는 A, count=3를 의미합니다.
    VAR result = String(3, 65)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- characterCode=65는 A, count=3를 의미합니다.
- 예상 결과: 문자열 AAA. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 다중 문자열

```vb
# 다중 문자열
#
# 한 문자를 지정된 횟수만큼 반복합니다.
#
# String - char 하나의 count 반복입니다. "abc" 줄은 전체 텍스트가 아닌 "a"만 반복합니다. BMP 외부의 전체 Unicode 문자의 경우 이 명령은
# Chr를 대체하지 않습니다.

SUB Main()
    # value의 첫 번째 단위 UTF-16만 가져옵니다.
    # 예상 결과: 문자열 aaa. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # value의 첫 번째 단위 UTF-16만 가져옵니다.
    VAR result = String(3, 'abc')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- value의 첫 번째 단위 UTF-16만 가져옵니다.
- 예상 결과: 문자열 aaa. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

---

[ru](API-String) · [en](API-String-en) · [uk](API-String-uk) · [de](API-String-de) · [fr](API-String-fr) · [it](API-String-it) · [es](API-String-es) · [zh-tw](API-String-zh-tw) · [ja](API-String-ja) · [ko](API-String-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
