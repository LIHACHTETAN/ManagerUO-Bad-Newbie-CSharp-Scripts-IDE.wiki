# UO.LOSOptions

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 매개변수 마스크 LOS runtime를 읽거나 저장합니다.

## 정확한 구문

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

## 매개변수

- `value` — 선택적인 Integer; 인수 없음 읽기 전용. 이 스레드에서는 범위와 개별 비트가 확인되지 않습니다. 낮은 바이트(value & 0xFF)가 알고리즘 1..4를 선택하고 다른 값은 CheckLosCell에서 3을 사용합니다. 1/2는 Wall·Impassable, 3은 NoShoot도 차단합니다. 4는 0x200일 때만 NoShoot를 켜고 0x400일 때만 Window 장애물을 건너뜁니다. 0x100은 모든 알고리즘에서 대각선 각 단계의 양옆 셀도 검사합니다. value=0은 추가 CheckLosCell·대각선 검사를 끄지만 BadLocations·CheckWorldStep은 유지합니다. 4+0x100+0x200+0x400은 custom과 세 플래그를 선택합니다. setter는 정규화하지 않고 원래 Integer를 저장합니다.

## 반환값

Integer - 녹화 가능 후 state.LosOptions. 이는 Boolean가 아닌 매개변수 코드/마스크이며 가시성 검사 결과도 아닙니다.

## 동작

- ExecuteClientApiCompatibility는 인수가 주어지면 state.LosOptions를 할당하고 동일한 필드를 반환합니다. 호출은 CheckLOS를 실행하지 않으며 벽을 확인하지 않습니다.
- 설정은 runtime에 속합니다. 서버 가시성을 보장하지 않으며 장애물을 통과하는 방법도 아닙니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.
- 낮은 바이트(value & 0xFF)가 알고리즘 1..4를 선택하고 다른 값은 CheckLosCell에서 3을 사용합니다. 1/2는 Wall·Impassable, 3은 NoShoot도 차단합니다. 4는 0x200일 때만 NoShoot를 켜고 0x400일 때만 Window 장애물을 건너뜁니다. 0x100은 모든 알고리즘에서 대각선 각 단계의 양옆 셀도 검사합니다. value=0은 추가 CheckLosCell·대각선 검사를 끄지만 BadLocations·CheckWorldStep은 유지합니다. 4+0x100+0x200+0x400은 custom과 세 플래그를 선택합니다. setter는 정규화하지 않고 원래 Integer를 저장합니다.
- 길이가 0이 아닌 광선은 현재 로드한 _world.Map/World.Map만 읽습니다. CheckWorldStep는 WorldNum == _world.MapIndex와 유효한 Player.Pathfinder를 요구하며 다른 facet을 로드하거나 조회하지 않습니다. 지도·플레이어·pathfinder가 없거나 불가능한 단계면 0입니다. X/Y가 같으면 셀 루프를 건너뛰며 X/Y가 0..65535, WorldNum이 0..255, abs(Zfrom-Zto)<=20이면 지도 없이 또는 다른 지도 번호로도 1입니다. 기하·도달 가능성을 증명하지 않으며 서버 LOS 판단이 아닌 로컬 검사입니다.
- CheckLosCell는 셀의 로드된 Land/Static/Multi/Item을 검사합니다. Impassable Land는 abs(rayZ-land.Z)<=20이면 차단합니다. Static/Multi/Item 플래그는 tile.Z-2 .. tile.Z+max(1,Height)+2에서 적용하며 custom에서 허용한 Window는 Wall/Impassable/NoShoot 검사 전에 건너뜁니다. X/Y는 Bresenham으로 최대 4096단계이며 Z는 CheckWorldStep 표면 결과를 따르고 Zto로 선형 보간하지 않습니다. 최종 높이 허용차는 20입니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

로컬 매개변수 마스크 LOS runtime를 읽거나 저장합니다.

Integer - 녹화 가능 후 state.LosOptions. 이는 Boolean가 아닌 매개변수 코드/마스크이며 가시성 검사 결과도 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

낮은 바이트(value & 0xFF)가 알고리즘 1..4를 선택하고 다른 값은 CheckLosCell에서 3을 사용합니다. 1/2는 Wall·Impassable, 3은 NoShoot도 차단합니다. 4는 0x200일 때만 NoShoot를 켜고 0x400일 때만 Window 장애물을 건너뜁니다. 0x100은 모든 알고리즘에서 대각선 각 단계의 양옆 셀도 검사합니다. value=0은 추가 CheckLosCell·대각선 검사를 끄지만 BadLocations·CheckWorldStep은 유지합니다. 4+0x100+0x200+0x400은 custom과 세 플래그를 선택합니다. setter는 정규화하지 않고 원래 Integer를 저장합니다.

길이가 0이 아닌 광선은 현재 로드한 _world.Map/World.Map만 읽습니다. CheckWorldStep는 WorldNum == _world.MapIndex와 유효한 Player.Pathfinder를 요구하며 다른 facet을 로드하거나 조회하지 않습니다. 지도·플레이어·pathfinder가 없거나 불가능한 단계면 0입니다. X/Y가 같으면 셀 루프를 건너뛰며 X/Y가 0..65535, WorldNum이 0..255, abs(Zfrom-Zto)<=20이면 지도 없이 또는 다른 지도 번호로도 1입니다. 기하·도달 가능성을 증명하지 않으며 서버 LOS 판단이 아닌 로컬 검사입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

길이가 0이 아닌 광선은 현재 로드한 _world.Map/World.Map만 읽습니다. CheckWorldStep는 WorldNum == _world.MapIndex와 유효한 Player.Pathfinder를 요구하며 다른 facet을 로드하거나 조회하지 않습니다. 지도·플레이어·pathfinder가 없거나 불가능한 단계면 0입니다. X/Y가 같으면 셀 루프를 건너뛰며 X/Y가 0..65535, WorldNum이 0..255, abs(Zfrom-Zto)<=20이면 지도 없이 또는 다른 지도 번호로도 1입니다. 기하·도달 가능성을 증명하지 않으며 서버 LOS 판단이 아닌 로컬 검사입니다.

CheckLosCell는 셀의 로드된 Land/Static/Multi/Item을 검사합니다. Impassable Land는 abs(rayZ-land.Z)<=20이면 차단합니다. Static/Multi/Item 플래그는 tile.Z-2 .. tile.Z+max(1,Height)+2에서 적용하며 custom에서 허용한 Window는 Wall/Impassable/NoShoot 검사 전에 건너뜁니다. X/Y는 Bresenham으로 최대 4096단계이며 Z는 CheckWorldStep 표면 결과를 따르고 Zto로 선형 보간하지 않습니다. 최종 높이 허용차는 20입니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CheckWorldStep`.

#### 4. CheckLosCell

낮은 바이트(value & 0xFF)가 알고리즘 1..4를 선택하고 다른 값은 CheckLosCell에서 3을 사용합니다. 1/2는 Wall·Impassable, 3은 NoShoot도 차단합니다. 4는 0x200일 때만 NoShoot를 켜고 0x400일 때만 Window 장애물을 건너뜁니다. 0x100은 모든 알고리즘에서 대각선 각 단계의 양옆 셀도 검사합니다. value=0은 추가 CheckLosCell·대각선 검사를 끄지만 BadLocations·CheckWorldStep은 유지합니다. 4+0x100+0x200+0x400은 custom과 세 플래그를 선택합니다. setter는 정규화하지 않고 원래 Integer를 저장합니다.

CheckLosCell는 셀의 로드된 Land/Static/Multi/Item을 검사합니다. Impassable Land는 abs(rayZ-land.Z)<=20이면 차단합니다. Static/Multi/Item 플래그는 tile.Z-2 .. tile.Z+max(1,Height)+2에서 적용하며 custom에서 허용한 Window는 Wall/Impassable/NoShoot 검사 전에 건너뜁니다. X/Y는 Bresenham으로 최대 4096단계이며 Z는 CheckWorldStep 표면 결과를 따르고 Zto로 선형 보간하지 않습니다. 최종 높이 허용차는 20입니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CheckLosCell`.

설정은 runtime에 속합니다. 서버 가시성을 보장하지 않으며 장애물을 통과하는 방법도 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 매개변수 마스크 LOS runtime를 읽거나 저장합니다.
#
# Integer - 녹화 가능 후 state.LosOptions. 이것은 Boolean가 아닌 매개변수 코드/마스크입니다.
# 가시성 확인 결과.

Sub Main()
    # 로컬 매개변수 마스크 LOS runtime를 읽거나 저장합니다.

    # 로컬 매개변수 마스크 LOS runtime를 읽거나 저장합니다.
    UO.Print(UO.LOSOptions())
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 매개변수 마스크 LOS runtime를 읽거나 저장합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 매개변수 마스크 LOS runtime를 읽거나 저장합니다.
#
# Integer - 녹화 가능 후 state.LosOptions. 이것은 Boolean가 아닌 매개변수 코드/마스크입니다.
# 가시성 확인 결과.

Sub Main()
    # ExecuteClientApiCompatibility는 인수가 주어지면 state.LosOptions를 할당하고 반환합니다.
    # 이것은 같은 분야입니다. 호출은 CheckLOS를 실행하지 않으며 벽을 확인하지 않습니다.

    # ExecuteClientApiCompatibility는 인수가 주어지면 state.LosOptions를 할당하고 동일한 필드를 반환합니다. 호출은 CheckLOS를 실행하지 않으며 벽을 확인하지 않습니다.
    Dim before = UO.LOSOptions()
    UO.Print(UO.LOSOptions(0))
    UO.LOSOptions(before)
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteClientApiCompatibility는 인수가 주어지면 state.LosOptions를 할당하고 동일한 필드를 반환합니다. 호출은 CheckLOS를 실행하지 않으며 벽을 확인하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 매개변수 마스크 LOS runtime를 읽거나 저장합니다.
#
# Integer - 녹화 가능 후 state.LosOptions. 이것은 Boolean가 아닌 매개변수 코드/마스크입니다.
# 가시성 확인 결과.

Sub Main()
    # 설정은 runtime에 속합니다. 서버 가시성을 보장하지 않으며 방법이 아닙니다.
    # 장애물을 통해 이동합니다.

    # 설정은 runtime에 속합니다. 서버 가시성을 보장하지 않으며 장애물을 통과하는 방법도 아닙니다.
    Dim original = UO.LOSOptions()
    UO.LOSOptions(original)
    UO.Print(UO.LOSOptions() = original)
End Sub
```

**매개변수 및 실행 설명:**

- 설정은 runtime에 속합니다. 서버 가시성을 보장하지 않으며 장애물을 통과하는 방법도 아닙니다.

---

[ru](API-UO-LOSOptions) · [en](API-UO-LOSOptions-en) · [uk](API-UO-LOSOptions-uk) · [de](API-UO-LOSOptions-de) · [fr](API-UO-LOSOptions-fr) · [it](API-UO-LOSOptions-it) · [es](API-UO-LOSOptions-es) · [zh-tw](API-UO-LOSOptions-zh-tw) · [ja](API-UO-LOSOptions-ja) · [ko](API-UO-LOSOptions-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
