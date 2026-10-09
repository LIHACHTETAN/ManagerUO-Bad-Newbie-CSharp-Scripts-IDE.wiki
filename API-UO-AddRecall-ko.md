# UO.AddRecall

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

전달된 값을 BASIC runtime 상태의 legacy 목록 `AddRecall`에 추가합니다. 현재 구현에서는 호출이 책을 사용하지 않으며 순간 이동을 트리거하지 않습니다.

## 정확한 구문

```text
UO.AddRecall(bookSerial:Any) -> Unit
```

## 매개변수

- `bookSerial` — 호환 가능한 스크립트가 legacy 목록 항목으로 저장하는 식별자 값입니다. Runtime는 전달된 값을 문자열로 직렬화합니다.

## 반환값

`Unit`. 호출은 결과를 반환하지 않으며 책이 있는지 확인하지 않습니다.

## 동작

- 해당 값은 현재 상태 runtime의 목록 `AddRecall`에 추가됩니다. ClassicUO에서 이 compatibility-list 자체는 게임 명령을 보내지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

전달된 값을 BASIC runtime 상태의 legacy 목록 `AddRecall`에 추가합니다. 현재 구현에서는 호출이 책을 사용하지 않으며 순간 이동을 트리거하지 않습니다. 현재 상태 runtime의 목록 `AddRecall`에 값이 추가됩니다. ClassicUO에서 이 compatibility-list는 자체적으로 게임 명령을 보내지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.

```csharp
case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

외부 명령 결과: `Unit`. 호출은 결과를 반환하지 않으며 책이 있는지 확인하지 않습니다.


## 예제

### 값을 compatibility 데이터로 저장하고 Recall를 실행하지 마십시오.

```vb
# 값을 compatibility 데이터로 저장하고 Recall를 실행하지 마십시오.
#
# 전달된 값을 BASIC runtime 상태의 legacy 목록 `AddRecall`에 추가합니다. 현재 구현에서는 호출이 책을 사용하지 않으며 순간 이동을 트리거하지
# 않습니다.
#
# `Unit`. 호출은 결과를 반환하지 않으며 책이 있는지 확인하지 않습니다.

SUB Main()
    # 값을 compatibility 데이터로 저장하고 Recall를 실행하지 마십시오.

    # 값을 compatibility 데이터로 저장하고 Recall를 실행하지 마십시오.
    UO.AddRecall('0x40012345')
END SUB
```

**매개변수 및 실행 설명:**

- 값을 compatibility 데이터로 저장하고 Recall를 실행하지 마십시오.

### 문자열 변수를 통해 식별자를 전달합니다.

```vb
# 문자열 변수를 통해 식별자를 전달합니다.
#
# 전달된 값을 BASIC runtime 상태의 legacy 목록 `AddRecall`에 추가합니다. 현재 구현에서는 호출이 책을 사용하지 않으며 순간 이동을 트리거하지
# 않습니다.
#
# `Unit`. 호출은 결과를 반환하지 않으며 책이 있는지 확인하지 않습니다.

SUB Main()
    # 문자열 변수를 통해 식별자를 전달합니다.

    # 문자열 변수를 통해 식별자를 전달합니다.
    VAR bookSerial = '0x40012345'
    UO.AddRecall(bookSerial)
END SUB
```

**매개변수 및 실행 설명:**

- 문자열 변수를 통해 식별자를 전달합니다.

### 각 호출은 현재 runtime의 AddRecall에 별도의 항목을 추가합니다.

```vb
# 각 호출은 현재 runtime의 AddRecall에 별도의 항목을 추가합니다.
#
# 전달된 값을 BASIC runtime 상태의 legacy 목록 `AddRecall`에 추가합니다. 현재 구현에서는 호출이 책을 사용하지 않으며 순간 이동을 트리거하지
# 않습니다.
#
# `Unit`. 호출은 결과를 반환하지 않으며 책이 있는지 확인하지 않습니다.

SUB Main()
    # 각 호출은 현재 runtime의 AddRecall에 별도의 항목을 추가합니다.

    # 각 호출은 현재 runtime의 AddRecall에 별도의 항목을 추가합니다.
    UO.AddRecall('0x40012345')
    UO.AddRecall('0x40012346')
END SUB
```

**매개변수 및 실행 설명:**

- 각 호출은 현재 runtime의 AddRecall에 별도의 항목을 추가합니다.

---

[ru](API-UO-AddRecall) · [en](API-UO-AddRecall-en) · [uk](API-UO-AddRecall-uk) · [de](API-UO-AddRecall-de) · [fr](API-UO-AddRecall-fr) · [it](API-UO-AddRecall-it) · [es](API-UO-AddRecall-es) · [zh-tw](API-UO-AddRecall-zh-tw) · [ja](API-UO-AddRecall-ja) · [ko](API-UO-AddRecall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
