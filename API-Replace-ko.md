# Replace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

부분 문자열의 정확한 발생을 모두 바꿉니다.

## 정확한 구문

```text
Replace(value:String, search:String, replacement:String) -> String
```

## 매개변수

- `value` — 소스 텍스트.
- `search` — 검색된 비어 있지 않은 텍스트입니다. 경우가 고려됩니다. 빈 search는 원래 문자열을 유지합니다.
- `replacement` — 대체 텍스트 빈 문자열은 일치 항목을 제거합니다.

## 반환값

String - 교체 후 전문; 일치하는 항목이 없으면 원래 문자열입니다. 대체 횟수가 아닌 텍스트가 반환됩니다. replacement 내의 새로운 일치 항목은 다시 교체되지 않습니다.

## 동작

- 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다.
- 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. BasicReplace

부분 문자열의 정확한 발생을 모두 바꿉니다. 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다. 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

```csharp
private static string BasicReplace(string value, string search, string replacement)
            => string.IsNullOrEmpty(search) ? value ?? string.Empty
                : (value ?? string.Empty).Replace(search, replacement ?? string.Empty);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicReplace`.

외부 명령의 결과: String - 교체 후 전체 텍스트. 일치하는 항목이 없으면 원래 문자열입니다. 대체 횟수가 아닌 텍스트가 반환됩니다. replacement 내의 새로운 일치 항목은 다시 교체되지 않습니다.


## 예제

### 분리대 교체

```vb
# 분리대 교체
#
# 부분 문자열의 정확한 발생을 모두 바꿉니다.
#
# String - 교체 후 전문; 일치하는 항목이 없으면 원래 문자열입니다. 대체 횟수가 아닌 텍스트가 반환됩니다. replacement 내의 새로운 일치 항목은 다시
# 교체되지 않습니다.

SUB Main()
    # value - 목록; search=","; replacement=";".
    # 예상 결과: 문자열 a;b;c. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # value - 목록; search=","; replacement=";".
    VAR result = Replace('a,b,c', ',', ';')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- value - 목록; search=","; replacement=";".
- 예상 결과: 문자열 a;b;c. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 공백 제거

```vb
# 공백 제거
#
# 부분 문자열의 정확한 발생을 모두 바꿉니다.
#
# String - 교체 후 전문; 일치하는 항목이 없으면 원래 문자열입니다. 대체 횟수가 아닌 텍스트가 반환됩니다. replacement 내의 새로운 일치 항목은 다시
# 교체되지 않습니다.

SUB Main()
    # 모든 일반 공백은 빈 문자열로 대체됩니다.
    # 예상 결과: 문자열 abc. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 모든 일반 공백은 빈 문자열로 대체됩니다.
    VAR result = Replace('a b c', ' ', '')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 모든 일반 공백은 빈 문자열로 대체됩니다.
- 예상 결과: 문자열 abc. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 공백 검색은 안전합니다

```vb
# 공백 검색은 안전합니다
#
# 부분 문자열의 정확한 발생을 모두 바꿉니다.
#
# String - 교체 후 전문; 일치하는 항목이 없으면 원래 문자열입니다. 대체 횟수가 아닌 텍스트가 반환됩니다. replacement 내의 새로운 일치 항목은 다시
# 교체되지 않습니다.

SUB Main()
    # 빈 search는 문자 사이에 x를 삽입하지 않습니다.
    # 예상 결과: 문자열 abc. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 빈 search는 문자 사이에 x를 삽입하지 않습니다.
    VAR result = Replace('abc', '', 'x')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 빈 search는 문자 사이에 x를 삽입하지 않습니다.
- 예상 결과: 문자열 abc. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

---

[ru](API-Replace) · [en](API-Replace-en) · [uk](API-Replace-uk) · [de](API-Replace-de) · [fr](API-Replace-fr) · [it](API-Replace-it) · [es](API-Replace-es) · [zh-tw](API-Replace-zh-tw) · [ja](API-Replace-ja) · [ko](API-Replace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
