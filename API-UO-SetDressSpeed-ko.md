# UO.SetDressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

옷 갈아입기 요청 사이에 일시 중지를 설정합니다.

## 정확한 구문

```text
UO.SetDressSpeed(delayms:Integer) -> Unit
```

## 매개변수

- `delayms` — Integer, 밀리초. 값은 10..10000(포함)로 제한됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- SetDressSpeed는 state.DressSpeed = max(10, min(10000, delayms))를 저장합니다. 저장된 세트 작업은 이를 활용합니다. 서버에서 허용하는 작업 속도는 변경되지 않습니다.
- 10보다 작은 값은 10가 되고, 10000보다 큰 값은 10000가 됩니다. 팀에서는 물건을 착용하거나 벗지 않습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SetDressSpeed

옷 갈아입기 요청 사이에 일시 중지를 설정합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SetDressSpeed`.

10보다 작은 값은 10가 되고, 10000보다 큰 값은 10000가 됩니다. 팀에서는 물건을 착용하거나 벗지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 옷 갈아입기 요청 사이에 일시 중지를 설정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 옷 갈아입기 요청 사이에 일시 중지를 설정합니다.

    # 옷 갈아입기 요청 사이에 일시 중지를 설정합니다.
    UO.SetDressSpeed(250)
End Sub
```

**매개변수 및 실행 설명:**

- 옷 갈아입기 요청 사이에 일시 중지를 설정합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 옷 갈아입기 요청 사이에 일시 중지를 설정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # SetDressSpeed는 state.DressSpeed = max(10, min(10000, delayms))를 저장합니다. 그들은 이것을 이용한다
    # 저장된 세트의 작업; 서버에서 허용하는 작업 속도는 변경되지 않습니다.

    # SetDressSpeed는 state.DressSpeed = max(10, min(10000, delayms))를 저장합니다. 저장된 세트 작업은 이를 활용합니다. 서버에서 허용하는 작업 속도는 변경되지 않습니다.
    UO.SetDressSpeed(0)
    UO.Print(UO.DressSpeed())
End Sub
```

**매개변수 및 실행 설명:**

- SetDressSpeed는 state.DressSpeed = max(10, min(10000, delayms))를 저장합니다. 저장된 세트 작업은 이를 활용합니다. 서버에서 허용하는 작업 속도는 변경되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 옷 갈아입기 요청 사이에 일시 중지를 설정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 10보다 작은 값은 10가 되고, 10000보다 큰 값은 10000가 됩니다. 팀은 착용하거나 벗지 않습니다.
    # 항목.

    # 10보다 작은 값은 10가 되고, 10000보다 큰 값은 10000가 됩니다. 팀에서는 물건을 착용하거나 벗지 않습니다.
    UO.SetDressSpeed(20000)
    UO.Print(UO.DressSpeed())
End Sub
```

**매개변수 및 실행 설명:**

- 10보다 작은 값은 10가 되고, 10000보다 큰 값은 10000가 됩니다. 팀에서는 물건을 착용하거나 벗지 않습니다.

---

[ru](API-UO-SetDressSpeed) · [en](API-UO-SetDressSpeed-en) · [uk](API-UO-SetDressSpeed-uk) · [de](API-UO-SetDressSpeed-de) · [fr](API-UO-SetDressSpeed-fr) · [it](API-UO-SetDressSpeed-it) · [es](API-UO-SetDressSpeed-es) · [zh-tw](API-UO-SetDressSpeed-zh-tw) · [ja](API-UO-SetDressSpeed-ja) · [ko](API-UO-SetDressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
