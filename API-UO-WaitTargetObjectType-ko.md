# UO.WaitTargetObjectType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.

## 정확한 구문

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `type` — 두 번째 항목의 Graphic/type Integer/hex/이름은 type입니다.
- `color` — 선택적 hue 두 번째 주제; -1는 기본적으로 모두입니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 첫 번째 serial부터 GetObject까지 허용합니다. 두 번째는 FindType(type,color,1,-1,false)를 찾습니다. 둘 다 양수이면 bridge.WaitTargetObject(first,second)를 호출합니다. 대상의 순서가 유지됩니다.
- 하나 이상의 목표가 누락되거나 긍정적이지 않은 경우(메시지 및 CancelNextTarget) 두 목표가 모두 설정되지 않습니다. 해당 지점은 TicksTarget를 업데이트하지 않으며 아이템을 사용하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WaitTargetObjectType

주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.

첫 번째 serial부터 GetObject까지 허용합니다. 두 번째는 FindType(type,color,1,-1,false)를 찾습니다. 둘 다 양수이면 bridge.WaitTargetObject(first,second)를 호출합니다. 대상의 순서가 유지됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObjectType`.

#### 2. FindType

첫 번째 serial부터 GetObject까지 허용합니다. 두 번째는 FindType(type,color,1,-1,false)를 찾습니다. 둘 다 양수이면 bridge.WaitTargetObject(first,second)를 호출합니다. 대상의 순서가 유지됩니다.

하나 이상의 목표가 누락되거나 긍정적이지 않은 경우(메시지 및 CancelNextTarget) 두 목표가 모두 설정되지 않습니다. 해당 지점은 TicksTarget를 업데이트하지 않으며 아이템을 사용하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `FindType`.

#### 3. WaitTargetObject

하나 이상의 목표가 누락되거나 긍정적이지 않은 경우(메시지 및 CancelNextTarget) 두 목표가 모두 설정되지 않습니다. 해당 지점은 TicksTarget를 업데이트하지 않으며 아이템을 사용하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

하나 이상의 목표가 누락되거나 긍정적이지 않은 경우(메시지 및 CancelNextTarget) 두 목표가 모두 설정되지 않습니다. 해당 지점은 TicksTarget를 업데이트하지 않으며 아이템을 사용하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.

    # 주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.
    UO.WaitTargetObjectType("self", "0x0E21")
End Sub
```

**매개변수 및 실행 설명:**

- 주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 첫 번째 serial부터 GetObject까지 허용합니다. 두 번째는 FindType(type,color,1,-1,false)를 찾습니다. 둘 다라면
    # 양성이면 bridge.WaitTargetObject(first,second)가 발생합니다. 대상의 순서가 유지됩니다.

    # 첫 번째 serial부터 GetObject까지 허용합니다. 두 번째는 FindType(type,color,1,-1,false)를 찾습니다. 둘 다 양수이면 bridge.WaitTargetObject(first,second)를 호출합니다. 대상의 순서가 유지됩니다.
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1)
End Sub
```

**매개변수 및 실행 설명:**

- 첫 번째 serial부터 GetObject까지 허용합니다. 두 번째는 FindType(type,color,1,-1,false)를 찾습니다. 둘 다 양수이면 bridge.WaitTargetObject(first,second)를 호출합니다. 대상의 순서가 유지됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 하나 이상의 대상이 누락/양성이 아닌 경우 - 메시지 및 CancelNextTarget, 두 대상 모두 실패
    # 배치되어 있습니다. 해당 지점은 TicksTarget를 업데이트하지 않으며 아이템을 사용하지 않습니다.

    # 하나 이상의 목표가 누락되거나 긍정적이지 않은 경우(메시지 및 CancelNextTarget) 두 목표가 모두 설정되지 않습니다. 해당 지점은 TicksTarget를 업데이트하지 않으며 아이템을 사용하지 않습니다.
    UO.WaitTargetObjectType("self", "0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**매개변수 및 실행 설명:**

- 하나 이상의 목표가 누락되거나 긍정적이지 않은 경우(메시지 및 CancelNextTarget) 두 목표가 모두 설정되지 않습니다. 해당 지점은 TicksTarget를 업데이트하지 않으며 아이템을 사용하지 않습니다.

---

[ru](API-UO-WaitTargetObjectType) · [en](API-UO-WaitTargetObjectType-en) · [uk](API-UO-WaitTargetObjectType-uk) · [de](API-UO-WaitTargetObjectType-de) · [fr](API-UO-WaitTargetObjectType-fr) · [it](API-UO-WaitTargetObjectType-it) · [es](API-UO-WaitTargetObjectType-es) · [zh-tw](API-UO-WaitTargetObjectType-zh-tw) · [ja](API-UO-WaitTargetObjectType-ja) · [ko](API-UO-WaitTargetObjectType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
