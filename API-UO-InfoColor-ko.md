# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

알려진 개체 hue를 인쇄합니다.

## 정확한 구문

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## 매개변수

- `object` — 선택적 serial/별칭. 인수가 없는 경우 - self가 아닌 bridge.LastTarget입니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 bridge.GetColor를 읽고, X4에서 0x 형식을 지정하고, SystemMessage를 통해 출력합니다. Integer 값의 경우 GetColor를 사용합니다. 이 명령의 결과는 hue를 반환하지 않습니다.
- 로컬 색상을 읽을 수 있습니다. 알 수 없는 객체는 bridge(보통 0) 규칙에 따라 GetColor 값을 제공합니다. Zero hue 자체는 객체가 없음을 증명하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

알려진 개체 hue를 인쇄합니다.

ExecuteLegacyManualAlias는 bridge.GetColor를 읽고, X4에서 0x 형식을 지정하고, SystemMessage를 통해 출력합니다. Integer 값의 경우 GetColor를 사용합니다. 이 명령의 결과는 hue를 반환하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias는 bridge.GetColor를 읽고, X4에서 0x 형식을 지정하고, SystemMessage를 통해 출력합니다. Integer 값의 경우 GetColor를 사용합니다. 이 명령의 결과는 hue를 반환하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetColor`.

로컬 색상을 읽을 수 있습니다. 알 수 없는 객체는 bridge(보통 0) 규칙에 따라 GetColor 값을 제공합니다. Zero hue 자체는 객체가 없음을 증명하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 알려진 개체 hue를 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 알려진 개체 hue를 인쇄합니다.

    # 알려진 개체 hue를 인쇄합니다.
    UO.InfoColor()
End Sub
```

**매개변수 및 실행 설명:**

- 알려진 개체 hue를 인쇄합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 알려진 개체 hue를 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 bridge.GetColor를 읽고, X4에서 0x 형식을 지정하고 다음을 통해 출력합니다.
    # SystemMessage. Integer 값의 경우 GetColor를 사용합니다. 이 명령은 결과를 반환하지 않습니다
    # hue.

    # ExecuteLegacyManualAlias는 bridge.GetColor를 읽고, X4에서 0x 형식을 지정하고, SystemMessage를 통해 출력합니다. Integer 값의 경우 GetColor를 사용합니다. 이 명령의 결과는 hue를 반환하지 않습니다.
    UO.InfoColor("self")
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 bridge.GetColor를 읽고, X4에서 0x 형식을 지정하고, SystemMessage를 통해 출력합니다. Integer 값의 경우 GetColor를 사용합니다. 이 명령의 결과는 hue를 반환하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 알려진 개체 hue를 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 로컬 색상을 읽을 수 있습니다. 알 수 없는 객체는 bridge 규칙에 따라 GetColor 값을 제공합니다(보통
    # 0). Zero hue 자체는 객체가 없음을 증명하지 않습니다.

    # 로컬 색상을 읽을 수 있습니다. 알 수 없는 객체는 bridge(보통 0) 규칙에 따라 GetColor 값을 제공합니다. Zero hue 자체는 객체가 없음을 증명하지 않습니다.
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 색상을 읽을 수 있습니다. 알 수 없는 객체는 bridge(보통 0) 규칙에 따라 GetColor 값을 제공합니다. Zero hue 자체는 객체가 없음을 증명하지 않습니다.

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
