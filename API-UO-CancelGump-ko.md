# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

호환 가능한 확인자 CloseSimpleGump를 통해 선택한 서버 gump를 닫습니다.

## 정확한 구문

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## 매개변수

- `gumpId` — 선택적 Integer/숫자 값. 확인자는 먼저 일치하는 server/local serial를 찾은 다음 서버 gump의 인덱스를 찾습니다. 인수가 없으면 -1가 전달되고 마지막 gump가 선택됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- gumpId라는 인수는 ID만 검색한다고 보장하지 않습니다. 서버 gump의 CloseGumpUnsafe는 버튼 0를 보낸 다음 로컬 창을 삭제합니다. gump를 찾을 수 없으면 아무런 조치도 없습니다. 이는 CancelMenu가 아니며 보류 중인 WaitGump를 지우는 것도 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

호환되는 CloseSimpleGump 확인자를 통해 선택한 서버 gump를 닫습니다. 이 단계에서는 `CloseSimpleGump`가 호출됩니다. gumpId라는 인수는 ID만 검색한다고 보장하지 않습니다. 서버 gump의 CloseGumpUnsafe는 버튼 0를 보낸 다음 로컬 창을 삭제합니다. gump를 찾을 수 없으면 아무런 조치도 취하지 않습니다. 이는 CancelMenu가 아니며 보류 중인 WaitGump를 지우는 것도 아닙니다.

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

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

#### 3. ResolveGumpUnsafe

`ResolveGumpUnsafe` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private Gump ResolveGumpUnsafe(int gumpId)
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (gumpId == -1)
            {
                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();
            }
            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)
                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

`CloseGumpUnsafe` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
            {
                gump.Dispose();
                if (ReferenceEquals(_selectedServerGump, gump))
                    _selectedServerGump = null;
            }
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CloseGumpUnsafe`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 마지막 gump 닫기

```vb
# 마지막 gump 닫기
#
# 호환 가능한 확인자 CloseSimpleGump를 통해 선택한 서버 gump를 닫습니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 인수가 없는 양식은 사용 가능한 마지막 서버 gump를 선택합니다.

    # 인수가 없는 양식은 사용 가능한 마지막 서버 gump를 선택합니다.
    UO.CancelGump()
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없는 양식은 사용 가능한 마지막 서버 gump를 선택합니다.

### 알려진 ID로 gump를 닫습니다.

```vb
# 알려진 ID로 gump를 닫습니다.
#
# 호환 가능한 확인자 CloseSimpleGump를 통해 선택한 서버 gump를 닫습니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 첫 번째 gump의 실제 ID가 사용됩니다. 목록은 통화 간에 변경될 수 있습니다.

    # 첫 번째 gump의 실제 ID가 사용됩니다. 목록은 통화 간에 변경될 수 있습니다.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 gump의 실제 ID가 사용됩니다. 목록은 통화 간에 변경될 수 있습니다.

### 명시적 마지막 인덱스

```vb
# 명시적 마지막 인덱스
#
# 호환 가능한 확인자 CloseSimpleGump를 통해 선택한 서버 gump를 닫습니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # -1 값은 리졸버의 마지막 gump를 명시적으로 선택합니다.

    # -1 값은 리졸버의 마지막 gump를 명시적으로 선택합니다.
    UO.CancelGump(-1)
END SUB
```

**매개변수 및 실행 설명:**

- -1 값은 리졸버의 마지막 gump를 명시적으로 선택합니다.

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
