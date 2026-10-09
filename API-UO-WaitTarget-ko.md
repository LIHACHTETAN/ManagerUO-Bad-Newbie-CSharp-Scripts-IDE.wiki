# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

다음 target 요청의 대기열에 serial를 배치하거나 필터를 사용하여 대상을 선택합니다.

## 정확한 구문

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## 매개변수

- `target` — 긍정적으로 확인된 serial/별칭은 직접 설정되며 다른 매개변수는 무시됩니다. 0 또는 -1는 검색을 가능하게 합니다. 또 다른 숫자 sentinel는 다음 목표를 취소합니다.
- `type` — 선택적인 graphic/type 또는 유형 마스크; 제한 없이 -1. 명명된 유형은 ResolveType/ParseTypeMask에서 허용됩니다.
- `color` — 옵션 hue: 제한 없이 -1 또는 0xFFFF.
- `distance` — 선택적으로 셀 내 최대 거리. 기본 GetFindDistance. ResolveCompactDistance를 구문 분석하면 검색 설정에 따라 특수한 값이 허용됩니다.
- `notoriety` — 선택적 번호/마스크 notoriety. 비어 있지 않은 마스크는 후보를 Mobile로 제한합니다. 이것이 없으면 mobiles 및 world items가 고려됩니다.
- `nearest` — 선택 사항 Boolean, 기본값 TRUE: 거리를 기준으로 정렬한 다음 serial를 기준으로 정렬합니다.
- `maxZ` — 옵션 최대 abs(Z-selfZ), 기본 GetFindVertical.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 검색 시 self, serial=0, 일반 ignore list 및 선택된 type 필터는 제외됩니다. 중복이 제거됩니다. 직접 양성 serial는 이러한 필터를 통과하지 못합니다.
- 검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 sentinel - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject를 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, target를 열지도 않으며, 서버가 아이템을 처리할 때까지 기다리지도 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. CompactWaitTarget

다음 target 요청의 대기열에 serial를 배치하거나 필터를 사용하여 대상을 선택합니다.

검색 시 self, serial=0, 일반 ignore list 및 선택된 type 필터는 제외됩니다. 중복이 제거됩니다. 직접 양성 serial는 이러한 필터를 통과하지 못합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

검색 시 self, serial=0, 일반 ignore list 및 선택된 type 필터는 제외됩니다. 중복이 제거됩니다. 직접 양성 serial는 이러한 필터를 통과하지 못합니다.

검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 sentinel - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject를 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, target를 열지도 않으며, 서버가 아이템을 처리할 때까지 기다리지도 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 sentinel - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject를 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, target를 열지도 않으며, 서버가 아이템을 처리할 때까지 기다리지도 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObject`.

검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 sentinel - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject를 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, target를 열지도 않으며, 서버가 아이템을 처리할 때까지 기다리지도 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 다음 target 요청의 대기열에 serial를 배치하거나 필터를 사용하여 대상을 선택합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 다음 target 요청의 대기열에 serial를 배치하거나 필터를 사용하여 대상을 선택합니다.

    # 다음 target 요청의 대기열에 serial를 배치하거나 필터를 사용하여 대상을 선택합니다.
    UO.WaitTarget("self")
End Sub
```

**매개변수 및 실행 설명:**

- 다음 target 요청의 대기열에 serial를 배치하거나 필터를 사용하여 대상을 선택합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 다음 target 요청의 대기열에 serial를 배치하거나 필터를 사용하여 대상을 선택합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 검색 시 self, serial=0, 일반 ignore list 및 선택된 type 필터는 제외됩니다.
    # 중복이 제거됩니다. 직접 양성 serial는 이러한 필터를 통과하지 못합니다.

    # 검색 시 self, serial=0, 일반 ignore list 및 선택된 type 필터는 제외됩니다. 중복이 제거됩니다. 직접 양성 serial는 이러한 필터를 통과하지 못합니다.
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**매개변수 및 실행 설명:**

- 검색 시 self, serial=0, 일반 ignore list 및 선택된 type 필터는 제외됩니다. 중복이 제거됩니다. 직접 양성 serial는 이러한 필터를 통과하지 못합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 다음 target 요청의 대기열에 serial를 배치하거나 필터를 사용하여 대상을 선택합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 sentinel - 메시지 및
    # CancelNextTarget. 성공적인 선택은 WaitTargetObject를 호출하고 TicksTarget를 업데이트합니다. 자신
    # WaitTarget는 아이템을 사용하지 않고, target를 열지 않으며, 서버가 아이템을 처리할 때까지 기다리지 않습니다.

    # 검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 sentinel - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject를 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, target를 열지도 않으며, 서버가 아이템을 처리할 때까지 기다리지도 않습니다.
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**매개변수 및 실행 설명:**

- 검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 sentinel - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject를 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, target를 열지도 않으며, 서버가 아이템을 처리할 때까지 기다리지도 않습니다.

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
