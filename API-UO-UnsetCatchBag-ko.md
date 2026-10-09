# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Grab에 대한 수신 컨테이너를 지웁니다.

## 정확한 구문

```text
UO.UnsetCatchBag() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 UnsetReceivingContainer를 호출합니다. bridge는 ReceivingContainer=0를 할당합니다. 후속 Grab는 백팩을 사용합니다. 이것은 가방 제거가 아닙니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

Grab에 대한 수신 컨테이너를 지웁니다.

ExecuteLegacyManualAlias는 UnsetReceivingContainer를 호출합니다. bridge는 ReceivingContainer=0를 할당합니다. 후속 Grab는 백팩을 사용합니다. 이것은 가방 제거가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias는 UnsetReceivingContainer를 호출합니다. bridge는 ReceivingContainer=0를 할당합니다. 후속 Grab는 백팩을 사용합니다. 이것은 가방 제거가 아닙니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UnsetReceivingContainer`.

지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# Grab에 대한 수신 컨테이너를 지웁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Grab에 대한 수신 컨테이너를 지웁니다.

    # Grab에 대한 수신 컨테이너를 지웁니다.
    UO.UnsetCatchBag()
End Sub
```

**매개변수 및 실행 설명:**

- Grab에 대한 수신 컨테이너를 지웁니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# Grab에 대한 수신 컨테이너를 지웁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 UnsetReceivingContainer를 호출합니다. bridge 할당
    # ReceivingContainer=0. 후속 Grab는 배낭을 사용합니다. 이것은 가방 제거가 아닙니다.

    # ExecuteLegacyManualAlias는 UnsetReceivingContainer를 호출합니다. bridge는 ReceivingContainer=0를 할당합니다. 후속 Grab는 백팩을 사용합니다. 이것은 가방 제거가 아닙니다.
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 UnsetReceivingContainer를 호출합니다. bridge는 ReceivingContainer=0를 할당합니다. 후속 Grab는 백팩을 사용합니다. 이것은 가방 제거가 아닙니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# Grab에 대한 수신 컨테이너를 지웁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지정된 로컬 데이터만 수정하거나 표시합니다. 서버 확인은 이쪽으로부터
    # 팀이 없습니다.

    # 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**매개변수 및 실행 설명:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
