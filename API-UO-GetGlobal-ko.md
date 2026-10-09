# UO.GetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

대기 시간이나 동작 모드처럼 이름이 있는 스크립트 설정을 읽습니다. 이 API 저장소는 BASIC 변수와 별개입니다.

## 정확한 구문

```text
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
UO.GetGlobal(name:String) -> String
```

## 매개변수

- `name` — 짧은 형식의 이름입니다. 대소문자를 구분하므로 "Loot"와 "loot"는 다른 키입니다. 파일 경로가 아닙니다.
- `GlobalRegion` — GlobalRegion은 사용자 지정 영역 이름이며 VarName은 그 안의 키입니다. 둘 다 문자열로 변환되며 이 형식에서는 대소문자를 구분하지 않습니다. 0과 1도 허용되지만 프로필 간 공유나 서버 저장을 켜는 값은 아닙니다. 이름에 U+001F 구분 문자를 넣지 마세요.
- `VarName` — GlobalRegion은 사용자 지정 영역 이름이며 VarName은 그 안의 키입니다. 둘 다 문자열로 변환되며 이 형식에서는 대소문자를 구분하지 않습니다. 0과 1도 허용되지만 프로필 간 공유나 서버 저장을 켜는 값은 아닙니다. 이름에 U+001F 구분 문자를 넣지 마세요.

## 반환값

항상 String입니다. GetGlobal(name)은 저장한 문자열 또는 키가 없으면 "N/A"를 반환합니다. GetGlobal(GlobalRegion, VarName)은 Any로 등록되었지만 실제로 문자열을 반환하며, 키가 없으면 ""입니다. Boolean이나 자동 복원된 숫자가 아닙니다.

## 동작

- 짧은 형식과 영역 형식은 현재 런타임 상태의 독립된 저장소입니다. SetGlobal("x", value)는 GetGlobal(0, "x")에 기록하지 않습니다. 상태 스냅샷에는 둘 다 포함되지만 호출 자체는 파일을 저장하지 않습니다. 디스크 기록은 프로필 저장 기능이 담당합니다. 다른 프로필에는 자동 공유되지 않습니다. 전역 VAR/Dim과 GList도 별개입니다.
- GetGlobal만으로는 짧은 형식에 저장된 "N/A"나 영역 형식의 ""를 키가 없는 상태와 구별할 수 없습니다. 누락 표시를 데이터로 쓰지 않거나 별도 존재 확인 키를 두세요. 숫자로 바꾸기 전에 문자열을 확인하세요.
- 저장할 값입니다. 짧은 형식은 String, Integer, Decimal을 받지만 문자열로 저장합니다. 숫자 오버로드는 현재 .NET 문화권을 사용합니다. 이식 가능한 숫자 문자열에는 CStr(number)를 전달하세요. 영역 형식의 VarValue도 문자열로 변환됩니다.
- [UO.GetGlobal](API-UO-GetGlobal-ko) · [UO.SetGlobal](API-UO-SetGlobal-ko) · [UO.GListGet](API-UO-GListGet-ko)

### 내부 함수: 호출부터 결과까지

대기 시간이나 동작 모드처럼 이름이 있는 스크립트 설정을 읽습니다. 이 API 저장소는 BASIC 변수와 별개입니다.

#### 1. GetGlobal

name

Globals는 사전을 잠급니다. SetGlobal은 숫자를 문자열로 바꿔 정확한 키에 기록합니다. GetGlobal은 같은 키를 찾고 없으면 "N/A"를 반환합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; 함수 `GetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName

ExecuteClientApiCompatibility는 Text로 인수를 변환하고 U+001F로 영역과 이름을 연결합니다. GlobalVariables는 대소문자를 구분하지 않습니다. 쓰기는 값을 교체하고 없는 키를 읽으면 빈 문자열을 반환합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture는 두 사전을 스냅샷에 복사합니다. Restore는 짧은 이름에 Globals.Replace를 호출하고 영역용 GlobalVariables를 교체합니다. 짧은 이름의 대소문자 차이는 유지되며 이 코드 자체는 파일을 쓰지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; 함수 `Capture`.

GetGlobal만으로는 짧은 형식에 저장된 "N/A"나 영역 형식의 ""를 키가 없는 상태와 구별할 수 없습니다. 누락 표시를 데이터로 쓰지 않거나 별도 존재 확인 키를 두세요. 숫자로 바꾸기 전에 문자열을 확인하세요.


## 예제

### GetGlobal — 1

```vb
# GetGlobal — 1
#
# 대기 시간이나 동작 모드처럼 이름이 있는 스크립트 설정을 읽습니다. 이 API 저장소는 BASIC 변수와 별개입니다.
#
# 항상 String입니다. GetGlobal(name)은 저장한 문자열 또는 키가 없으면 "N/A"를 반환합니다. GetGlobal(GlobalRegion,
# VarName)은 Any로 등록되었지만 실제로 문자열을 반환하며, 키가 없으면 ""입니다. Boolean이나 자동 복원된 숫자가 아닙니다.

SUB Main()
    # 대기 시간: manual.delay는 이름이고 350/600은 밀리초입니다. Val 전에 IsNumeric으로 검사합니다. WAIT는 이 스크립트만 잠시 멈추며 네트워크
    # 속도를 바꾸지 않습니다.

    VAR text = UO.GetGlobal("manual.delay")
    VAR delayMs = 350
    IF text <> "N/A" AND IsNumeric(text) THEN
        VAR parsed = Val(text)
        IF parsed >= 50 AND parsed <= 5000 THEN
            delayMs = parsed
        END IF
    END IF
    WAIT(delayMs)
END SUB
```

**매개변수 및 실행 설명:**

- 대기 시간: manual.delay는 이름이고 350/600은 밀리초입니다. Val 전에 IsNumeric으로 검사합니다. WAIT는 이 스크립트만 잠시 멈추며 네트워크 속도를 바꾸지 않습니다.

### GetGlobal — 2

```vb
# GetGlobal — 2
#
# 대기 시간이나 동작 모드처럼 이름이 있는 스크립트 설정을 읽습니다. 이 API 저장소는 BASIC 변수와 별개입니다.
#
# 항상 String입니다. GetGlobal(name)은 저장한 문자열 또는 키가 없으면 "N/A"를 반환합니다. GetGlobal(GlobalRegion,
# VarName)은 Any로 등록되었지만 실제로 문자열을 반환하며, 키가 없으면 ""입니다. Boolean이나 자동 복원된 숫자가 아닙니다.

SUB Main()
    # 모드: manual과 gather는 다른 영역이고 mode는 키입니다. MANUAL/MODE로 manual/mode를 읽을 수 있습니다. hide 모드만 Hiding을
    # 요청하며 SetGlobal 자체는 게임 동작을 하지 않습니다.

    UO.SetGlobal("manual", "mode", "hide")
    UO.SetGlobal("gather", "mode", "idle")
    VAR mode = UO.GetGlobal("MANUAL", "MODE")
    IF mode = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 모드: manual과 gather는 다른 영역이고 mode는 키입니다. MANUAL/MODE로 manual/mode를 읽을 수 있습니다. hide 모드만 Hiding을 요청하며 SetGlobal 자체는 게임 동작을 하지 않습니다.

### GetGlobal — 3

```vb
# GetGlobal — 3
#
# 대기 시간이나 동작 모드처럼 이름이 있는 스크립트 설정을 읽습니다. 이 API 저장소는 BASIC 변수와 별개입니다.
#
# 항상 String입니다. GetGlobal(name)은 저장한 문자열 또는 키가 없으면 "N/A"를 반환합니다. GetGlobal(GlobalRegion,
# VarName)은 Any로 등록되었지만 실제로 문자열을 반환하며, 키가 없으면 ""입니다. Boolean이나 자동 복원된 숫자가 아닙니다.

SUB Main()
    # ReadDelay(name, fallback)의 전체 코드를 제공합니다. 값이 없거나 숫자가 아니거나 50–5000 범위를 벗어나면 기본값 350밀리초를 사용합니다.
    # 반복문은 세 번 기다리고 끝나며 무한 재시도가 아닙니다.

    FOR VAR attempt = 1 TO 3
        WAIT(ReadDelay("manual.delay", 350))
    NEXT
END SUB

FUNCTION ReadDelay(name, fallback)
    VAR text = UO.GetGlobal(name)
    IF text = "N/A" THEN
        RETURN fallback
    END IF
    IF NOT IsNumeric(text) THEN
        RETURN fallback
    END IF
    VAR value = Val(text)
    IF value < 50 OR value > 5000 THEN
        RETURN fallback
    END IF
    RETURN value
END FUNCTION
```

**매개변수 및 실행 설명:**

- ReadDelay(name, fallback)의 전체 코드를 제공합니다. 값이 없거나 숫자가 아니거나 50–5000 범위를 벗어나면 기본값 350밀리초를 사용합니다. 반복문은 세 번 기다리고 끝나며 무한 재시도가 아닙니다.

---

[ru](API-UO-GetGlobal) · [en](API-UO-GetGlobal-en) · [uk](API-UO-GetGlobal-uk) · [de](API-UO-GetGlobal-de) · [fr](API-UO-GetGlobal-fr) · [it](API-UO-GetGlobal-it) · [es](API-UO-GetGlobal-es) · [zh-tw](API-UO-GetGlobal-zh-tw) · [ja](API-UO-GetGlobal-ja) · [ko](API-UO-GetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
