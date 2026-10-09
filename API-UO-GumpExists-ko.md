# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

하나의 선택기 또는 정확한 쌍 serial/GumpID를 사용하여 서버 검프가 있는지 확인합니다.

## 정확한 구문

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## 매개변수

- `id` — 단일 인수 형식: 숫자 serial, GumpID 또는 0가 포함된 인덱스. -1는 여기서 마지막 검프를 선택하지 않습니다.
- `firstId` — 2인수 형식: 숫자 32비트 serial(최상위 비트가 있는 음수 Integer 포함)
- `secondId` — 2인수 형식: 정확한 32비트 GumpID. wildcard가 아닌 0가 정확한 숫자입니다. -1만이 단일 인수 검사 firstId로 serial/GumpID/index로 다시 전환됩니다.

## 반환값

Integer — 1, 해당 창이 현재 존재하는 경우; 그렇지 않으면 0. 인덱스, serial 또는 일치 항목 수를 반환하지 않습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 수표는 창을 선택하지 않으며 예약하지도 않습니다. ID 쌍은 전체적으로 검사됩니다. 최상위 비트가 있는 ID는 필터를 비활성화하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. GumpExists

하나의 선택기 또는 정확한 쌍 serial/GumpID를 사용하여 서버 검프가 있는지 확인합니다.

등록된 양식:
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

테스트된 조각 C#:
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GumpExists`.

#### 2. GumpExists

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

수표는 창을 선택하지 않으며 예약하지도 않습니다. ID 쌍은 전체적으로 검사됩니다. 최상위 비트가 있는 ID는 필터를 비활성화하지 않습니다.

테스트된 조각 C#:
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GumpExists`.

#### 3. GumpExists

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

수표는 창을 선택하지 않으며 예약하지도 않습니다. ID 쌍은 전체적으로 검사됩니다. 최상위 비트가 있는 ID는 필터를 비활성화하지 않습니다.

테스트된 조각 C#:
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GumpExists`.

Integer — 1, 해당 창이 현재 존재하는 경우; 그렇지 않으면 0. 인덱스, serial 또는 일치 항목 수를 반환하지 않습니다.


## 예제

### 알려진 ID 확인

```vb
# 알려진 ID 확인
#
# 하나의 선택기 또는 정확한 쌍 serial/GumpID를 사용하여 서버 검프가 있는지 확인합니다.
#
# Integer — 1, 해당 창이 현재 존재하는 경우; 그렇지 않으면 0입니다. 인덱스를 반환하지 않습니다
# serial 또는 일치하는 수입니다.

SUB Main()
    # 0x87654321 - 원하는 GumpID 또는 serial. 하나의 인수는 이러한 ID 공간을 구별하지 않습니다.

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**매개변수 및 실행 설명:**

- 0x87654321 - 원하는 GumpID 또는 serial. 하나의 인수는 이러한 ID 공간을 구별하지 않습니다.

### 정확한 쌍을 확인하세요

```vb
# 정확한 쌍을 확인하세요
#
# 하나의 선택기 또는 정확한 쌍 serial/GumpID를 사용하여 서버 검프가 있는지 확인합니다.
#
# Integer — 1, 해당 창이 현재 존재하는 경우; 그렇지 않으면 0입니다. 인덱스를 반환하지 않습니다
# serial 또는 일치하는 수입니다.

SUB Main()
    # 첫 번째 숫자는 serial이고 두 번째 숫자는 GumpID입니다. 서명된 Integer에서는 둘 다 음수이지만 비교는
    # 모든 32 비트를 저장합니다.

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 숫자는 serial이고 두 번째 숫자는 GumpID입니다. 부호 있는 Integer에서는 둘 다 음수이지만 비교에서는 모든 32 비트가 유지됩니다.

### 저장된 ID 확인

```vb
# 저장된 ID 확인
#
# 하나의 선택기 또는 정확한 쌍 serial/GumpID를 사용하여 서버 검프가 있는지 확인합니다.
#
# Integer — 1, 해당 창이 현재 존재하는 경우; 그렇지 않으면 0입니다. 인덱스를 반환하지 않습니다
# serial 또는 일치하는 수입니다.

SUB Main()
    # info[0]/info[1]는 동일한 이미지에 속합니다. exists=1는 현재 해당 쌍을 사용할 수 있음을 의미합니다. 다시
    # 동일한 쌍이 있는 열린 창은 이전 창과 다르지 않습니다.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- info[0]/info[1]는 동일한 이미지에 속합니다. exists=1는 현재 해당 쌍을 사용할 수 있음을 의미합니다. 동일한 쌍으로 다시 열린 창은 이전 창과 다르지 않습니다.

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
