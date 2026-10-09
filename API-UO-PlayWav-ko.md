# UO.PlayWav

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 오디오 파일을 재생합니다.

## 정확한 구문

```text
UO.PlayWav(FileName:Any) -> Any
UO.PlayWav(file:String) -> Integer
```

## 매개변수

- `file` — 오디오 파일의 경로입니다. 절대 경로는 유지되고 상대 경로는 CUOEnviroment.ExecutablePath에서 확인됩니다. 확장자 자체는 확인되지 않습니다. 파일은 SoundEffect.FromStream를 읽습니다.
- `FileName` — 오디오 파일의 경로입니다. 절대 경로는 유지되고 상대 경로는 CUOEnviroment.ExecutablePath에서 확인됩니다. 확장자 자체는 확인되지 않습니다. 파일은 SoundEffect.FromStream를 읽습니다.

## 반환값

Integer Boolean: 1 - sound.Play() 허용됨, 0 - 파일 없음, 재생 실패 또는 오류가 발생했습니다. 이것이 재생의 끝이 아닙니다.

## 동작

- Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 제한된 목록 _sounds에 저장하고, 제한에 도달하면 오래된 사운드를 삭제/Dispose합니다.
- 파일/오류가 없으면 메시지가 표시되고 결과는 0입니다. 이 명령은 사운드가 끝날 때까지 기다리지 않으며 파일을 서버로 전송하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. PlayWav

로컬 오디오 파일을 재생합니다.

Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 제한된 목록 _sounds에 저장하고, 제한에 도달하면 오래된 사운드를 삭제/Dispose합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `PlayWav`.

#### 2. PlayWav

Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 제한된 목록 _sounds에 저장하고, 제한에 도달하면 오래된 사운드를 삭제/Dispose합니다.

Integer Boolean: 1 - sound.Play() 허용됨, 0 - 파일 없음, 재생 실패 또는 오류가 발생했습니다. 이것이 재생의 끝이 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `PlayWav`.

파일/오류가 없으면 메시지가 표시되고 결과는 0입니다. 이 명령은 사운드가 끝날 때까지 기다리지 않으며 파일을 서버로 전송하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 오디오 파일을 재생합니다.
#
# Integer Boolean: 1 - sound.Play() 허용됨, 0 - 파일 없음, 재생 실패 또는 포착됨
# 오류. 이것이 재생의 끝이 아닙니다.

Sub Main()
    # 로컬 오디오 파일을 재생합니다.

    # 로컬 오디오 파일을 재생합니다.
    UO.Print(UO.PlayWav("alert.wav"))
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 오디오 파일을 재생합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 오디오 파일을 재생합니다.
#
# Integer Boolean: 1 - sound.Play() 허용됨, 0 - 파일 없음, 재생 실패 또는 포착됨
# 오류. 이것이 재생의 끝이 아닙니다.

Sub Main()
    # Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 저장합니다.
    # 제한된 _sounds 목록 및 제한에 도달하면 이전 목록/Dispose를 삭제합니다.

    # Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 제한된 목록 _sounds에 저장하고, 제한에 도달하면 오래된 사운드를 삭제/Dispose합니다.
    UO.Print(UO.PlayWav("C:\UO Sounds\alert.wav"))
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 제한된 목록 _sounds에 저장하고, 제한에 도달하면 오래된 사운드를 삭제/Dispose합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 오디오 파일을 재생합니다.
#
# Integer Boolean: 1 - sound.Play() 허용됨, 0 - 파일 없음, 재생 실패 또는 포착됨
# 오류. 이것이 재생의 끝이 아닙니다.

Sub Main()
    # 파일/오류가 없으면 메시지가 표시되고 결과는 0입니다. 팀은 끝을 기다리지 않는다
    # 소리가 나고 파일을 서버로 전송하지 않습니다.

    # 파일/오류가 없으면 메시지가 표시되고 결과는 0입니다. 이 명령은 사운드가 끝날 때까지 기다리지 않으며 파일을 서버로 전송하지 않습니다.
    Dim accepted = UO.PlayWav("alert.wav")
    If accepted = 0 Then
        UO.Print("Audio file could not be played")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 파일/오류가 없으면 메시지가 표시되고 결과는 0입니다. 이 명령은 사운드가 끝날 때까지 기다리지 않으며 파일을 서버로 전송하지 않습니다.

---

[ru](API-UO-PlayWav) · [en](API-UO-PlayWav-en) · [uk](API-UO-PlayWav-uk) · [de](API-UO-PlayWav-de) · [fr](API-UO-PlayWav-fr) · [it](API-UO-PlayWav-it) · [es](API-UO-PlayWav-es) · [zh-tw](API-UO-PlayWav-zh-tw) · [ja](API-UO-PlayWav-ja) · [ko](API-UO-PlayWav-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
