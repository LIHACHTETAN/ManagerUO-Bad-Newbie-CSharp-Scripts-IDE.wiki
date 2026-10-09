# UO.AddGate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

전달된 값을 BASIC runtime 상태의 legacy 목록 `AddGate`에 추가합니다. 현재 구현에서는 호출이 게이트를 열거나 순간 이동을 트리거하지 않습니다.

## 정확한 구문

```text
UO.AddGate(bookSerial:Any) -> Unit
```

## 매개변수

- `bookSerial` — 호환 가능한 스크립트가 legacy 목록 항목으로 저장하는 식별자 값입니다. 현재 runtime에서는 값이 문자열로 직렬화됩니다. 이 명령은 월드에 객체가 있는지 확인하지 않습니다.

## 반환값

`Unit`. 팀은 책의 가용성이나 게임 포털 생성을 확인하지 않습니다.

## 동작

- 해당 값은 현재 상태 runtime의 목록 `AddGate`에 추가됩니다. ClassicUO에서 이 compatibility-list는 게임 작업을 트리거하지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

전달된 값을 BASIC runtime 상태의 legacy 목록 `AddGate`에 추가합니다. 현재 구현에서는 호출이 게이트를 열거나 순간 이동을 트리거하지 않습니다. 현재 상태 runtime의 목록 `AddGate`에 값이 추가됩니다. ClassicUO에서 이 compatibility-list는 게임 작업을 트리거하지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.

```csharp
case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

외부 명령 결과: `Unit`. 팀은 책의 가용성이나 게임 포털 생성을 확인하지 않습니다.


## 예제

### 게이트를 열지 않고 ID를 legacy 데이터로 저장합니다.

```vb
# 게이트를 열지 않고 ID를 legacy 데이터로 저장합니다.
#
# 전달된 값을 BASIC runtime 상태의 legacy 목록 `AddGate`에 추가합니다. 현재 구현에서는 호출이 게이트를 열거나 순간 이동을 트리거하지 않습니다.
#
# `Unit`. 팀은 책의 가용성이나 게임 포털 생성을 확인하지 않습니다.

SUB Main()
    # 게이트를 열지 않고 ID를 legacy 데이터로 저장합니다.

    # 게이트를 열지 않고 ID를 legacy 데이터로 저장합니다.
    UO.AddGate('0x40012345')
END SUB
```

**매개변수 및 실행 설명:**

- 게이트를 열지 않고 ID를 legacy 데이터로 저장합니다.

### 호환되는 스크립트에 전달된 문자열의 값을 사용합니다.

```vb
# 호환되는 스크립트에 전달된 문자열의 값을 사용합니다.
#
# 전달된 값을 BASIC runtime 상태의 legacy 목록 `AddGate`에 추가합니다. 현재 구현에서는 호출이 게이트를 열거나 순간 이동을 트리거하지 않습니다.
#
# `Unit`. 팀은 책의 가용성이나 게임 포털 생성을 확인하지 않습니다.

SUB Main()
    # 호환되는 스크립트에 전달된 문자열의 값을 사용합니다.

    # 호환되는 스크립트에 전달된 문자열의 값을 사용합니다.
    VAR bookSerial = '0x40012345'
    UO.AddGate(bookSerial)
END SUB
```

**매개변수 및 실행 설명:**

- 호환되는 스크립트에 전달된 문자열의 값을 사용합니다.

### runtime 목록 AddGate에 값을 씁니다.

```vb
# runtime 목록 AddGate에 값을 씁니다.
#
# 전달된 값을 BASIC runtime 상태의 legacy 목록 `AddGate`에 추가합니다. 현재 구현에서는 호출이 게이트를 열거나 순간 이동을 트리거하지 않습니다.
#
# `Unit`. 팀은 책의 가용성이나 게임 포털 생성을 확인하지 않습니다.

SUB RememberGateBook(bookSerial AS String)
    # runtime 목록 AddGate에 값을 씁니다.
    UO.AddGate(bookSerial)
END SUB

SUB Main()
    # runtime 목록 AddGate에 값을 씁니다.
    # 호출은 compatibility 데이터를 저장합니다. 그는 세상에서 책을 사용하지 않습니다.

    # 호출은 compatibility 데이터를 저장합니다. 그는 세상에서 책을 사용하지 않습니다.
    RememberGateBook('0x40012345')
END SUB
```

**매개변수 및 실행 설명:**

- runtime 목록 AddGate에 값을 씁니다.
- 호출은 compatibility 데이터를 저장합니다. 그는 세상에서 책을 사용하지 않습니다.

---

[ru](API-UO-AddGate) · [en](API-UO-AddGate-en) · [uk](API-UO-AddGate-uk) · [de](API-UO-AddGate-de) · [fr](API-UO-AddGate-fr) · [it](API-UO-AddGate-it) · [es](API-UO-AddGate-es) · [zh-tw](API-UO-AddGate-zh-tw) · [ja](API-UO-AddGate-ja) · [ko](API-UO-AddGate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
