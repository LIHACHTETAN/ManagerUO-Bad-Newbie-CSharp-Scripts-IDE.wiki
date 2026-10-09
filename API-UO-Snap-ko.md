# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트 그래픽 창의 스냅샷을 저장합니다.

## 정확한 구문

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## 매개변수

- `name` — 선택적 파일 이름입니다. .jpg/.jpeg는 JPEG, 기타/없음 – PNG를 선택합니다. 이름의 디렉토리가 제거됩니다. 기본 이름만 사용됩니다.
- `file` — 선택적 파일 이름입니다. .jpg/.jpeg는 JPEG, 기타/없음 – PNG를 선택합니다. 이름의 디렉토리가 제거됩니다. 기본 이름만 사용됩니다.
- `quality` — 옵션 Integer, 기본 100, 1..100로 제한됩니다. JPEG에 영향을 미칩니다. PNG는 lossy quality를 사용하지 않습니다.
- `includeUI` — 선택 사항 Boolean, 기본값 TRUE. FALSE는 UI 없이 세계/조명을 그립니다.

## 반환값

Integer Boolean: 1 - 이미지 파일이 저장됨, 0 - 캡처/쓰기 오류. 그래픽 창이 없으면 RequireGameView가 TakeScreenshot보다 먼저 오류를 발생시킵니다.

## 동작

- TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 쓰고, 잘못된 이름 문자를 지우고, 비어 있으면 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3를 추가합니다. 임의의 절대 경로는 사용되지 않습니다.
- UI에서 backbuffer를 읽습니다. UI가 없으면 RenderTarget2D가 생성되고 세상이 렌더링됩니다. JPEG는 일시적으로 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 복구로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 제공됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Snap

클라이언트 그래픽 창의 스냅샷을 저장합니다.

TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 쓰고, 잘못된 이름 문자를 지우고, 비어 있으면 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3를 추가합니다. 임의의 절대 경로는 사용되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Snap`.

#### 2. Snap

TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 쓰고, 잘못된 이름 문자를 지우고, 비어 있으면 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3를 추가합니다. 임의의 절대 경로는 사용되지 않습니다.

UI에서 backbuffer를 읽습니다. UI가 없으면 RenderTarget2D가 생성되고 세상이 렌더링됩니다. JPEG는 일시적으로 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 복구로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 제공됩니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Snap`.

#### 3. TakeScreenshot

UI에서 backbuffer를 읽습니다. UI가 없으면 RenderTarget2D가 생성되고 세상이 렌더링됩니다. JPEG는 일시적으로 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 복구로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 제공됩니다.

Integer Boolean: 1 - 이미지 파일이 저장됨, 0 - 캡처/쓰기 오류. 그래픽 창이 없으면 RequireGameView가 TakeScreenshot보다 먼저 오류를 발생시킵니다.

프로젝트 소스: `src/ClassicUO.Client/GameController.cs`; 기능 `TakeScreenshot`.

UI에서 backbuffer를 읽습니다. UI가 없으면 RenderTarget2D가 생성되고 세상이 렌더링됩니다. JPEG는 일시적으로 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 복구로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 제공됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 클라이언트 그래픽 창의 스냅샷을 저장합니다.
#
# Integer Boolean: 1 - 이미지 파일이 저장됨, 0 - 캡처/쓰기 오류. 그래픽 창 없음
# RequireGameView는 TakeScreenshot 이전에 오류를 발생시킵니다.

Sub Main()
    # 클라이언트 그래픽 창의 스냅샷을 저장합니다.

    # 클라이언트 그래픽 창의 스냅샷을 저장합니다.
    UO.Print(UO.Snap())
End Sub
```

**매개변수 및 실행 설명:**

- 클라이언트 그래픽 창의 스냅샷을 저장합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 클라이언트 그래픽 창의 스냅샷을 저장합니다.
#
# Integer Boolean: 1 - 이미지 파일이 저장됨, 0 - 캡처/쓰기 오류. 그래픽 창 없음
# RequireGameView는 TakeScreenshot 이전에 오류를 발생시킵니다.

Sub Main()
    # TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 쓰고 잘못된 문자를 지웁니다.
    # 이름, 비어 있으면 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있으면 _2/_3를 추가합니다.
    # 임의의 절대 경로는 사용되지 않습니다.

    # TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 쓰고, 잘못된 이름 문자를 지우고, 비어 있으면 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3를 추가합니다. 임의의 절대 경로는 사용되지 않습니다.
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**매개변수 및 실행 설명:**

- TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 쓰고, 잘못된 이름 문자를 지우고, 비어 있으면 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3를 추가합니다. 임의의 절대 경로는 사용되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 클라이언트 그래픽 창의 스냅샷을 저장합니다.
#
# Integer Boolean: 1 - 이미지 파일이 저장됨, 0 - 캡처/쓰기 오류. 그래픽 창 없음
# RequireGameView는 TakeScreenshot 이전에 오류를 발생시킵니다.

Sub Main()
    # UI에서 backbuffer를 읽습니다. UI가 없으면 RenderTarget2D가 생성되고 세상이 렌더링됩니다. JPEG가 일시적으로 설정됩니다.
    # 복원 기능이 있는 FNA_GRAPHICS_JPEG_SAVE_QUALITY; PNG SaveAsPng. TakeScreenshot 내부 오류
    # 기록하고 0를 제공하십시오.

    # UI에서 backbuffer를 읽습니다. UI가 없으면 RenderTarget2D가 생성되고 세상이 렌더링됩니다. JPEG는 일시적으로 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 복구로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 제공됩니다.
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**매개변수 및 실행 설명:**

- UI에서 backbuffer를 읽습니다. UI가 없으면 RenderTarget2D가 생성되고 세상이 렌더링됩니다. JPEG는 일시적으로 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 복구로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 제공됩니다.

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
