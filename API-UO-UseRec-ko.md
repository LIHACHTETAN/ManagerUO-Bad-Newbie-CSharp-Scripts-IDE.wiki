# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

저장된 legacy 명령 UO를 반복합니다.

## 정확한 구문

```text
UO.UseRec() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사 및 typed 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias를 호출합니다.
- replayingLegacyAction 플래그는 재생이 자체적으로 작성되지 않도록 보호하고 오류가 발생한 경우에도 finally에 의해 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial는 저장된 유형과 현재 세계에 따라 결정됩니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.
- 기록은 Integer, Decimal, String, 재귀 Array, Unit 인수 종류를 유지합니다. 다른 Object는 ToString 텍스트로 저장하며 재실행 시 원래 객체나 handle의 식별성은 복원하지 않습니다.
- RecordedAction은 공유 프로필 상태지만 recordNextLegacyAction/replayingLegacyAction은 이 InjectionApiUO 인스턴스의 private 필드입니다. 이 인스턴스만 자신의 다음 legacy 호출을 기록합니다. 다른 스크립트가 공유 기록을 지우거나 재실행할 수 있지만 이 인스턴스의 기록 대기 플래그를 소비하지는 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

저장된 legacy 명령 UO를 반복합니다.

TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사 및 typed 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias를 호출합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사 및 typed 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias를 호출합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

기록은 Integer, Decimal, String, 재귀 Array, Unit 인수 종류를 유지합니다. 다른 Object는 ToString 텍스트로 저장하며 재실행 시 원래 객체나 handle의 식별성은 복원하지 않습니다.

기록은 Integer, Decimal, String, 재귀 Array, Unit 인수 종류를 유지합니다. 다른 Object는 ToString 텍스트로 저장하며 재실행 시 원래 객체나 handle의 식별성은 복원하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SerializeRecordedValue`.

replayingLegacyAction 플래그는 재생이 자체적으로 작성되지 않도록 보호하고 오류가 발생한 경우에도 finally에 의해 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial는 저장된 유형과 현재 세계에 따라 결정됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 저장된 legacy 명령 UO를 반복합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 저장된 legacy 명령 UO를 반복합니다.

    # 저장된 legacy 명령 UO를 반복합니다.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**매개변수 및 실행 설명:**

- 저장된 legacy 명령 UO를 반복합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 저장된 legacy 명령 UO를 반복합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사 및 typed 인수를 확인합니다. 아니요/잘못됨
    # 항목 - 로컬 메시지, 아무 작업도 수행하지 않습니다. 유효한 항목 호출
    # 이름과 인수가 저장된 ExecuteLegacyManualAlias입니다.

    # TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사 및 typed 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias를 호출합니다.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**매개변수 및 실행 설명:**

- TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사 및 typed 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias를 호출합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 저장된 legacy 명령 UO를 반복합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # replayingLegacyAction 플래그는 리플레이가 자체적으로 작성되는 것을 방지하고 finally에 의해 지워집니다.
    # 오류가 발생한 경우. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial
    # 저장된 유형과 현재 세계에 따라 해결됩니다.

    # replayingLegacyAction 플래그는 재생이 자체적으로 작성되지 않도록 보호하고 오류가 발생한 경우에도 finally에 의해 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial는 저장된 유형과 현재 세계에 따라 결정됩니다.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**매개변수 및 실행 설명:**

- replayingLegacyAction 플래그는 재생이 자체적으로 작성되지 않도록 보호하고 오류가 발생한 경우에도 finally에 의해 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial는 저장된 유형과 현재 세계에 따라 결정됩니다.

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
