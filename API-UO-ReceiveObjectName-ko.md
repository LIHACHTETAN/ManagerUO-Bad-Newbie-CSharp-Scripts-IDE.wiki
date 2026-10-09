# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

쿼리를 통해 개체 이름 single-click를 요청합니다.

## 정확한 구문

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `timeout` — 선택적 Integer, 밀리초; 기본 0. 음수 값은 기대감을 추가하지 않습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 GetName(id)가 빌 때까지 max(0,timeout)까지 기다립니다. 25 ms 이하로 일시 중지됩니다. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.
- timeout가 없으면 Click만 실행됩니다. 반환 이름이 없습니다. GetName를 별도로 읽으십시오. 대기의 끝은 timeout를 나타낼 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ReceiveObjectName

쿼리를 통해 개체 이름 single-click를 요청합니다.

Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 GetName(id)가 빌 때까지 max(0,timeout)까지 기다립니다. 25 ms 이하로 일시 중지됩니다. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 GetName(id)가 빌 때까지 max(0,timeout)까지 기다립니다. 25 ms 이하로 일시 중지됩니다. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ReceiveObjectName`.

timeout가 없으면 Click만 실행됩니다. 반환 이름이 없습니다. GetName를 별도로 읽으십시오. 대기의 끝은 timeout를 나타낼 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 쿼리를 통해 개체 이름 single-click를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 쿼리를 통해 개체 이름 single-click를 요청합니다.

    # 쿼리를 통해 개체 이름 single-click를 요청합니다.
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**매개변수 및 실행 설명:**

- 쿼리를 통해 개체 이름 single-click를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 쿼리를 통해 개체 이름 single-click를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 max(0,timeout)가 GetName(id)가 될 때까지 기다립니다.
    # 비어 있음; 25 ms 이상 일시 중지되지 않습니다. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.

    # Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 GetName(id)가 빌 때까지 max(0,timeout)까지 기다립니다. 25 ms 이하로 일시 중지됩니다. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 GetName(id)가 빌 때까지 max(0,timeout)까지 기다립니다. 25 ms 이하로 일시 중지됩니다. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 쿼리를 통해 개체 이름 single-click를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # timeout가 없으면 Click만 실행됩니다. 반환 이름이 없습니다. GetName를 별도로 읽으십시오.
    # 대기의 끝은 timeout를 나타낼 수 있습니다.

    # timeout가 없으면 Click만 실행됩니다. 반환 이름이 없습니다. GetName를 별도로 읽으십시오. 대기의 끝은 timeout를 나타낼 수 있습니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- timeout가 없으면 Click만 실행됩니다. 반환 이름이 없습니다. GetName를 별도로 읽으십시오. 대기의 끝은 timeout를 나타낼 수 있습니다.

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
