# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일반 공백에서 문자열을 만듭니다.

## 정확한 구문

```text
Space(count:Integer) -> String
```

## 매개변수

- `count` — 공백 수 U+0020. <=0는 빈 문자열을 제공합니다. 값이 클수록 적절한 양의 메모리가 필요합니다.

## 반환값

count 공백의 String 또는 count<=0가 포함된 빈 문자열입니다. 이는 실행이 일시 중지되는 것이 아닙니다.

## 동작

- 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다.
- 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Register

일반 공백에서 문자열을 만듭니다. 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다. 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `Register`.

외부 명령의 결과: count 공백의 String 또는 count<=0가 있는 빈 줄. 이는 실행이 일시 중지되는 것이 아닙니다.


## 예제

### 서명 분할

```vb
# 서명 분할
#
# 일반 공백에서 문자열을 만듭니다.
#
# count 공백의 String 또는 count<=0가 포함된 빈 문자열입니다. 이는 실행이 일시 중지되는 것이 아닙니다.

SUB Main()
    # count=3는 A와 B 사이에 세 개의 공백을 삽입합니다.
    # 예상 결과: 문자열 A B. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # count=3는 A와 B 사이에 세 개의 공백을 삽입합니다.
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- count=3는 A와 B 사이에 세 개의 공백을 삽입합니다.
- 예상 결과: 문자열 A B. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 길이 확인

```vb
# 길이 확인
#
# 일반 공백에서 문자열을 만듭니다.
#
# count 공백의 String 또는 count<=0가 포함된 빈 문자열입니다. 이는 실행이 일시 중지되는 것이 아닙니다.

SUB Main()
    # 5개의 공간은 5개의 유닛 UTF-16를 차지합니다.
    # 예상 결과: 5. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 5개의 공간은 5개의 유닛 UTF-16를 차지합니다.
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 5개의 공간은 5개의 유닛 UTF-16를 차지합니다.
- 예상 결과: 5. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 수량 0

```vb
# 수량 0
#
# 일반 공백에서 문자열을 만듭니다.
#
# count 공백의 String 또는 count<=0가 포함된 빈 문자열입니다. 이는 실행이 일시 중지되는 것이 아닙니다.

SUB Main()
    # 0은 빈 문자열을 생성합니다.
    # 예상 결과: 0. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 0은 빈 문자열을 생성합니다.
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 0은 빈 문자열을 생성합니다.
- 예상 결과: 0. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
