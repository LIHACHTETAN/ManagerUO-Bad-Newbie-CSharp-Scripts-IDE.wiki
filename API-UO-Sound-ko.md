# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트 리소스에서 ID로 사운드를 재생합니다.

## 정확한 구문

```text
UO.Sound(soundId:Any) -> Unit
```

## 매개변수

- `soundId` — Integer ID 음원 UO; WAV 경로도 아니고 duration 경로도 아닙니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 bridge.PlaySound를 호출하며, 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.
- audio를 사용하여 열린 그래픽 창이 필요합니다. GUI 누락 오류로 인해 통화가 종료될 수 있습니다. 이 Unit 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav를 사용하세요.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

클라이언트 리소스에서 ID로 사운드를 재생합니다.

ExecuteLegacyManualAlias는 bridge.PlaySound를 호출하며, 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias는 bridge.PlaySound를 호출하며, 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.

audio를 사용하여 열린 그래픽 창이 필요합니다. GUI 누락 오류로 인해 통화가 종료될 수 있습니다. 이 Unit 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav를 사용하세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `PlaySound`.

#### 3. RequireGameView

audio를 사용하여 열린 그래픽 창이 필요합니다. GUI 누락 오류로 인해 통화가 종료될 수 있습니다. 이 Unit 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav를 사용하세요.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequireGameView`.

audio를 사용하여 열린 그래픽 창이 필요합니다. GUI 누락 오류로 인해 통화가 종료될 수 있습니다. 이 Unit 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav를 사용하세요.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 클라이언트 리소스에서 ID로 사운드를 재생합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 클라이언트 리소스에서 ID로 사운드를 재생합니다.

    # 클라이언트 리소스에서 ID로 사운드를 재생합니다.
    UO.Sound(0x0040)
End Sub
```

**매개변수 및 실행 설명:**

- 클라이언트 리소스에서 ID로 사운드를 재생합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 클라이언트 리소스에서 ID로 사운드를 재생합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 bridge.PlaySound를 호출합니다. 여기서
    # RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.

    # ExecuteLegacyManualAlias는 bridge.PlaySound를 호출하며, 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 bridge.PlaySound를 호출하며, 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 클라이언트 리소스에서 ID로 사운드를 재생합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # audio를 사용하여 열린 그래픽 창이 필요합니다. GUI 누락 오류로 인해 통화가 종료될 수 있습니다.
    # 이 Unit 명령은 재생 결과를 반환하지 않습니다. 로컬 파일 사용의 경우
    # PlayWav.

    # audio를 사용하여 열린 그래픽 창이 필요합니다. GUI 누락 오류로 인해 통화가 종료될 수 있습니다. 이 Unit 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav를 사용하세요.
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**매개변수 및 실행 설명:**

- audio를 사용하여 열린 그래픽 창이 필요합니다. GUI 누락 오류로 인해 통화가 종료될 수 있습니다. 이 Unit 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav를 사용하세요.

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
