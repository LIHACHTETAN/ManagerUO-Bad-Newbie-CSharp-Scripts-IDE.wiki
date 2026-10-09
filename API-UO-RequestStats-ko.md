# UO.RequestStats

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

serial로 status 문자를 요청합니다.

## 정확한 구문

```text
UO.RequestStats(ObjID:Any) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `ObjID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `serialOrName` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- RequestStats는 RequestMobileStatus(_world, serial, true)를 호출합니다. 호출은 특성 배열을 반환하지 않으며 응답을 기다리지 않습니다. GetHP/GetStr 이후에는 로컬 모델을 읽습니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

serial로 status 문자를 요청합니다.

RequestStats는 RequestMobileStatus(_world, serial, true)를 호출합니다. 호출은 특성 배열을 반환하지 않으며 응답을 기다리지 않습니다. GetHP/GetStr 이후에는 로컬 모델을 읽습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. RequestStats

RequestStats는 RequestMobileStatus(_world, serial, true)를 호출합니다. 호출은 특성 배열을 반환하지 않으며 응답을 기다리지 않습니다. GetHP/GetStr 이후에는 로컬 모델을 읽습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequestStats`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# serial로 status 문자를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # serial로 status 문자를 요청합니다.

    # serial로 status 문자를 요청합니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- serial로 status 문자를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# serial로 status 문자를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # RequestStats는 RequestMobileStatus(_world, serial, true)를 호출합니다. 호출이 배열을 반환하지 않습니다.
    # 특성이며 답변을 기대하지 않습니다. GetHP/GetStr 이후에는 로컬 모델을 읽습니다.

    # RequestStats는 RequestMobileStatus(_world, serial, true)를 호출합니다. 호출은 특성 배열을 반환하지 않으며 응답을 기다리지 않습니다. GetHP/GetStr 이후에는 로컬 모델을 읽습니다.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- RequestStats는 RequestMobileStatus(_world, serial, true)를 호출합니다. 호출은 특성 배열을 반환하지 않으며 응답을 기다리지 않습니다. GetHP/GetStr 이후에는 로컬 모델을 읽습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# serial로 status 문자를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists는 로컬 객체 로딩만 확인합니다.
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-RequestStats) · [en](API-UO-RequestStats-en) · [uk](API-UO-RequestStats-uk) · [de](API-UO-RequestStats-de) · [fr](API-UO-RequestStats-fr) · [it](API-UO-RequestStats-it) · [es](API-UO-RequestStats-es) · [zh-tw](API-UO-RequestStats-zh-tw) · [ja](API-UO-RequestStats-ja) · [ko](API-UO-RequestStats-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
