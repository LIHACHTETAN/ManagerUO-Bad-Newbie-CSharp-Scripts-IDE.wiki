# UO.BoxHack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

레거시 기본 클라이언트 패치 BoxHack가 더 이상 ClassicUO가 필요하지 않다는 알림을 인쇄합니다.

## 정확한 구문

```text
UO.BoxHack() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- ExecuteLegacyManualAlias 분기는 SystemMessage만 호출합니다. 동작, 음성, 컨테이너 또는 네트워크 프로토콜은 수정되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

레거시 기본 클라이언트 패치 BoxHack가 더 이상 ClassicUO가 필요하지 않다는 알림을 인쇄합니다. ExecuteLegacyManualAlias 분기는 SystemMessage만 호출합니다. 동작, 음성, 컨테이너 또는 네트워크 프로토콜은 수정되지 않습니다.

```csharp
case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 호환성 공지

```vb
# 호환성 공지
#
# 레거시 기본 클라이언트 패치 BoxHack가 더 이상 ClassicUO가 필요하지 않다는 알림을 인쇄합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 메시지는 이전 패치가 필요하지 않음을 설명합니다.

    # 메시지는 이전 패치가 필요하지 않음을 설명합니다.
    UO.BoxHack()
END SUB
```

**매개변수 및 실행 설명:**

- 메시지는 이전 패치가 필요하지 않음을 설명합니다.

### 전화 절차

```vb
# 전화 절차
#
# 레거시 기본 클라이언트 패치 BoxHack가 더 이상 ClassicUO가 필요하지 않다는 알림을 인쇄합니다.
#
# Unit - 반환 값이 없습니다.

SUB CompatibilityNotice()
    # 호환 가능한 호출은 메시지만 인쇄합니다.
    UO.BoxHack()
END SUB

SUB Main()
    # 호환성 절차는 게임 세계를 바꾸지 않습니다.

    CompatibilityNotice()
END SUB
```

**매개변수 및 실행 설명:**

- 호환성 절차는 게임 세계를 바꾸지 않습니다.

### 스크립트 계속

```vb
# 스크립트 계속
#
# 레거시 기본 클라이언트 패치 BoxHack가 더 이상 ClassicUO가 필요하지 않다는 알림을 인쇄합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 진단 메시지 후에 실행이 계속됩니다.

    # 진단 메시지 후에 실행이 계속됩니다.
    UO.BoxHack()
    UO.Print('continued')
END SUB
```

**매개변수 및 실행 설명:**

- 진단 메시지 후에 실행이 계속됩니다.

---

[ru](API-UO-BoxHack) · [en](API-UO-BoxHack-en) · [uk](API-UO-BoxHack-uk) · [de](API-UO-BoxHack-de) · [fr](API-UO-BoxHack-fr) · [it](API-UO-BoxHack-it) · [es](API-UO-BoxHack-es) · [zh-tw](API-UO-BoxHack-zh-tw) · [ja](API-UO-BoxHack-ja) · [ko](API-UO-BoxHack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
