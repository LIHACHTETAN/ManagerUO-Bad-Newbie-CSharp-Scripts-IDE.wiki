# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막으로 저장된 tile 대상을 읽습니다.

## 정확한 구문

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## 매개변수

- `index` — 옵션 Integer 0..3: 0=graphic, 1=X, 2=Y, 3=Z. 범위를 벗어났습니다. - 0. 인덱스가 없으면 전체 레코드의 행이 반환됩니다.

## 반환값

인수 없음 String "graphic X Y Z" 10진수 필드 포함; 한 필드의 index - Integer를 사용합니다. 누락/짧은 항목은 0으로 채워집니다.

## 동작

- NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 줄에 map/hue/serial가 포함되어 있지 않습니다. 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.
- 이 명령은 저장된 tile 대상만 읽습니다. target를 생성하지 않으며 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")는 별도의 레코드 가용성 확인을 사용합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. LastTile

마지막으로 저장된 tile 대상을 읽습니다.

NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 줄에 map/hue/serial가 포함되어 있지 않습니다. 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 줄에 map/hue/serial가 포함되어 있지 않습니다. 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.

이 명령은 저장된 tile 대상만 읽습니다. target를 생성하지 않으며 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")는 별도의 레코드 가용성 확인을 사용합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `NormalizeLastTile`.

#### 3. LastTile

이 명령은 저장된 tile 대상만 읽습니다. target를 생성하지 않으며 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")는 별도의 레코드 가용성 확인을 사용합니다.

인수 없음 String "graphic X Y Z" 10진수 필드 포함; 한 필드의 index - Integer를 사용합니다. 누락/짧은 항목은 0으로 채워집니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `LastTile`.

이 명령은 저장된 tile 대상만 읽습니다. target를 생성하지 않으며 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")는 별도의 레코드 가용성 확인을 사용합니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 마지막으로 저장된 tile 대상을 읽습니다.
#
# 인수 없음 String "graphic X Y Z" 10진수 필드 포함; 한 필드의 index - Integer를 사용합니다.
# 누락/짧은 항목은 0으로 채워집니다.

Sub Main()
    # 마지막으로 저장된 tile 대상을 읽습니다.

    # 마지막으로 저장된 tile 대상을 읽습니다.
    UO.Print(UO.LastTile())
End Sub
```

**매개변수 및 실행 설명:**

- 마지막으로 저장된 tile 대상을 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 마지막으로 저장된 tile 대상을 읽습니다.
#
# 인수 없음 String "graphic X Y Z" 10진수 필드 포함; 한 필드의 index - Integer를 사용합니다.
# 누락/짧은 항목은 0으로 채워집니다.

Sub Main()
    # NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 줄에 map/hue/serial가 포함되어 있지 않습니다.
    # 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.

    # NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 줄에 map/hue/serial가 포함되어 있지 않습니다. 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**매개변수 및 실행 설명:**

- NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 줄에 map/hue/serial가 포함되어 있지 않습니다. 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 마지막으로 저장된 tile 대상을 읽습니다.
#
# 인수 없음 String "graphic X Y Z" 10진수 필드 포함; 한 필드의 index - Integer를 사용합니다.
# 누락/짧은 항목은 0으로 채워집니다.

Sub Main()
    # 이 명령은 저장된 tile 대상만 읽습니다. target를 생성하지 않으며 새 셀을 선택하지 않습니다.
    # WaitTargetTile("lasttile")는 별도의 레코드 가용성 확인을 사용합니다.

    # 이 명령은 저장된 tile 대상만 읽습니다. target를 생성하지 않으며 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")는 별도의 레코드 가용성 확인을 사용합니다.
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**매개변수 및 실행 설명:**

- 이 명령은 저장된 tile 대상만 읽습니다. target를 생성하지 않으며 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")는 별도의 레코드 가용성 확인을 사용합니다.

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
