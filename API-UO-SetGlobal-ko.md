# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

UO.GetGlobal로 읽을 이름 있는 설정을 기록합니다. 같은 키에 다시 기록하면 값을 교체합니다.

## 정확한 구문

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## 매개변수

- `name` — 짧은 형식의 이름입니다. 대소문자를 구분하므로 "Loot"와 "loot"는 다른 키입니다. 파일 경로가 아닙니다.
- `GlobalRegion` — GlobalRegion은 사용자 지정 영역 이름이며 VarName은 그 안의 키입니다. 둘 다 문자열로 변환되며 이 형식에서는 대소문자를 구분하지 않습니다. 0과 1도 허용되지만 프로필 간 공유나 서버 저장을 켜는 값은 아닙니다. 이름에 U+001F 구분 문자를 넣지 마세요.
- `VarName` — GlobalRegion은 사용자 지정 영역 이름이며 VarName은 그 안의 키입니다. 둘 다 문자열로 변환되며 이 형식에서는 대소문자를 구분하지 않습니다. 0과 1도 허용되지만 프로필 간 공유나 서버 저장을 켜는 값은 아닙니다. 이름에 U+001F 구분 문자를 넣지 마세요.
- `value` — 저장할 값입니다. 짧은 형식은 String, Integer, Decimal을 받지만 문자열로 저장합니다. 숫자 오버로드는 현재 .NET 문화권을 사용합니다. 이식 가능한 숫자 문자열에는 CStr(number)를 전달하세요. 영역 형식의 VarValue도 문자열로 변환됩니다.
- `VarValue` — 저장할 값입니다. 짧은 형식은 String, Integer, Decimal을 받지만 문자열로 저장합니다. 숫자 오버로드는 현재 .NET 문화권을 사용합니다. 이식 가능한 숫자 문자열에는 CStr(number)를 전달하세요. 영역 형식의 VarValue도 문자열로 변환됩니다.

## 반환값

Unit: 반환값이 없습니다. 별도 문장으로 호출하고 결과를 대입하거나 TRUE와 비교하지 마세요.

## 동작

- 짧은 형식과 영역 형식은 현재 런타임 상태의 독립된 저장소입니다. SetGlobal("x", value)는 GetGlobal(0, "x")에 기록하지 않습니다. 상태 스냅샷에는 둘 다 포함되지만 호출 자체는 파일을 저장하지 않습니다. 디스크 기록은 프로필 저장 기능이 담당합니다. 다른 프로필에는 자동 공유되지 않습니다. 전역 VAR/Dim과 GList도 별개입니다.
- GetGlobal만으로는 짧은 형식에 저장된 "N/A"나 영역 형식의 ""를 키가 없는 상태와 구별할 수 없습니다. 누락 표시를 데이터로 쓰지 않거나 별도 존재 확인 키를 두세요. 숫자로 바꾸기 전에 문자열을 확인하세요.
- 저장할 값입니다. 짧은 형식은 String, Integer, Decimal을 받지만 문자열로 저장합니다. 숫자 오버로드는 현재 .NET 문화권을 사용합니다. 이식 가능한 숫자 문자열에는 CStr(number)를 전달하세요. 영역 형식의 VarValue도 문자열로 변환됩니다.
- [UO.GetGlobal](API-UO-GetGlobal-ko) · [UO.SetGlobal](API-UO-SetGlobal-ko) · [UO.GListGet](API-UO-GListGet-ko)
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 함수: 호출부터 결과까지

UO.GetGlobal로 읽을 이름 있는 설정을 기록합니다. 같은 키에 다시 기록하면 값을 교체합니다.

#### 1. SetGlobal

name, value

Globals는 사전을 잠급니다. SetGlobal은 숫자를 문자열로 바꿔 정확한 키에 기록합니다. GetGlobal은 같은 키를 찾고 없으면 "N/A"를 반환합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; 함수 `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility는 Text로 인수를 변환하고 U+001F로 영역과 이름을 연결합니다. GlobalVariables는 대소문자를 구분하지 않습니다. 쓰기는 값을 교체하고 없는 키를 읽으면 빈 문자열을 반환합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture는 두 사전을 스냅샷에 복사합니다. Restore는 짧은 이름에 Globals.Replace를 호출하고 영역용 GlobalVariables를 교체합니다. 짧은 이름의 대소문자 차이는 유지되며 이 코드 자체는 파일을 쓰지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; 함수 `Capture`.

GetGlobal만으로는 짧은 형식에 저장된 "N/A"나 영역 형식의 ""를 키가 없는 상태와 구별할 수 없습니다. 누락 표시를 데이터로 쓰지 않거나 별도 존재 확인 키를 두세요. 숫자로 바꾸기 전에 문자열을 확인하세요.


## 예제

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# UO.GetGlobal로 읽을 이름 있는 설정을 기록합니다. 같은 키에 다시 기록하면 값을 교체합니다.
#
# Unit: 반환값이 없습니다. 별도 문장으로 호출하고 결과를 대입하거나 TRUE와 비교하지 마세요.

SUB Main()
    # 대기 시간: manual.delay는 이름이고 350/600은 밀리초입니다. Val 전에 IsNumeric으로 검사합니다. WAIT는 이 스크립트만 잠시 멈추며 네트워크
    # 속도를 바꾸지 않습니다.

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 대기 시간: manual.delay는 이름이고 350/600은 밀리초입니다. Val 전에 IsNumeric으로 검사합니다. WAIT는 이 스크립트만 잠시 멈추며 네트워크 속도를 바꾸지 않습니다.

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# UO.GetGlobal로 읽을 이름 있는 설정을 기록합니다. 같은 키에 다시 기록하면 값을 교체합니다.
#
# Unit: 반환값이 없습니다. 별도 문장으로 호출하고 결과를 대입하거나 TRUE와 비교하지 마세요.

SUB Main()
    # 모드: manual과 gather는 다른 영역이고 mode는 키입니다. MANUAL/MODE로 manual/mode를 읽을 수 있습니다. hide 모드만 Hiding을
    # 요청하며 SetGlobal 자체는 게임 동작을 하지 않습니다.

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 모드: manual과 gather는 다른 영역이고 mode는 키입니다. MANUAL/MODE로 manual/mode를 읽을 수 있습니다. hide 모드만 Hiding을 요청하며 SetGlobal 자체는 게임 동작을 하지 않습니다.

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# UO.GetGlobal로 읽을 이름 있는 설정을 기록합니다. 같은 키에 다시 기록하면 값을 교체합니다.
#
# Unit: 반환값이 없습니다. 별도 문장으로 호출하고 결과를 대입하거나 TRUE와 비교하지 마세요.

SUB Main()
    # ReadDelay(name, fallback)의 전체 코드를 제공합니다. 값이 없거나 숫자가 아니거나 50–5000 범위를 벗어나면 기본값 350밀리초를 사용합니다.
    # 반복문은 세 번 기다리고 끝나며 무한 재시도가 아닙니다.

    UO.SetGlobal("manual.delay", "invalid")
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

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
