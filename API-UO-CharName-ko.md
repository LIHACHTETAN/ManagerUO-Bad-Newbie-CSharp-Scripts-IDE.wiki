# UO.CharName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터의 이름을 읽습니다.

## 정확한 구문

```text
UO.CharName() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

String는 클라이언트에 알려진 이름입니다. 빈 문자열은 비어 있거나 알 수 없는 값 또는 객체가 없음을 의미합니다. 이는 serial도 아니고 프로필 경로도 아닙니다. 게임 이름/제목은 IDE 언어에 따라 번역되지 않습니다.

## 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 status를 열지 않으며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- 이는 읽기 기능입니다. 결과를 변수에 할당하면 스냅샷이 저장됩니다. 캐릭터의 특성은 바뀌지 않습니다. 이름은 대소문자를 구분하지 않습니다. 필요한 수의 인수와 함께 표시된 형식을 정확하게 사용하십시오.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

캐릭터의 이름을 읽습니다. 이 단계에서는 `GetName`가 호출됩니다. 이미 수신된 로컬 데이터를 읽습니다. 요청은 status를 열지 않으며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다. 이는 읽기 기능입니다. 결과를 변수에 할당하면 스냅샷이 저장됩니다. 캐릭터의 특성은 바뀌지 않습니다. 이름은 대소문자를 구분하지 않습니다. 필요한 수의 인수와 함께 표시된 형식을 정확하게 사용하십시오.

```csharp
case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetName

`GetName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetName`.

외부 명령의 결과: String는 클라이언트에 알려진 이름입니다. 빈 문자열은 비어 있거나 알 수 없는 값 또는 객체가 없음을 의미합니다. 이는 serial도 아니고 프로필 경로도 아닙니다. 게임 이름/제목은 IDE 언어에 따라 번역되지 않습니다.


## 예제

### 로그인 후 텍스트 표시

```vb
# 로그인 후 텍스트 표시
#
# 캐릭터의 이름을 읽습니다.
#
# String는 클라이언트에 알려진 이름입니다. 빈 문자열은 비어 있거나 알 수 없는 값 또는 객체가 없음을 의미합니다. 이는 serial도 아니고 프로필 경로도
# 아닙니다. 게임 이름/제목은 IDE 언어에 따라 번역되지 않습니다.

SUB Main()
    # 매개변수가 없습니다. self를 읽으세요.
    # 빈 문자열은 명시적으로 처리됩니다. 이것은 "0" 텍스트가 아닙니다.

    # 매개변수가 없습니다. self를 읽으세요.
    VAR text = UO.CharName()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다. self를 읽으세요.
- 빈 문자열은 명시적으로 처리됩니다. 이것은 "0" 텍스트가 아닙니다.

### 로그 메시지에 텍스트 추가

```vb
# 로그 메시지에 텍스트 추가
#
# 캐릭터의 이름을 읽습니다.
#
# String는 클라이언트에 알려진 이름입니다. 빈 문자열은 비어 있거나 알 수 없는 값 또는 객체가 없음을 의미합니다. 이는 serial도 아니고 프로필 경로도
# 아닙니다. 게임 이름/제목은 IDE 언어에 따라 번역되지 않습니다.

SUB Main()
    # 당신의 캐릭터가 읽혀지고, 그 값은 라인으로 저장됩니다.
    # + 연산자는 문자열을 결합합니다. 이 결과에는 STR가 필요하지 않습니다.

    # 당신의 캐릭터가 읽혀지고, 그 값은 라인으로 저장됩니다.
    VAR text = UO.CharName()
    UO.Print('Player имя: ' + text)
END SUB
```

**매개변수 및 실행 설명:**

- 당신의 캐릭터가 읽혀지고, 그 값은 라인으로 저장됩니다.
- + 연산자는 문자열을 결합합니다. 이 결과에는 STR가 필요하지 않습니다.

### 두 장의 사진을 비교해보세요

```vb
# 두 장의 사진을 비교해보세요
#
# 캐릭터의 이름을 읽습니다.
#
# String는 클라이언트에 알려진 이름입니다. 빈 문자열은 비어 있거나 알 수 없는 값 또는 객체가 없음을 의미합니다. 이는 serial도 아니고 프로필 경로도
# 아닙니다. 게임 이름/제목은 IDE 언어에 따라 번역되지 않습니다.

SUB Main()
    # 두 호출 모두 self를 참조합니다. WAIT는 일시 중지 1000 ms를 설정합니다.
    # 그 차이는 데이터를 업데이트하거나 세상을 떠나는 것을 의미할 수 있습니다. 이 예에서는 이름이나 제목을 변경하지 않습니다.

    # 두 호출 모두 self를 참조합니다. WAIT는 일시 중지 1000 ms를 설정합니다.
    VAR previous = UO.CharName()
    WAIT(1000)
    VAR current = UO.CharName()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 두 호출 모두 self를 참조합니다. WAIT는 일시 중지 1000 ms를 설정합니다.
- 그 차이는 데이터를 업데이트하거나 세상을 떠나는 것을 의미할 수 있습니다. 이 예에서는 이름이나 제목을 변경하지 않습니다.

---

[ru](API-UO-CharName) · [en](API-UO-CharName-en) · [uk](API-UO-CharName-uk) · [de](API-UO-CharName-de) · [fr](API-UO-CharName-fr) · [it](API-UO-CharName-it) · [es](API-UO-CharName-es) · [zh-tw](API-UO-CharName-zh-tw) · [ja](API-UO-CharName-ja) · [ko](API-UO-CharName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
