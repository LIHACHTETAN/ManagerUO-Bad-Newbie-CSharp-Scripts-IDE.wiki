# UO.CloseSimpleGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

엄격한 인덱스에 의해 닫힐 수 있는 서버 검프를 로컬에서 닫습니다.

## 정확한 구문

```text
UO.CloseSimpleGump(GumpIndex:Any) -> Unit
```

## 매개변수

- `GumpIndex` — 필수 Integer는 0에서 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. 이것은 GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 진행하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

## 반환값

Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 Boolean의 확인으로 해석될 수 없습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 잘못된 인덱스와 NoClose는 아무것도 변경하지 않습니다. 이 명령은 버튼 응답을 서버로 보내지 않습니다. 이 답변에는 SendGumpSelect를 사용하십시오.
- 닫으면 목록과 인덱스가 수정됩니다. 일괄 종료하려면 마지막 인덱스부터 첫 번째 인덱스까지 목록을 순회하세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

엄격한 인덱스에 의해 닫힐 수 있는 서버 검프를 로컬에서 닫습니다. 이 단계에서는 `CloseSimpleGump`가 호출됩니다. 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다. 잘못된 인덱스와 NoClose는 아무것도 변경하지 않습니다. 이 명령은 버튼 응답을 서버로 보내지 않습니다. 이 답변에는 SendGumpSelect를 사용하세요. 닫으면 목록과 인덱스가 수정됩니다. 일괄 종료하려면 마지막 인덱스부터 첫 번째 인덱스까지 목록을 순회하세요.

```csharp
case "closesimplegump":
                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));
                    else bridge.CloseSimpleGump(Arg(0));
                    return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. CloseSimpleGump

`CloseSimpleGump` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CloseSimpleGump`.

외부 명령의 결과: Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 Boolean의 확인으로 해석될 수 없습니다.


## 예제

### 첫 번째 창 닫기

```vb
# 첫 번째 창 닫기
#
# 엄격한 인덱스에 의해 닫힐 수 있는 서버 검프를 로컬에서 닫습니다.
#
# Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 Boolean의 확인으로 해석될 수 없습니다.

SUB Main()
    # 0는 ID가 아닌 인덱스입니다. 창을 닫을 수 없으면 열린 상태로 유지됩니다.

    # 0는 ID가 아닌 인덱스입니다. 창을 닫을 수 없으면 열린 상태로 유지됩니다.
    UO.CloseSimpleGump(0)
END SUB
```

**매개변수 및 실행 설명:**

- 0는 ID가 아닌 인덱스입니다. 창을 닫을 수 없으면 열린 상태로 유지됩니다.

### 활성화된 창을 모두 닫습니다.

```vb
# 활성화된 창을 모두 닫습니다.
#
# 엄격한 인덱스에 의해 닫힐 수 있는 서버 검프를 로컬에서 닫습니다.
#
# Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 Boolean의 확인으로 해석될 수 없습니다.

SUB Main()
    # 역순회는 마감 후 지수 이동의 영향을 줄입니다. 새 창을 동시에 열 때 목록을 다시 확인하세요.

    # 역순회는 마감 후 지수 이동의 영향을 줄입니다. 새 창을 동시에 열 때 목록을 다시 확인하세요.
    VAR i = UO.GetGumpsCount() - 1
    WHILE i >= 0
        UO.CloseSimpleGump(i)
        i = i - 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- 역순회는 마감 후 지수 이동의 영향을 줄입니다. 새 창을 동시에 열 때 목록을 다시 확인하세요.

### 닫기 전에 정보를 저장하세요

```vb
# 닫기 전에 정보를 저장하세요
#
# 엄격한 인덱스에 의해 닫힐 수 있는 서버 검프를 로컬에서 닫습니다.
#
# Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 Boolean의 확인으로 해석될 수 없습니다.

SUB Main()
    # info[1] - GumpID를 저장했습니다. 작업은 아무것도 반환하지 않으므로 결과가 변수에 할당되지 않습니다.

    # info[1] - GumpID를 저장했습니다. 작업은 아무것도 반환하지 않으므로 결과가 변수에 할당되지 않습니다.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.CloseSimpleGump(0)
        UO.Print(Hex(info[1]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- info[1] - GumpID를 저장했습니다. 작업은 아무것도 반환하지 않으므로 결과가 변수에 할당되지 않습니다.

---

[ru](API-UO-CloseSimpleGump) · [en](API-UO-CloseSimpleGump-en) · [uk](API-UO-CloseSimpleGump-uk) · [de](API-UO-CloseSimpleGump-de) · [fr](API-UO-CloseSimpleGump-fr) · [it](API-UO-CloseSimpleGump-it) · [es](API-UO-CloseSimpleGump-es) · [zh-tw](API-UO-CloseSimpleGump-zh-tw) · [ja](API-UO-CloseSimpleGump-ja) · [ko](API-UO-CloseSimpleGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
