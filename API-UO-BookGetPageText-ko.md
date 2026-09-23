# UO.BookGetPageText

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Books](UO-Topic-books)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막으로 연 책의 한 페이지를 읽습니다.

## 정확한 구문

```text
UO.BookGetPageText(Page:Any) -> Any
```

## 매개변수

- `Page` — 1부터 시작하는 페이지 번호입니다. 책 ID가 아니며 전체 페이지 수는 서버가 제공합니다.

## 반환값

String: 줄 바꿈으로 구분한 페이지 본문이며 끝의 빈 줄은 제거됩니다. 책이 없거나 페이지를 받지 못했거나 번호가 잘못되어도 빈 문자열입니다. 빈 값은 페이지 존재나 쓰기 권한을 증명하지 않습니다.

## 동작

- 먼저 게임 동작으로 대상 책을 여세요. 마지막으로 연 책을 사용하며 ID 인수는 없습니다. 여러 책이면 대상을 확인하세요. Get은 받은 내용만 읽고 없는 페이지를 요청하지 않습니다.
- 관리자는 그래픽 없이도 세션에 책을 보관합니다. 게임 창을 닫고 다시 열어도 책과 초안은 유지됩니다. 책 자체를 닫으면 열린 책에서 제외되고 연결이 끊기면 서버 책이 초기화됩니다.
- 편집 가능한 책에만 쓸 수 있습니다. 잘못된 페이지와 너무 긴 텍스트는 거절됩니다. BookSetText는 보내기 전에 모든 페이지를 검사하므로 뒤쪽 오류로 일부만 기록되지 않습니다.

### 내부 함수: 호출부터 결과까지

서버는 헤더, 페이지 수와 본문을 전송합니다. SessionBooks는 전체 패킷을 검사하고 저장하며 화면을 갱신합니다. Basic은 bridge로 마지막 책을 고르고 SessionBook은 내용을 읽거나 검사 후 쓰기 패킷을 보냅니다. ModernBookGump는 같은 데이터를 표시하고 그래픽 분리 시 초안을 보관합니다.

#### 1. GetOpenBook

먼저 게임 동작으로 대상 책을 여세요. 마지막으로 연 책을 사용하며 ID 인수는 없습니다. 여러 책이면 대상을 확인하세요. Get은 받은 내용만 읽고 없는 페이지를 요청하지 않습니다.

관리자는 그래픽 없이도 세션에 책을 보관합니다. 게임 창을 닫고 다시 열어도 책과 초안은 유지됩니다. 책 자체를 닫으면 열린 책에서 제외되고 연결이 끊기면 서버 책이 초기화됩니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `GetOpenBook`.

#### 2. SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*

편집 가능한 책에만 쓸 수 있습니다. 잘못된 페이지와 너무 긴 텍스트는 거절됩니다. BookSetText는 보내기 전에 모든 페이지를 검사하므로 뒤쪽 오류로 일부만 기록되지 않습니다.

String: 줄 바꿈으로 구분한 페이지 본문이며 끝의 빈 줄은 제거됩니다. 책이 없거나 페이지를 받지 못했거나 번호가 잘못되어도 빈 문자열입니다. 빈 값은 페이지 존재나 쓰기 권한을 증명하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; 함수 `SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*`.

먼저 게임 동작으로 대상 책을 여세요. 마지막으로 연 책을 사용하며 ID 인수는 없습니다. 여러 책이면 대상을 확인하세요. Get은 받은 내용만 읽고 없는 페이지를 요청하지 않습니다.


## 예제

### 직접 사용

```vb
# 직접 사용
#
# 마지막으로 연 책의 한 페이지를 읽습니다.
#
# String: 줄 바꿈으로 구분한 페이지 본문이며 끝의 빈 줄은 제거됩니다. 책이 없거나 페이지를 받지 못했거나 번호가 잘못되어도 빈 문자열입니다. 빈 값은 페이지
# 존재나 쓰기 권한을 증명하지 않습니다.

SUB Main()
    # 대상 책이 열려 있고 필요한 페이지를 받았으며 쓰기에는 편집 권한이 있다고 가정합니다. 1, 2, 3은 페이지 번호이므로 존재를 확인하세요. 이름과 본문은 예시입니다.

    VAR text = UO.BookGetPageText(1)
    IF text <> "" THEN
        UO.Print(text)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 대상 책이 열려 있고 필요한 페이지를 받았으며 쓰기에는 편집 권한이 있다고 가정합니다. 1, 2, 3은 페이지 번호이므로 존재를 확인하세요. 이름과 본문은 예시입니다.

### 실제 활용

```vb
# 실제 활용
#
# 마지막으로 연 책의 한 페이지를 읽습니다.
#
# String: 줄 바꿈으로 구분한 페이지 본문이며 끝의 빈 줄은 제거됩니다. 책이 없거나 페이지를 받지 못했거나 번호가 잘못되어도 빈 문자열입니다. 빈 값은 페이지
# 존재나 쓰기 권한을 증명하지 않습니다.

SUB Main()
    # 대상 책이 열려 있고 필요한 페이지를 받았으며 쓰기에는 편집 권한이 있다고 가정합니다. 1, 2, 3은 페이지 번호이므로 존재를 확인하세요. 이름과 본문은 예시입니다.

    VAR firstPage = UO.BookGetPageText(1)
    IF firstPage <> "" THEN
        UO.BookSetPageText(3, firstPage)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 대상 책이 열려 있고 필요한 페이지를 받았으며 쓰기에는 편집 권한이 있다고 가정합니다. 1, 2, 3은 페이지 번호이므로 존재를 확인하세요. 이름과 본문은 예시입니다.

### 전체 보조 함수

```vb
# 전체 보조 함수
#
# 마지막으로 연 책의 한 페이지를 읽습니다.
#
# String: 줄 바꿈으로 구분한 페이지 본문이며 끝의 빈 줄은 제거됩니다. 책이 없거나 페이지를 받지 못했거나 번호가 잘못되어도 빈 문자열입니다. 빈 값은 페이지
# 존재나 쓰기 권한을 증명하지 않습니다.

SUB Main()
    # 대상 책이 열려 있고 필요한 페이지를 받았으며 쓰기에는 편집 권한이 있다고 가정합니다. 1, 2, 3은 페이지 번호이므로 존재를 확인하세요. 이름과 본문은 예시입니다.

    ReplaceCampNote(2)
END SUB

SUB ReplaceCampNote(page)
    VAR text = UO.BookGetPageText(page)
    IF text = "Camp A" THEN
        UO.BookSetPageText(page, "Camp B")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 대상 책이 열려 있고 필요한 페이지를 받았으며 쓰기에는 편집 권한이 있다고 가정합니다. 1, 2, 3은 페이지 번호이므로 존재를 확인하세요. 이름과 본문은 예시입니다.

[Русский](API-UO-BookGetPageText) · [English](API-UO-BookGetPageText-en) · [Українська](API-UO-BookGetPageText-uk) · [Deutsch](API-UO-BookGetPageText-de) · [Français](API-UO-BookGetPageText-fr) · [Italiano](API-UO-BookGetPageText-it) · [Español](API-UO-BookGetPageText-es) · [繁體中文](API-UO-BookGetPageText-zh-tw) · [日本語](API-UO-BookGetPageText-ja) · [한국어](API-UO-BookGetPageText-ko)
