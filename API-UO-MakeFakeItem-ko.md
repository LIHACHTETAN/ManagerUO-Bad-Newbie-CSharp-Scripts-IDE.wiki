# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 클라이언트 항목만 생성하거나 수정합니다.

## 정확한 구문

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## 매개변수

- `type` — 필수 graphic 1..65535; ResolveType를 통한 이름 없는 type: 이 legacy 분기는 Arg/Integer를 사용합니다.
- `serial` — 옵션 항목 serial. 0(기본값)는 0x7FFEFFFF 주변의 로컬 범위에서 사용 가능한 ID를 할당합니다. 명시적인 item serial는 이미 로드된 항목을 일치시키고 해당 로컬 모델을 변경할 수 있습니다.
- `count` — 선택 수량, 기본 1. 양수가 아닌 것은 1가 됩니다. 최대 65535.
- `color` — 옵션 hue, 기본 0; 0..65535로 제한됩니다.
- `x` — 선택적 세계 좌표, 기본값 self; 부정적인 것들은 self를 사용한 다음 0..65535로 제한됩니다. Z는 항상 현재 Player.Z입니다.
- `y` — 선택적 세계 좌표, 기본값 self; 부정적인 것들은 self를 사용한 다음 0..65535로 제한됩니다. Z는 항상 현재 Player.Z입니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- CreateFakeItem에는 Player 및 유효한 graphic/item serial가 필요합니다. GetOrCreateItem는 로컬 모델을 반환합니다. 컨테이너에 있으면 연결을 삭제합니다. ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true를 할당합니다. IsDamageable=false 및 IsMulti=false.
- Legacy 명령은 반환된 serial를 삭제합니다. 0가 오류 메시지를 표시하는 경우. 서버는 아이템을 생성하지 않습니다. 액션은 실제 아이템, 전리품 또는 양도 권한을 제공하지 않습니다. 예를 들어 serial=0를 그대로 둡니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

로컬 클라이언트 항목만 생성하거나 수정합니다.

CreateFakeItem에는 Player 및 유효한 graphic/item serial가 필요합니다. GetOrCreateItem는 로컬 모델을 반환합니다. 컨테이너에 있으면 연결을 삭제합니다. ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true를 할당합니다. IsDamageable=false 및 IsMulti=false.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem에는 Player 및 유효한 graphic/item serial가 필요합니다. GetOrCreateItem는 로컬 모델을 반환합니다. 컨테이너에 있으면 연결을 삭제합니다. ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true를 할당합니다. IsDamageable=false 및 IsMulti=false.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CreateFakeItem`.

Legacy 명령은 반환된 serial를 삭제합니다. 0가 오류 메시지를 표시하는 경우. 서버는 아이템을 생성하지 않습니다. 액션은 실제 아이템, 전리품 또는 양도 권한을 제공하지 않습니다. 예를 들어 serial=0를 그대로 둡니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 클라이언트 항목만 생성하거나 수정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 로컬 클라이언트 항목만 생성하거나 수정합니다.

    # 로컬 클라이언트 항목만 생성하거나 수정합니다.
    UO.MakeFakeItem(0x0E21)
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 클라이언트 항목만 생성하거나 수정합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 클라이언트 항목만 생성하거나 수정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # CreateFakeItem에는 Player 및 유효한 graphic/item serial가 필요합니다. GetOrCreateItem 반환
    # 지역 모델; 컨테이너에 있으면 연결을 삭제합니다. ground container 0xFFFFFFFF를 할당하고,
    # graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false 및
    # IsMulti=false.

    # CreateFakeItem에는 Player 및 유효한 graphic/item serial가 필요합니다. GetOrCreateItem는 로컬 모델을 반환합니다. 컨테이너에 있으면 연결을 삭제합니다. ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true를 할당합니다. IsDamageable=false 및 IsMulti=false.
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**매개변수 및 실행 설명:**

- CreateFakeItem에는 Player 및 유효한 graphic/item serial가 필요합니다. GetOrCreateItem는 로컬 모델을 반환합니다. 컨테이너에 있으면 연결을 삭제합니다. ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true를 할당합니다. IsDamageable=false 및 IsMulti=false.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 클라이언트 항목만 생성하거나 수정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Legacy 명령은 반환된 serial를 삭제합니다. 0가 오류 메시지를 표시하는 경우. 서버
    # 아이템이 생성되지 않음: 해당 작업이 실제 아이템, 전리품 또는 휴대 권한을 제공하지 않습니다. 에 대한
    # 예를 들어 serial=0를 그대로 둡니다.

    # Legacy 명령은 반환된 serial를 삭제합니다. 0가 오류 메시지를 표시하는 경우. 서버는 아이템을 생성하지 않습니다. 액션은 실제 아이템, 전리품 또는 양도 권한을 제공하지 않습니다. 예를 들어 serial=0를 그대로 둡니다.
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**매개변수 및 실행 설명:**

- Legacy 명령은 반환된 serial를 삭제합니다. 0가 오류 메시지를 표시하는 경우. 서버는 아이템을 생성하지 않습니다. 액션은 실제 아이템, 전리품 또는 양도 권한을 제공하지 않습니다. 예를 들어 serial=0를 그대로 둡니다.

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
