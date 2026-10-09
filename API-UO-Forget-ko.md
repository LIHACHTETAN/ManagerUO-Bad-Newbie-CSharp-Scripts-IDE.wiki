# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

메시지 없이 runtime Objects에서 저장된 이름을 삭제합니다.

## 정확한 구문

```text
UO.Forget(name:Any) -> Unit
```

## 매개변수

- `name` — String로 변환되는 레코드 이름입니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 스레드는 state.Objects.Remove를 호출합니다. DeleteObject와 달리 이 양식은 확인을 인쇄하거나 누락된 이름을 보고하지 않습니다. 게임 월드 개체는 삭제되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

메시지 없이 runtime Objects에서 저장된 이름을 삭제합니다. `Objects`의 상태를 읽거나 변경합니다. 스레드는 state.Objects.Remove를 호출합니다. DeleteObject와 달리 이 양식은 확인을 인쇄하거나 누락된 이름을 보고하지 않습니다. 게임 월드 개체는 삭제되지 않습니다.

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 임시 이름 삭제

```vb
# 임시 이름 삭제
#
# 메시지 없이 runtime Objects에서 저장된 이름을 삭제합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # serial와의 이름 연관만 제거됩니다.

    # serial와의 이름 연관만 제거됩니다.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**매개변수 및 실행 설명:**

- serial와의 이름 연관만 제거됩니다.

### 이름이 누락되었습니다.

```vb
# 이름이 누락되었습니다.
#
# 메시지 없이 runtime Objects에서 저장된 이름을 삭제합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 메시지 없이 누락된 이름이 허용됩니다.

    # 메시지 없이 누락된 이름이 허용됩니다.
    UO.Forget('missing-example-name')
END SUB
```

**매개변수 및 실행 설명:**

- 메시지 없이 누락된 이름이 허용됩니다.

### 변수의 이름

```vb
# 변수의 이름
#
# 메시지 없이 runtime Objects에서 저장된 이름을 삭제합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 삭제는 정확한 라인 name에 적용됩니다.

    # 삭제는 정확한 라인 name에 적용됩니다.
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**매개변수 및 실행 설명:**

- 삭제는 정확한 라인 name에 적용됩니다.

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
