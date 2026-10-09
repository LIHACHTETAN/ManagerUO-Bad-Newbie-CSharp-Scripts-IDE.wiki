# UO.SetRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

다음 legacy 명령 UO의 기록을 준비합니다.

## 정확한 구문

```text
UO.SetRec() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 state.RecordedAction를 지우고 recordNextLegacyAction=true를 설정합니다. SetRec/UseRec를 제외하고 동일한 legacy-dispatcher에 대한 다음 호출은 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.
- 모든 마우스 동작, UO getters 또는 서버 이벤트는 기록되지 않습니다. 지원되는 legacy-dispatcher의 명령 하나만 반복합니다. 이전 저장은 즉시 삭제됩니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.
- 기록은 Integer, Decimal, String, 재귀 Array, Unit 인수 종류를 유지합니다. 다른 Object는 ToString 텍스트로 저장하며 재실행 시 원래 객체나 handle의 식별성은 복원하지 않습니다.
- RecordedAction은 공유 프로필 상태지만 recordNextLegacyAction/replayingLegacyAction은 이 InjectionApiUO 인스턴스의 private 필드입니다. 이 인스턴스만 자신의 다음 legacy 호출을 기록합니다. 다른 스크립트가 공유 기록을 지우거나 재실행할 수 있지만 이 인스턴스의 기록 대기 플래그를 소비하지는 않습니다.
- 등록된 형식은 인수 없는 SetRec()뿐입니다. RecordedAction을 즉시 지우므로 이 인스턴스가 이후 legacy 동작을 기록하기 전까지 remain()은 0입니다. 기록 대기 설정 자체는 저장 동작을 만들지 않습니다. remain()은 읽기만 하며 대기 플래그를 소비하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

다음 legacy 명령 UO의 기록을 준비합니다.

ExecuteLegacyManualAlias는 state.RecordedAction를 지우고 recordNextLegacyAction=true를 설정합니다. SetRec/UseRec를 제외하고 동일한 legacy-dispatcher에 대한 다음 호출은 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. SerializeRecordedLegacyAction

ExecuteLegacyManualAlias는 state.RecordedAction를 지우고 recordNextLegacyAction=true를 설정합니다. SetRec/UseRec를 제외하고 동일한 legacy-dispatcher에 대한 다음 호출은 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SerializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

기록은 Integer, Decimal, String, 재귀 Array, Unit 인수 종류를 유지합니다. 다른 Object는 ToString 텍스트로 저장하며 재실행 시 원래 객체나 handle의 식별성은 복원하지 않습니다.

기록은 Integer, Decimal, String, 재귀 Array, Unit 인수 종류를 유지합니다. 다른 Object는 ToString 텍스트로 저장하며 재실행 시 원래 객체나 handle의 식별성은 복원하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SerializeRecordedValue`.

#### 4. RecordedActionRemain

등록된 형식은 인수 없는 SetRec()뿐입니다. RecordedAction을 즉시 지우므로 이 인스턴스가 이후 legacy 동작을 기록하기 전까지 remain()은 0입니다. 기록 대기 설정 자체는 저장 동작을 만들지 않습니다. remain()은 읽기만 하며 대기 플래그를 소비하지 않습니다.

등록된 형식은 인수 없는 SetRec()뿐입니다. RecordedAction을 즉시 지우므로 이 인스턴스가 이후 legacy 동작을 기록하기 전까지 remain()은 0입니다. 기록 대기 설정 자체는 저장 동작을 만들지 않습니다. remain()은 읽기만 하며 대기 플래그를 소비하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `RecordedActionRemain`.

모든 마우스 동작, UO getters 또는 서버 이벤트는 기록되지 않습니다. 지원되는 legacy-dispatcher의 명령 하나만 반복합니다. 이전 저장은 즉시 삭제됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 다음 legacy 명령 UO의 기록을 준비합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 다음 legacy 명령 UO의 기록을 준비합니다.

    # 다음 legacy 명령 UO의 기록을 준비합니다.
    UO.SetRec()
    UO.Light(15)
End Sub
```

**매개변수 및 실행 설명:**

- 다음 legacy 명령 UO의 기록을 준비합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 다음 legacy 명령 UO의 기록을 준비합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 state.RecordedAction를 지우고 recordNextLegacyAction=true를 설정합니다.
    # SetRec/UseRec를 제외하고 동일한 legacy-dispatcher에 대한 다음 호출은 이름과 인수를 다음으로 직렬화합니다.
    # 명령을 실행한 다음 플래그를 지웁니다.

    # ExecuteLegacyManualAlias는 state.RecordedAction를 지우고 recordNextLegacyAction=true를 설정합니다. SetRec/UseRec를 제외하고 동일한 legacy-dispatcher에 대한 다음 호출은 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.UseRec()
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 state.RecordedAction를 지우고 recordNextLegacyAction=true를 설정합니다. SetRec/UseRec를 제외하고 동일한 legacy-dispatcher에 대한 다음 호출은 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 다음 legacy 명령 UO의 기록을 준비합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 모든 마우스 동작, UO getters 또는 서버 이벤트는 기록되지 않습니다. 반복만
    # legacy-dispatcher에서 지원되는 명령 중 하나입니다. 이전 저장은 즉시 삭제됩니다.

    # 모든 마우스 동작, UO getters 또는 서버 이벤트는 기록되지 않습니다. 지원되는 legacy-dispatcher의 명령 하나만 반복합니다. 이전 저장은 즉시 삭제됩니다.
    UO.SetRec()
    UO.TextPrint("This is not a legacy recording route")
    UO.Light(15)
    UO.UseRec()
End Sub
```

**매개변수 및 실행 설명:**

- 모든 마우스 동작, UO getters 또는 서버 이벤트는 기록되지 않습니다. 지원되는 legacy-dispatcher의 명령 하나만 반복합니다. 이전 저장은 즉시 삭제됩니다.

---

[ru](API-UO-SetRec) · [en](API-UO-SetRec-en) · [uk](API-UO-SetRec-uk) · [de](API-UO-SetRec-de) · [fr](API-UO-SetRec-fr) · [it](API-UO-SetRec-it) · [es](API-UO-SetRec-es) · [zh-tw](API-UO-SetRec-zh-tw) · [ja](API-UO-SetRec-ja) · [ko](API-UO-SetRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
