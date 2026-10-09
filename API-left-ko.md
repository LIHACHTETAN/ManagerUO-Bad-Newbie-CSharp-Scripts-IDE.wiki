# left

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

처음부터 문자열의 일부를 반환합니다.

## 정확한 구문

```text
left(str:String, length:Integer) -> String
```

## 매개변수

- `str` — 소스 텍스트.
- `length` — 단위 수 UTF-16. 음수 값은 0로 대체됩니다. 너무 크면 문자열 길이에 따라 제한됩니다.

## 반환값

String - 선택된 부품. length<=0는 빈 문자열을 반환합니다. length>=Len(str)를 사용하면 전체 소스 텍스트가 반환됩니다.

## 동작

- 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다.
- 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Left

처음부터 문자열의 일부를 반환합니다. 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다. 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

```csharp
public static string Left(string str, int length)
        {
            if (str == null) str = string.Empty;
            length = Math.Max(0, length);
            length = str.Length < length ? str.Length : length;

            return str.Substring(0, length);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; 기능 `Left`.

외부 명령의 결과: String - 선택한 부품. length<=0는 빈 문자열을 반환합니다. length>=Len(str)를 사용하면 전체 소스 텍스트가 반환됩니다.


## 예제

### 3개의 문자를 선택하세요.

```vb
# 3개의 문자를 선택하세요.
#
# 처음부터 문자열의 일부를 반환합니다.
#
# String - 선택된 부품. length<=0는 빈 문자열을 반환합니다. length>=Len(str)를 사용하면 전체 소스 텍스트가 반환됩니다.

SUB Main()
    # str="abcdef", length=3; 독서는 처음부터 시작됩니다.
    # 예상 결과: 문자열 abc. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # str="abcdef", length=3; 독서는 처음부터 시작됩니다.
    VAR result = left('abcdef', 3)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- str="abcdef", length=3; 독서는 처음부터 시작됩니다.
- 예상 결과: 문자열 abc. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 텍스트보다 긴 길이

```vb
# 텍스트보다 긴 길이
#
# 처음부터 문자열의 일부를 반환합니다.
#
# String - 선택된 부품. length<=0는 빈 문자열을 반환합니다. length>=Len(str)를 사용하면 전체 소스 텍스트가 반환됩니다.

SUB Main()
    # length=100는 사용 가능한 기호가 3개로 제한됩니다.
    # 예상 결과: 문자열 abc. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # length=100는 사용 가능한 기호가 3개로 제한됩니다.
    VAR result = left('abc', 100)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- length=100는 사용 가능한 기호가 3개로 제한됩니다.
- 예상 결과: 문자열 abc. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 수량 0

```vb
# 수량 0
#
# 처음부터 문자열의 일부를 반환합니다.
#
# String - 선택된 부품. length<=0는 빈 문자열을 반환합니다. length>=Len(str)를 사용하면 전체 소스 텍스트가 반환됩니다.

SUB Main()
    # 0은 전체 문자열이 아닌 빈 부분을 의미합니다.
    # 예상 결과: 빈 문자열. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 0은 전체 문자열이 아닌 빈 부분을 의미합니다.
    VAR result = left('abc', 0)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 0은 전체 문자열이 아닌 빈 부분을 의미합니다.
- 예상 결과: 빈 문자열. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

---

[ru](API-left) · [en](API-left-en) · [uk](API-left-uk) · [de](API-left-de) · [fr](API-left-fr) · [it](API-left-it) · [es](API-left-es) · [zh-tw](API-left-zh-tw) · [ja](API-left-ja) · [ko](API-left-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
