# UO.Light

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트의 전체 조명을 로컬로 설정합니다.

## 정확한 구문

```text
UO.Light() -> Unit
UO.Light(value:Any) -> Unit
```

## 매개변수

- `value` — 선택적 정수: 0..30, 이 범위로 제한됩니다. 인수 없는 형식은 0를 사용합니다. 이것은 읽기가 아니라 쓰기입니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight는 Light.Overall 및 Light.RealOverall에 byte의 제한된 값을 할당합니다.
- 다른 플레이어의 조명을 변경하지 않으며 서버에 요청하지 않습니다. 다음 조명 서버 패키지가 값을 대체할 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

클라이언트의 전체 조명을 로컬로 설정합니다.

ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight는 Light.Overall 및 Light.RealOverall에 byte의 제한된 값을 할당합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. SetLight

ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight는 Light.Overall 및 Light.RealOverall에 byte의 제한된 값을 할당합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetLight`.

다른 플레이어의 조명을 변경하지 않으며 서버에 요청하지 않습니다. 다음 조명 서버 패키지가 값을 대체할 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 클라이언트의 전체 조명을 로컬로 설정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 클라이언트의 전체 조명을 로컬로 설정합니다.

    # 클라이언트의 전체 조명을 로컬로 설정합니다.
    UO.Light()
End Sub
```

**매개변수 및 실행 설명:**

- 클라이언트의 전체 조명을 로컬로 설정합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 클라이언트의 전체 조명을 로컬로 설정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight
    # Light.Overall 및 Light.RealOverall에 제한된 값 byte를 할당합니다.

    # ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight는 Light.Overall 및 Light.RealOverall에 byte의 제한된 값을 할당합니다.
    UO.Light(15)
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight는 Light.Overall 및 Light.RealOverall에 byte의 제한된 값을 할당합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 클라이언트의 전체 조명을 로컬로 설정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 다른 플레이어의 조명을 변경하지 않으며 서버에 요청하지 않습니다. 다음 서버
    # 조명 패키지는 값을 대체할 수 있습니다.

    # 다른 플레이어의 조명을 변경하지 않으며 서버에 요청하지 않습니다. 다음 조명 서버 패키지가 값을 대체할 수 있습니다.
    UO.Light(99)
    UO.Print("Light clamped to 30")
End Sub
```

**매개변수 및 실행 설명:**

- 다른 플레이어의 조명을 변경하지 않으며 서버에 요청하지 않습니다. 다음 조명 서버 패키지가 값을 대체할 수 있습니다.

---

[ru](API-UO-Light) · [en](API-UO-Light-en) · [uk](API-UO-Light-uk) · [de](API-UO-Light-de) · [fr](API-UO-Light-fr) · [it](API-UO-Light-it) · [es](API-UO-Light-es) · [zh-tw](API-UO-Light-zh-tw) · [ja](API-UO-Light-ja) · [ko](API-UO-Light-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
