# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

정확한 선택기 character에 대해서만 문자 이름을 반환합니다.

## 정확한 구문

```text
UO.GetInfo(arg:String) -> String
```

## 매개변수

- `arg` — String. 정확한 대소문자 구분 값 character는 GetName("self")를 호출합니다. 다른 값은 인식되지 않습니다.

## 반환값

String - character의 캐릭터 이름입니다. 다른 모든 인수의 경우 문자열 리터럴 UNKNOWN입니다. 문자가 없으면 이름이 비어 있을 수 있습니다.

## 동작

- StringComparison.Ordinal 비교에서는 대소문자를 구분합니다. 선택기 character만 지원됩니다. 이 명령은 네트워크를 요청하지 않으며 로컬 문자 모델에서 이름을 읽습니다. Window FillInfoWindow는 별도로 제어됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetInfo

정확한 선택기 character에 대해서만 문자 이름을 반환합니다. 비교 StringComparison.Ordinal는 대소문자를 구분합니다. character 선택기만 지원됩니다. 이 명령은 네트워크를 요청하지 않으며 로컬 문자 모델에서 이름을 읽습니다. FillInfoWindow 창은 별도로 제어됩니다.

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetInfo`.

외부 명령의 결과: String - character의 캐릭터 이름. 다른 모든 인수의 경우 문자열 리터럴 UNKNOWN입니다. 문자가 없으면 이름이 비어 있을 수 있습니다.


## 예제

### 캐릭터 이름

```vb
# 캐릭터 이름
#
# 정확한 선택기 character에 대해서만 문자 이름을 반환합니다.
#
# String - character의 캐릭터 이름입니다. 다른 모든 인수의 경우 문자열 리터럴 UNKNOWN입니다. 문자가 없으면 이름이 비어 있을 수 있습니다.

SUB Main()
    # 정확한 리터럴 character는 self를 읽습니다.

    # 정확한 리터럴 character는 self를 읽습니다.
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**매개변수 및 실행 설명:**

- 정확한 리터럴 character는 self를 읽습니다.

### 다른 레지스터

```vb
# 다른 레지스터
#
# 정확한 선택기 character에 대해서만 문자 이름을 반환합니다.
#
# String - character의 캐릭터 이름입니다. 다른 모든 인수의 경우 문자열 리터럴 UNKNOWN입니다. 문자가 없으면 이름이 비어 있을 수 있습니다.

SUB Main()
    # Character가 일치하지 않고 UNKNOWN를 반환합니다.

    # Character가 일치하지 않고 UNKNOWN를 반환합니다.
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**매개변수 및 실행 설명:**

- Character가 일치하지 않고 UNKNOWN를 반환합니다.

### 알 수 없는 선택기

```vb
# 알 수 없는 선택기
#
# 정확한 선택기 character에 대해서만 문자 이름을 반환합니다.
#
# String - character의 캐릭터 이름입니다. 다른 모든 인수의 경우 문자열 리터럴 UNKNOWN입니다. 문자가 없으면 이름이 비어 있을 수 있습니다.

SUB Main()
    # 이 구현에서는 profile가 지원되지 않습니다.

    # 이 구현에서는 profile가 지원되지 않습니다.
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**매개변수 및 실행 설명:**

- 이 구현에서는 profile가 지원되지 않습니다.

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
