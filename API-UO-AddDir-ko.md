# UO.AddDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

BASIC runtime 상태의 legacy 목록 `AddDir`에 문자열 항목을 추가합니다. 현재 구현에서는 이동 명령이나 문자 방향 변경이 아닙니다.

## 정확한 구문

```text
UO.AddDir(directions:Any) -> Unit
```

## 매개변수

- `directions` — legacy 목록에 저장된 문자열입니다. 값의 의미와 형식은 이를 사용하는 호환 스크립트에 따라 다릅니다.

## 반환값

`Unit`. 추가된 항목은 움직임을 확인하는 것이 아닙니다.

## 동작

- 해당 값은 현재 상태 runtime의 목록 `AddDir`에 추가됩니다. 호출 자체는 모션 패킷을 전송하지 않고, 캐릭터를 이동하지 않으며, 이 목록을 읽기 위한 문서화된 공개 getter를 가지고 있지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

BASIC runtime 상태의 legacy 목록 `AddDir`에 문자열 항목을 추가합니다. 현재 구현에서는 이동 명령이나 문자 방향 변경이 아닙니다. 현재 상태 runtime의 목록 `AddDir`에 값이 추가됩니다. 호출 자체는 모션 패킷을 전송하지 않고, 캐릭터를 이동하지 않으며, 이 목록을 읽기 위한 문서화된 공개 getter를 가지고 있지 않습니다.

```csharp
case "adddir":
                case "addfindlist":
                case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

외부 명령 결과: `Unit`. 추가된 항목은 움직임을 확인하는 것이 아닙니다.


## 예제

### 캐릭터를 이동하지 않고 방향을 호환 가능한 legacy 항목으로 저장합니다.

```vb
# 캐릭터를 이동하지 않고 방향을 호환 가능한 legacy 항목으로 저장합니다.
#
# BASIC runtime 상태의 legacy 목록 `AddDir`에 문자열 항목을 추가합니다. 현재 구현에서는 이동 명령이나 문자 방향 변경이 아닙니다.
#
# `Unit`. 추가된 항목은 움직임을 확인하는 것이 아닙니다.

SUB Main()
    # 캐릭터를 이동하지 않고 방향을 호환 가능한 legacy 항목으로 저장합니다.

    # 캐릭터를 이동하지 않고 방향을 호환 가능한 legacy 항목으로 저장합니다.
    UO.AddDir('E')
END SUB
```

**매개변수 및 실행 설명:**

- 캐릭터를 이동하지 않고 방향을 호환 가능한 legacy 항목으로 저장합니다.

### 변수의 값을 legacy 목록 AddDir로 전달합니다.

```vb
# 변수의 값을 legacy 목록 AddDir로 전달합니다.
#
# BASIC runtime 상태의 legacy 목록 `AddDir`에 문자열 항목을 추가합니다. 현재 구현에서는 이동 명령이나 문자 방향 변경이 아닙니다.
#
# `Unit`. 추가된 항목은 움직임을 확인하는 것이 아닙니다.

SUB Main()
    # 변수의 값을 legacy 목록 AddDir로 전달합니다.

    # 변수의 값을 legacy 목록 AddDir로 전달합니다.
    VAR directionEntry = 'north-east'
    UO.AddDir(directionEntry)
END SUB
```

**매개변수 및 실행 설명:**

- 변수의 값을 legacy 목록 AddDir로 전달합니다.

### 각 호출은 runtime 상태에 다른 문자열 항목을 추가합니다.

```vb
# 각 호출은 runtime 상태에 다른 문자열 항목을 추가합니다.
#
# BASIC runtime 상태의 legacy 목록 `AddDir`에 문자열 항목을 추가합니다. 현재 구현에서는 이동 명령이나 문자 방향 변경이 아닙니다.
#
# `Unit`. 추가된 항목은 움직임을 확인하는 것이 아닙니다.

SUB AddLegacyDirection(entry AS String)
    # 각 호출은 runtime 상태에 다른 문자열 항목을 추가합니다.
    UO.AddDir(entry)
END SUB

SUB Main()
    # 각 호출은 runtime 상태에 다른 문자열 항목을 추가합니다.
    # 보조 절차도 동작 명령을 보내지 않습니다.

    # 보조 절차도 동작 명령을 보내지 않습니다.
    AddLegacyDirection('W')
END SUB
```

**매개변수 및 실행 설명:**

- 각 호출은 runtime 상태에 다른 문자열 항목을 추가합니다.
- 보조 절차도 동작 명령을 보내지 않습니다.

---

[ru](API-UO-AddDir) · [en](API-UO-AddDir-en) · [uk](API-UO-AddDir-uk) · [de](API-UO-AddDir-de) · [fr](API-UO-AddDir-fr) · [it](API-UO-AddDir-it) · [es](API-UO-AddDir-es) · [zh-tw](API-UO-AddDir-zh-tw) · [ja](API-UO-AddDir-ja) · [ko](API-UO-AddDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
