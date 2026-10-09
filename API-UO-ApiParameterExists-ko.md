# UO.ApiParameterExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

내장 값 또는 객체 선택기 등록을 검사합니다.

## 정확한 구문

```text
UO.ApiParameterExists(name:String) -> Integer
```

## 매개변수

- `name` — 필수 String: 호출 표현식이 아닌 정확한 등록 이름입니다. 대소문자와 양끝 공백은 무시하며 UO.를 추가하지 않습니다. 빈 이름/미등록 이름은 0, 사용자 프로시저는 제외합니다.

## 반환값

등록되어 있으면 Integer 1, 아니면 0입니다. TRUE/FALSE 또는 1/0과 비교할 수 있습니다. 게임 객체, 작업 성공, 서버 권한을 보장하지 않습니다.

## 동작

- 대소문자를 구분하지 않습니다. InjectionApi는 접두사 없는 Basic을, InjectionApiUO는 UO.가 있는 게임 호출을 등록합니다. 이전 짧은 호출에는 SC005와 등록된 UO. 대안이 표시되며 자동 실행하지 않습니다. 캐릭터 속성 값도 UO.가 필요합니다. ApiNameExists, ApiSignatureExists, ApiParameterExists는 양끝 공백을 제거하고 접두사를 추가하지 않은 정확한 등록 이름을 검사합니다. 서버 상태가 아닌 메타데이터 검사입니다. VB.NET 리플렉션 연산자 GetType(TypeName)은 구현되지 않았습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ApiParameterExists

runtime 값이나 명명된 개체가 등록되었는지 확인합니다. 이름의 대소문자는 중요하지 않습니다. InjectionApi는 접두사 없이 Basic 라이브러리를 등록하고, InjectionApiUO는 UO를 사용하여 게임 호출을 등록합니다. 이전 짧은 호출의 경우 분석기는 SC005를 출력하고 등록된 대체 UO를 제안합니다. 이전 호출의 숨겨진 실행은 없습니다. 캐릭터 능력치 값에도 UO가 필요합니다. ApiNameExists, ApiSignatureExists 및 ApiParameterExists는 접두사를 추가하지 않고도 가장자리 주변의 공백을 제거하고 정확한 등록 이름을 확인합니다. 이는 서버 상태가 아닌 메타데이터를 확인하는 것입니다. 반사 연산자 VB.NET GetType(TypeName)는 엔진에 구현되지 않습니다.

```csharp
public int ApiParameterExists(string name)
        {
            string value = (name ?? string.Empty).Trim();
            if (value.Length == 0)
                return 0;

            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))
                return 1;

            return metadata.IntrinsicVariableExists(value) ? 1 : 0;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ApiParameterExists`.

외부 명령의 결과: 등록이 존재하는 경우 Integer 1, 그렇지 않은 경우 0. TRUE/FALSE 또는 1/0와의 비교가 허용됩니다. 결과는 게임 객체의 존재, 액션의 성공, 서버의 해결 여부를 확인하지 않습니다.


## 예제

### UO.ApiParameterExists — 1

```vb
# UO.ApiParameterExists — 1
#
# 내장 값 또는 객체 선택기 등록을 검사합니다.
#
# 등록되어 있으면 Integer 1, 아니면 0입니다. TRUE/FALSE 또는 1/0과 비교할 수 있습니다. 게임 객체, 작업 성공, 서버 권한을 보장하지 않습니다.

SUB Main()
    # 예제 1은 명시적 UO. 게임 이름을 검사하여 1을 반환합니다. 정확한 이름과 필요한 인수 개수가 호출에 표시됩니다.

    RETURN UO.ApiParameterExists('UO.GetHP')
END SUB
```

**매개변수 및 실행 설명:**

- 예제 1은 명시적 UO. 게임 이름을 검사하여 1을 반환합니다. 정확한 이름과 필요한 인수 개수가 호출에 표시됩니다.

### UO.ApiParameterExists — 2

```vb
# UO.ApiParameterExists — 2
#
# 내장 값 또는 객체 선택기 등록을 검사합니다.
#
# 등록되어 있으면 Integer 1, 아니면 0입니다. TRUE/FALSE 또는 1/0과 비교할 수 있습니다. 게임 객체, 작업 성공, 서버 권한을 보장하지 않습니다.

SUB Main()
    # 예제 2는 Basic 또는 선택기를 검사합니다. Int(value)는 있고 Int()는 없으며 backpack은 선택기입니다. 호출에 따라 1 또는 "1:0"입니다.

    VAR name = 'backpack'
    RETURN UO.ApiParameterExists(name)
END SUB
```

**매개변수 및 실행 설명:**

- 예제 2는 Basic 또는 선택기를 검사합니다. Int(value)는 있고 Int()는 없으며 backpack은 선택기입니다. 호출에 따라 1 또는 "1:0"입니다.

### UO.ApiParameterExists — 3

```vb
# UO.ApiParameterExists — 3
#
# 내장 값 또는 객체 선택기 등록을 검사합니다.
#
# 등록되어 있으면 Integer 1, 아니면 0입니다. TRUE/FALSE 또는 1/0과 비교할 수 있습니다. 게임 객체, 작업 성공, 서버 권한을 보장하지 않습니다.

SUB Main()
    # 예제 3은 도우미 전체를 정의하여 삭제된 짧은 이름이나 미지원 인수 개수를 유효한 형태와 비교합니다. name, first, second, count는 이름/개수를
    # 그대로 전달합니다. 호출 검사는 0, 값 검사는 "0:1"을 반환합니다.

    RETURN CompareNames('GetHP','UO.GetHP')
END SUB

FUNCTION CompareNames(first,second)
    RETURN CStr(UO.ApiParameterExists(first)) + ":" + CStr(UO.ApiParameterExists(second))
END FUNCTION
```

**매개변수 및 실행 설명:**

- 예제 3은 도우미 전체를 정의하여 삭제된 짧은 이름이나 미지원 인수 개수를 유효한 형태와 비교합니다. name, first, second, count는 이름/개수를 그대로 전달합니다. 호출 검사는 0, 값 검사는 "0:1"을 반환합니다.

---

[ru](API-UO-ApiParameterExists) · [en](API-UO-ApiParameterExists-en) · [uk](API-UO-ApiParameterExists-uk) · [de](API-UO-ApiParameterExists-de) · [fr](API-UO-ApiParameterExists-fr) · [it](API-UO-ApiParameterExists-it) · [es](API-UO-ApiParameterExists-es) · [zh-tw](API-UO-ApiParameterExists-zh-tw) · [ja](API-UO-ApiParameterExists-ja) · [ko](API-UO-ApiParameterExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
