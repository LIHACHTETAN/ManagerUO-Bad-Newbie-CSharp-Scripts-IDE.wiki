# UO.OpenIDE

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

그래픽 편집기 Basic IDE를 엽니다.

## 정확한 구문

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```

## 매개변수

- `filePath` — 선택적 경로. 공백/공백 - 파일을 선택하지 않고 편집기를 엽니다. 상대는 _manager.AutoloadPath에서 확인되고 절대는 유지됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.OpenIDE는 requested path를 준비한 다음 Invoke는 YokoScriptEditorGump.Open(_world,requested)를 호출합니다. 파일의 스크립트는 OpenIDE 명령으로 실행되지 않습니다.
- 편집기는 외부 응용 프로그램 Launch가 아닌 그래픽 창입니다. 파일 읽기/표시는 경로 및 편집기 논리의 존재 여부에 따라 달라집니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. OpenIDE

그래픽 편집기 Basic IDE를 엽니다.

Bridge.OpenIDE는 requested path를 준비한 다음 Invoke는 YokoScriptEditorGump.Open(_world,requested)를 호출합니다. 파일의 스크립트는 OpenIDE 명령으로 실행되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `OpenIDE`.

#### 2. OpenIDE

Bridge.OpenIDE는 requested path를 준비한 다음 Invoke는 YokoScriptEditorGump.Open(_world,requested)를 호출합니다. 파일의 스크립트는 OpenIDE 명령으로 실행되지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `OpenIDE`.

편집기는 외부 응용 프로그램 Launch가 아닌 그래픽 창입니다. 파일 읽기/표시는 경로 및 편집기 논리의 존재 여부에 따라 달라집니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 그래픽 편집기 Basic IDE를 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 그래픽 편집기 Basic IDE를 엽니다.

    # 그래픽 편집기 Basic IDE를 엽니다.
    UO.OpenIDE()
End Sub
```

**매개변수 및 실행 설명:**

- 그래픽 편집기 Basic IDE를 엽니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 그래픽 편집기 Basic IDE를 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.OpenIDE는 requested path를 준비한 다음 Invoke가 호출합니다.
    # YokoScriptEditorGump.Open(_world,requested). 파일의 스크립트는 OpenIDE 명령으로 실행되지 않습니다.

    # Bridge.OpenIDE는 requested path를 준비한 다음 Invoke는 YokoScriptEditorGump.Open(_world,requested)를 호출합니다. 파일의 스크립트는 OpenIDE 명령으로 실행되지 않습니다.
    UO.OpenIDE("Example.bas")
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.OpenIDE는 requested path를 준비한 다음 Invoke는 YokoScriptEditorGump.Open(_world,requested)를 호출합니다. 파일의 스크립트는 OpenIDE 명령으로 실행되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 그래픽 편집기 Basic IDE를 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 편집기는 외부 응용 프로그램 Launch가 아닌 그래픽 창입니다. 파일 읽기/표시는 다음에 따라 다릅니다.
    # 경로 및 편집기 논리가 존재합니다.

    # 편집기는 외부 응용 프로그램 Launch가 아닌 그래픽 창입니다. 파일 읽기/표시는 경로 및 편집기 논리의 존재 여부에 따라 달라집니다.
    Dim path = "C:\UO Scripts\Example.bas"
    UO.OpenIDE(path)
End Sub
```

**매개변수 및 실행 설명:**

- 편집기는 외부 응용 프로그램 Launch가 아닌 그래픽 창입니다. 파일 읽기/표시는 경로 및 편집기 논리의 존재 여부에 따라 달라집니다.

---

[ru](API-UO-OpenIDE) · [en](API-UO-OpenIDE-en) · [uk](API-UO-OpenIDE-uk) · [de](API-UO-OpenIDE-de) · [fr](API-UO-OpenIDE-fr) · [it](API-UO-OpenIDE-it) · [es](API-UO-OpenIDE-es) · [zh-tw](API-UO-OpenIDE-zh-tw) · [ja](API-UO-OpenIDE-ja) · [ko](API-UO-OpenIDE-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
