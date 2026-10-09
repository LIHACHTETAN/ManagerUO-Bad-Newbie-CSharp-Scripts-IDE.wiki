# UO.GetGumpCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

짧은 버전 GetGumpsCount: 활성 서버 검프 수.

## 정확한 구문

```text
UO.GetGumpCount() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer >= 0 - 마지막 창의 인덱스가 아닌 창 수입니다. 0 - 목록이 비어 있습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetGumpCount

짧은 버전 GetGumpsCount: 활성 서버 검프 수. 이 단계에서는 `GetGumpCount`가 호출됩니다. 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

```csharp
public int GetGumpCount() => bridge.GetGumpCount();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetGumpCount`.

#### 2. GetGumpCount

`GetGumpCount` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpCount`.

외부 명령의 결과: Integer >= 0 - 마지막 창의 인덱스가 아닌 창 수입니다. 0 - 목록이 비어 있습니다.


## 예제

### 창문 확인

```vb
# 창문 확인
#
# 짧은 버전 GetGumpsCount: 활성 서버 검프 수.
#
# Integer >= 0 - 마지막 창의 인덱스가 아닌 창 수입니다. 0 - 목록이 비어 있습니다.

SUB Main()
    # 논쟁이 없습니다. count=0는 현재 목록에 서버 창이 없음을 의미합니다.

    # 논쟁이 없습니다. count=0는 현재 목록에 서버 창이 없음을 의미합니다.
    VAR count = UO.GetGumpsCount()
    IF count = 0 THEN
        UO.Print('No server gumps')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. count=0는 현재 목록에 서버 창이 없음을 의미합니다.

### ID 목록

```vb
# ID 목록
#
# 짧은 버전 GetGumpsCount: 활성 서버 검프 수.
#
# Integer >= 0 - 마지막 창의 인덱스가 아닌 창 수입니다. 0 - 목록이 비어 있습니다.

SUB Main()
    # i는 0의 인덱스입니다. 결과 ID는 목록의 위치가 아닌 창 유형을 식별합니다.
    # 이동 중에 창이 변경되면 목록을 다시 읽어야 합니다. count는 인터페이스를 차단하지 않습니다.

    # i는 0의 인덱스입니다. 결과 ID는 목록의 위치가 아닌 창 유형을 식별합니다.
    VAR count = UO.GetGumpsCount()
    VAR i = 0
    WHILE i < count
        UO.Print(Hex(UO.GetGumpID(i)))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- i는 0의 인덱스입니다. 결과 ID는 목록의 위치가 아닌 창 유형을 식별합니다.
- 이동 중에 창이 변경되면 목록을 다시 읽어야 합니다. count는 인터페이스를 차단하지 않습니다.

### 목록의 마지막 요소를 읽습니다.

```vb
# 목록의 마지막 요소를 읽습니다.
#
# 짧은 버전 GetGumpsCount: 활성 서버 검프 수.
#
# Integer >= 0 - 마지막 창의 인덱스가 아닌 창 수입니다. 0 - 목록이 비어 있습니다.

SUB Main()
    # count-1는 현재 목록의 마지막 인덱스이며 최신 창을 보장하지는 않습니다. 읽기 전에 창이 사라진 경우 info는 비어 있습니다.

    # count-1는 현재 목록의 마지막 인덱스이며 최신 창을 보장하지는 않습니다. 읽기 전에 창이 사라진 경우 info는 비어 있습니다.
    VAR count = UO.GetGumpsCount()
    IF count > 0 THEN
        VAR info = UO.GetGumpInfo(count - 1)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- count-1는 현재 목록의 마지막 인덱스이며 최신 창을 보장하지는 않습니다. 읽기 전에 창이 사라진 경우 info는 비어 있습니다.

---

[ru](API-UO-GetGumpCount) · [en](API-UO-GetGumpCount-en) · [uk](API-UO-GetGumpCount-uk) · [de](API-UO-GetGumpCount-de) · [fr](API-UO-GetGumpCount-fr) · [it](API-UO-GetGumpCount-it) · [es](API-UO-GetGumpCount-es) · [zh-tw](API-UO-GetGumpCount-zh-tw) · [ja](API-UO-GetGumpCount-ja) · [ko](API-UO-GetGumpCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
