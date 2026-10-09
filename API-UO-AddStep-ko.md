# UO.AddStep

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

전달된 값을 BASIC runtime 상태의 legacy 목록 `AddStep`에 추가합니다. 현재 구현에서는 호출이 캐릭터를 이동하거나 방향을 변경하지 않습니다.

## 정확한 구문

```text
UO.AddStep(directions:Any) -> Unit
```

## 매개변수

- `directions` — runtime가 텍스트로 변환하고 compatibility 목록 `AddStep`에 추가하는 값입니다. 방향 자체는 해석할 수 없습니다.

## 반환값

`Unit`. 호출은 값을 반환하지 않으며 이동을 확인하지 않습니다.

## 동작

- 각 호출은 현재 상태 runtime의 목록 `AddStep`에 인수의 문자열 표현을 추가합니다. 이 legacy 항목은 모션 명령을 보내지 않으며 현재 구현에는 공개 getter가 없습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

전달된 값을 BASIC runtime 상태의 legacy 목록 `AddStep`에 추가합니다. 현재 구현에서는 호출이 캐릭터를 이동하거나 방향을 변경하지 않습니다. 각 호출은 현재 상태 runtime의 목록 `AddStep`에 인수의 문자열 표현을 추가합니다. 이 legacy 항목은 모션 명령을 보내지 않으며 현재 구현에는 공개 getter가 없습니다.

```csharp
case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

외부 명령 결과: `Unit`. 호출은 값을 반환하지 않으며 이동을 확인하지 않습니다.


## 예제

### legacy 목록에 값을 씁니다. 캐릭터가 움직이지 않습니다.

```vb
# legacy 목록에 값을 씁니다. 캐릭터가 움직이지 않습니다.
#
# 전달된 값을 BASIC runtime 상태의 legacy 목록 `AddStep`에 추가합니다. 현재 구현에서는 호출이 캐릭터를 이동하거나 방향을 변경하지 않습니다.
#
# `Unit`. 호출은 값을 반환하지 않으며 이동을 확인하지 않습니다.

SUB Main()
    # legacy 목록에 값을 씁니다. 캐릭터가 움직이지 않습니다.

    # legacy 목록에 값을 씁니다. 캐릭터가 움직이지 않습니다.
    UO.AddStep(2)
END SUB
```

**매개변수 및 실행 설명:**

- legacy 목록에 값을 씁니다. 캐릭터가 움직이지 않습니다.

### 텍스트 값 전달: 방향으로 실행되지 않고 레코드로 저장됩니다.

```vb
# 텍스트 값 전달: 방향으로 실행되지 않고 레코드로 저장됩니다.
#
# 전달된 값을 BASIC runtime 상태의 legacy 목록 `AddStep`에 추가합니다. 현재 구현에서는 호출이 캐릭터를 이동하거나 방향을 변경하지 않습니다.
#
# `Unit`. 호출은 값을 반환하지 않으며 이동을 확인하지 않습니다.

SUB Main()
    # 텍스트 값 전달: 방향으로 실행되지 않고 레코드로 저장됩니다.

    # 텍스트 값 전달: 방향으로 실행되지 않고 레코드로 저장됩니다.
    VAR legacyValue = 'east'
    UO.AddStep(legacyValue)
END SUB
```

**매개변수 및 실행 설명:**

- 텍스트 값 전달: 방향으로 실행되지 않고 레코드로 저장됩니다.

### 각 호출은 현재 runtime의 AddStep에 별도의 항목을 추가합니다.

```vb
# 각 호출은 현재 runtime의 AddStep에 별도의 항목을 추가합니다.
#
# 전달된 값을 BASIC runtime 상태의 legacy 목록 `AddStep`에 추가합니다. 현재 구현에서는 호출이 캐릭터를 이동하거나 방향을 변경하지 않습니다.
#
# `Unit`. 호출은 값을 반환하지 않으며 이동을 확인하지 않습니다.

SUB Main()
    # 각 호출은 현재 runtime의 AddStep에 별도의 항목을 추가합니다.

    # 각 호출은 현재 runtime의 AddStep에 별도의 항목을 추가합니다.
    UO.AddStep(1)
    UO.AddStep(2)
END SUB
```

**매개변수 및 실행 설명:**

- 각 호출은 현재 runtime의 AddStep에 별도의 항목을 추가합니다.

---

[ru](API-UO-AddStep) · [en](API-UO-AddStep-en) · [uk](API-UO-AddStep-uk) · [de](API-UO-AddStep-de) · [fr](API-UO-AddStep-fr) · [it](API-UO-AddStep-it) · [es](API-UO-AddStep-es) · [zh-tw](API-UO-AddStep-zh-tw) · [ja](API-UO-AddStep-ja) · [ko](API-UO-AddStep-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
