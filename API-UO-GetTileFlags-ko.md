# UO.GetTileFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

tiledata 항목에서 graphic 속성 비트마스크를 읽습니다.

## 정확한 구문

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```

## 매개변수

- `group` — 0 - 랜드 테이블(land); 1 - 정적 graphic 테이블입니다. 구현에서는 0이 아닌 group를 두 번째 테이블로 간주합니다. 0 또는 1를 사용하세요.
- `tileId` — Graphic/type는 tiledata에 기록되며 일반적으로 정수 0…65535입니다. 이것은 객체의 serial나 셀 내부의 정적 인덱스가 아닙니다.

## 반환값

Integer — tiledata 플래그의 하위 32 비트입니다. 최상위 비트 세트는 음수 부호를 나타냅니다. 0는 이러한 플래그가 없거나 잘못된 tileId를 의미합니다. 이는 Boolean가 아닌 오류의 독립적인 신호가 아닙니다. 여러 속성을 동시에 설정할 수 있습니다.

## 동작

- 이 명령은 graphic 참조 항목을 읽습니다. 세계 좌표는 필요하지 않습니다. group=0 및 group=1 tileId가 동일하더라도 다른 테이블을 선택합니다.
- 속성은 특정 항목의 현재 상태가 아닌 graphic 데이터에서 읽혀집니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetTileFlags

tiledata 항목에서 graphic 속성 비트마스크를 읽습니다. 이 단계에서는 `GetTileFlags`가 호출됩니다. 이 명령은 graphic 참조 항목을 읽습니다. 세계 좌표는 필요하지 않습니다. group=0 및 group=1 tileId가 동일하더라도 다른 테이블을 선택합니다. 속성은 특정 항목의 현재 상태가 아닌 graphic 데이터에서 읽혀집니다.

```csharp
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)
            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetTileFlags`.

#### 2. GetTileFlags

`GetTileFlags` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetTileFlags`.

외부 명령의 결과: Integer - 플래그 tiledata의 하위 32 비트. 최상위 비트 세트는 음수 부호를 나타냅니다. 0는 이러한 플래그가 없거나 잘못된 tileId를 의미합니다. 이는 Boolean가 아닌 오류의 독립적인 신호가 아닙니다. 여러 속성을 동시에 설정할 수 있습니다.


## 예제

### 유명한 static graphic의 속성을 읽어보세요

```vb
# 유명한 static graphic의 속성을 읽어보세요
#
# tiledata 항목에서 graphic 속성 비트마스크를 읽습니다.
#
# Integer — tiledata 플래그의 하위 32 비트입니다. 최상위 비트 세트는 음수 부호를 나타냅니다. 0는 이러한 플래그가 없거나 잘못된 tileId를
# 의미합니다. 이는 Boolean가 아닌 오류의 독립적인 신호가 아닙니다. 여러 속성을 동시에 설정할 수 있습니다.

SUB Main()
    # group=1는 static tiledata를 선택합니다. tileId=0x0CCA - graphic 트리.
    # value에는 반품 섹션에 설명된 결과가 포함되어 있습니다. 그 의미는 serial와 일치하지 않습니다.

    # group=1는 static tiledata를 선택합니다. tileId=0x0CCA - graphic 트리.
    VAR value = UO.GetTileFlags(1, 0x0CCA)
    IF contains(value, 0x40) THEN
        UO.Print('Impassable flag is set')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- group=1는 static tiledata를 선택합니다. tileId=0x0CCA - graphic 트리.
- value에는 반품 섹션에 설명된 결과가 포함되어 있습니다. 그 의미는 serial와 일치하지 않습니다.

### 발견된 항목의 graphic 속성을 읽습니다.

```vb
# 발견된 항목의 graphic 속성을 읽습니다.
#
# tiledata 항목에서 graphic 속성 비트마스크를 읽습니다.
#
# Integer — tiledata 플래그의 하위 32 비트입니다. 최상위 비트 세트는 음수 부호를 나타냅니다. 0는 이러한 플래그가 없거나 잘못된 tileId를
# 의미합니다. 이는 Boolean가 아닌 오류의 독립적인 신호가 아닙니다. 여러 속성을 동시에 설정할 수 있습니다.

SUB Main()
    # FindType는 serial를 반환합니다. GetType는 이를 숫자 graphic로 바꿉니다.
    # group=1는 아이템에 사용됩니다. tileId에서는 item가 아닌 graphic가 전송됩니다.

    # FindType는 serial를 반환합니다. GetType는 이를 숫자 graphic로 바꿉니다.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileFlags(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- FindType는 serial를 반환합니다. GetType는 이를 숫자 graphic로 바꿉니다.
- group=1는 아이템에 사용됩니다. tileId에서는 item가 아닌 graphic가 전송됩니다.

### 캐릭터 아래에 있는 토지의 속성을 읽어보세요.

```vb
# 캐릭터 아래에 있는 토지의 속성을 읽어보세요.
#
# tiledata 항목에서 graphic 속성 비트마스크를 읽습니다.
#
# Integer — tiledata 플래그의 하위 32 비트입니다. 최상위 비트 세트는 음수 부호를 나타냅니다. 0는 이러한 플래그가 없거나 잘못된 tileId를
# 의미합니다. 이는 Boolean가 아닌 오류의 독립적인 신호가 아닙니다. 여러 속성을 동시에 설정할 수 있습니다.

SUB Main()
    # 처음 두 인수 GetLandscapeTile는 현재 세계 X/Y입니다. 세 번째는 현재 지도입니다.
    # land[0]에는 graphic 대지가 포함되어 있습니다. group=0는 land tiledata를 선택합니다. GetTileLayer/GetTileHeight의 경우
    # 지면은 0를 제공합니다.

    # 처음 두 인수 GetLandscapeTile는 현재 세계 X/Y입니다. 세 번째는 현재 지도입니다.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileFlags(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 처음 두 인수 GetLandscapeTile는 현재 세계 X/Y입니다. 세 번째는 현재 지도입니다.
- land[0]에는 graphic 대지가 포함되어 있습니다. group=0는 land tiledata를 선택합니다. GetTileLayer/GetTileHeight의 경우 지면은 0를 제공합니다.

---

[ru](API-UO-GetTileFlags) · [en](API-UO-GetTileFlags-en) · [uk](API-UO-GetTileFlags-uk) · [de](API-UO-GetTileFlags-de) · [fr](API-UO-GetTileFlags-fr) · [it](API-UO-GetTileFlags-it) · [es](API-UO-GetTileFlags-es) · [zh-tw](API-UO-GetTileFlags-zh-tw) · [ja](API-UO-GetTileFlags-ja) · [ko](API-UO-GetTileFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
