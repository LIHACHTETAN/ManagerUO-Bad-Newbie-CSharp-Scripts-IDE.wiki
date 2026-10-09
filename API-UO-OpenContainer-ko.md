# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

컨테이너 열기를 요청합니다.

## 정확한 구문

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `timeout` — 선택적 Integer, 밀리초; 기본 0. 음수 값은 기대감을 추가하지 않습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.OpenContainer는 UseObject(id)를 호출한 다음 timeout>0인 경우에만 Wait(timeout)를 호출합니다. 일시 중지는 고정되어 있습니다. 컨테이너의 유무/내용물은 확인되지 않습니다.
- timeout가 없으면 일시 중지가 없습니다. 일시 중지가 끝났다고 해서 콘텐츠가 열렸거나 완전히 로드되었다는 증거로 간주되어서는 안 됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. OpenContainer

컨테이너 열기를 요청합니다.

Bridge.OpenContainer는 UseObject(id)를 호출한 다음 timeout>0인 경우에만 Wait(timeout)를 호출합니다. 일시 중지는 고정되어 있습니다. 컨테이너의 유무/내용물은 확인되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `OpenContainer`.

#### 2. OpenContainer

Bridge.OpenContainer는 UseObject(id)를 호출한 다음 timeout>0인 경우에만 Wait(timeout)를 호출합니다. 일시 중지는 고정되어 있습니다. 컨테이너의 유무/내용물은 확인되지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `OpenContainer`.

timeout가 없으면 일시 중지가 없습니다. 일시 중지가 끝났다고 해서 콘텐츠가 열렸거나 완전히 로드되었다는 증거로 간주되어서는 안 됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 컨테이너 열기를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 컨테이너 열기를 요청합니다.

    # 컨테이너 열기를 요청합니다.
    UO.OpenContainer("lasttarget")
End Sub
```

**매개변수 및 실행 설명:**

- 컨테이너 열기를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 컨테이너 열기를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.OpenContainer는 UseObject(id)를 호출한 다음 timeout>0인 경우에만 Wait(timeout)를 호출합니다. 일시중지
    # 고정; 컨테이너의 유무/내용물은 확인되지 않습니다.

    # Bridge.OpenContainer는 UseObject(id)를 호출한 다음 timeout>0인 경우에만 Wait(timeout)를 호출합니다. 일시 중지는 고정되어 있습니다. 컨테이너의 유무/내용물은 확인되지 않습니다.
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.OpenContainer는 UseObject(id)를 호출한 다음 timeout>0인 경우에만 Wait(timeout)를 호출합니다. 일시 중지는 고정되어 있습니다. 컨테이너의 유무/내용물은 확인되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 컨테이너 열기를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # timeout가 없으면 일시 중지가 없습니다. 일시 중지의 끝은 시작 또는 완료의 증거로 간주되어서는 안 됩니다.
    # 콘텐츠를 다운로드하세요.

    # timeout가 없으면 일시 중지가 없습니다. 일시 중지가 끝났다고 해서 콘텐츠가 열렸거나 완전히 로드되었다는 증거로 간주되어서는 안 됩니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- timeout가 없으면 일시 중지가 없습니다. 일시 중지가 끝났다고 해서 콘텐츠가 열렸거나 완전히 로드되었다는 증거로 간주되어서는 안 됩니다.

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
