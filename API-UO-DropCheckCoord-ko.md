# UO.DropCheckCoord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

아이템을 땅에 떨어뜨릴 때 좌표 범위 확인을 읽거나 변경합니다.

## 정확한 구문

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```

## 매개변수

- `value` — 선택 값: 0는 비활성화되고, 0이 아닌 Integer는 활성화됩니다. 인수가 없으면 상태는 읽기만 됩니다.

## 반환값

Integer 0/1 - 가능한 녹음 후 현재 상태; 두 형식 모두 숫자를 반환합니다.

## 동작

- MoveItemChecked는 그라운드에 할당되고 플래그가 켜지면 캐릭터에서 2 셀보다 Chebyshev 거리 X/Y를 거부합니다. 확인은 좌표를 변경하지 않으며 서버 전송 권한을 확인하지 않습니다. 컨테이너 할당은 이 플래그로 제한되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

아이템을 땅에 떨어뜨릴 때 좌표 범위 확인을 읽거나 변경합니다. `DropCheckCoord`의 상태를 읽거나 변경합니다. MoveItemChecked는 그라운드에 할당되고 플래그가 켜지면 캐릭터에서 2 셀보다 Chebyshev 거리 X/Y를 거부합니다. 확인은 좌표를 변경하지 않으며 서버 전송 권한을 확인하지 않습니다. 컨테이너 할당은 이 플래그로 제한되지 않습니다.

```csharp
case "dropcheckcoord":
                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.DropCheckCoord);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

외부 명령의 결과: Integer 0/1 - 가능한 기록 후 현재 상태; 두 형식 모두 숫자를 반환합니다.


## 예제

### 플래그 읽기

```vb
# 플래그 읽기
#
# 아이템을 땅에 떨어뜨릴 때 좌표 범위 확인을 읽거나 변경합니다.
#
# Integer 0/1 - 가능한 녹음 후 현재 상태; 두 형식 모두 숫자를 반환합니다.

SUB Main()
    # 읽기는 현재 표준화된 설정을 반환합니다.

    # 읽기는 현재 표준화된 설정을 반환합니다.
    VAR enabled = UO.DropCheckCoord()
    UO.Print(STR(enabled))
END SUB
```

**매개변수 및 실행 설명:**

- 읽기는 현재 표준화된 설정을 반환합니다.

### 범위 보호 활성화

```vb
# 범위 보호 활성화
#
# 아이템을 땅에 떨어뜨릴 때 좌표 범위 확인을 읽거나 변경합니다.
#
# Integer 0/1 - 가능한 녹음 후 현재 상태; 두 형식 모두 숫자를 반환합니다.

SUB Main()
    # MoveItemChecked를 통한 지상 이동은 이제 두 개의 사각형으로 제한됩니다.

    # MoveItemChecked를 통한 지상 이동은 이제 두 개의 사각형으로 제한됩니다.
    VAR enabled = UO.DropCheckCoord(1)
    UO.Print(STR(enabled))
END SUB
```

**매개변수 및 실행 설명:**

- MoveItemChecked를 통한 지상 이동은 이제 두 개의 사각형으로 제한됩니다.

### 설정 복원

```vb
# 설정 복원
#
# 아이템을 땅에 떨어뜨릴 때 좌표 범위 확인을 읽거나 변경합니다.
#
# Integer 0/1 - 가능한 녹음 후 현재 상태; 두 형식 모두 숫자를 반환합니다.

SUB Main()
    # 원래 값은 명시적으로 저장되고 복원됩니다.

    # 원래 값은 명시적으로 저장되고 복원됩니다.
    VAR old = UO.DropCheckCoord()
    VAR temporary = UO.DropCheckCoord(0)
    VAR restored = UO.DropCheckCoord(old)
END SUB
```

**매개변수 및 실행 설명:**

- 원래 값은 명시적으로 저장되고 복원됩니다.

---

[ru](API-UO-DropCheckCoord) · [en](API-UO-DropCheckCoord-en) · [uk](API-UO-DropCheckCoord-uk) · [de](API-UO-DropCheckCoord-de) · [fr](API-UO-DropCheckCoord-fr) · [it](API-UO-DropCheckCoord-it) · [es](API-UO-DropCheckCoord-es) · [zh-tw](API-UO-DropCheckCoord-zh-tw) · [ja](API-UO-DropCheckCoord-ja) · [ko](API-UO-DropCheckCoord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
