# UO.WaitTargetLast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

별칭 lasttarget를 통해 다음 서버 대상에 대한 응답을 준비합니다.

## 정확한 구문

```text
UO.WaitTargetLast() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

## 동작

- 팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.
- 연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.
- CancelWaitTarget는 대기열을 지웁니다. TerminateAll는 완전히 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.
- 응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WaitTargetLast

별칭 lasttarget를 통해 다음 서버 대상에 대한 응답을 준비합니다.

등록된 양식:
```text
UO.WaitTargetLast() -> Unit
```

팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.

테스트된 조각 C#:
```csharp
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetLast`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.


## 예제

### 타겟을 준비하세요

```vb
# 타겟을 준비하세요
#
# 별칭 lasttarget를 통해 다음 서버 대상에 대한 응답을 준비합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # 논쟁이 없습니다. lasttarget가 사용됩니다.
    # 이 명령은 시력을 열지 않고 작업 자체를 수행하지 않습니다.

    UO.WaitTargetLast()
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. lasttarget가 사용됩니다.
- 이 명령은 시력을 열지 않고 작업 자체를 수행하지 않습니다.

### 선택한 개체의 존재 여부를 확인하세요.

```vb
# 선택한 개체의 존재 여부를 확인하세요.
#
# 별칭 lasttarget를 통해 다음 서버 대상에 대한 응답을 준비합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # lasttarget는 이 스킬을 위해 로드된 캐릭터를 해결해야 합니다.
    # Exists 검사는 알 수 없는 개체를 제거합니다. 객체 유형 및 스킬 유효성 선택
    # 스크립트 조건을 유지합니다.

    IF UO.Exists('lasttarget') THEN
        UO.CancelWaitTarget()
        UO.WaitTargetLast()
        UO.UseSkill('Anatomy')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- lasttarget는 이 스킬을 위해 로드된 캐릭터를 해결해야 합니다.
- Exists 검사는 알 수 없는 개체를 제거합니다. 개체 유형 및 기술 유효성의 선택은 스크립트 조건으로 유지됩니다.

### 준비된 타겟 취소

```vb
# 준비된 타겟 취소
#
# 별칭 lasttarget를 통해 다음 서버 대상에 대한 응답을 준비합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # IsWaitTargetActive는 응답 대기열을 확인합니다.
    # CancelWaitTarget는 이미 열려 있는 사용자 정의 범위를 닫지 않고 준비를 제거합니다.

    UO.WaitTargetLast()
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- IsWaitTargetActive는 응답 대기열을 확인합니다.
- CancelWaitTarget는 이미 열려 있는 사용자 정의 범위를 닫지 않고 준비를 제거합니다.

---

[ru](API-UO-WaitTargetLast) · [en](API-UO-WaitTargetLast-en) · [uk](API-UO-WaitTargetLast-uk) · [de](API-UO-WaitTargetLast-de) · [fr](API-UO-WaitTargetLast-fr) · [it](API-UO-WaitTargetLast-it) · [es](API-UO-WaitTargetLast-es) · [zh-tw](API-UO-WaitTargetLast-zh-tw) · [ja](API-UO-WaitTargetLast-ja) · [ko](API-UO-WaitTargetLast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
