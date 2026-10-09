# UO.FoundedParamId

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일치하는 검색 패턴 대안의 수를 반환합니다.

## 정확한 구문

```text
UO.FoundedParamId() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer - |를 통해 비어 있지 않은 대안 목록에 있는 0의 인덱스: success|failed는 success에 대해 0를 제공하고 failed에 대해 1를 제공합니다. 적합한 대안이 여러 개 있는 경우 템플릿의 첫 번째 대안이 사용됩니다. 일치하지 않거나 직접 Journal 이후에도 0. 이것은 작성자의 serial도 아니고 줄 번호도 아니고 메시지의 type도 아닙니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 먼저 검색결과 > 0를 확인해보세요. 0 값 자체는 성공을 확인하지 않습니다. 번호를 매기기 전에 가장자리 공간과 빈 대체 항목이 제거됩니다.
- 기본 디렉토리: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . 이 적응에서 ID는 대안을 나타내며 작성자 및 유형 필드는 LineID/LineMsgType를 통해 별도로 사용할 수 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

일치하는 검색 패턴 대안의 수를 반환합니다. 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다. 먼저 검색결과 > 0를 확인해보세요. 0 값 자체는 성공을 확인하지 않습니다. 번호를 매기기 전에 가장자리 공간과 빈 대안이 제거됩니다. 기본 디렉토리: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . 이 적응에서 ID는 대안을 나타내며 작성자 및 유형 필드는 LineID/LineMsgType를 통해 별도로 사용할 수 있습니다.

```csharp
case "foundedparamid":
                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

외부 명령의 결과: Integer - |를 통해 비어 있지 않은 대안 목록에 있는 0의 인덱스: success|failed는 success에 대해 0를 제공하고 failed에 대해 1를 제공합니다. 적합한 대안이 여러 개 있는 경우 템플릿의 첫 번째 대안이 사용됩니다. 일치하지 않거나 직접 Journal 이후에도 0가 있습니다. 이는 작성자의 serial도 아니고 줄 번호도 아니며 메시지의 type도 아닙니다.


## 예제

### 두 가지 결과

```vb
# 두 가지 결과
#
# 일치하는 검색 패턴 대안의 수를 반환합니다.
#
# Integer - |를 통해 비어 있지 않은 대안 목록에 있는 0의 인덱스: success|failed는 success에 대해 0를 제공하고 failed에 대해 1를
# 제공합니다. 적합한 대안이 여러 개 있는 경우 템플릿의 첫 번째 대안이 사용됩니다. 일치하지 않거나 직접 Journal 이후에도 0. 이것은 작성자의 serial도
# 아니고 줄 번호도 아니고 메시지의 type도 아닙니다.

SUB Main()
    # success는 0의 대안이고, failed는 1의 대안입니다. 검색 성공 여부는 별도로 확인됩니다.
    # 이는 서버의 게임 동작 확인이 아닌 텍스트 분석입니다.

    # success는 0의 대안이고, failed는 1의 대안입니다. 검색 성공 여부는 별도로 확인됩니다.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        IF outcome = 0 THEN
            UO.Print('Success text')
        ELSE
            UO.Print('Failure text')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- success는 0의 대안이고, failed는 1의 대안입니다. 검색 성공 여부는 별도로 확인됩니다.
- 이는 서버의 게임 동작 확인이 아닌 텍스트 분석입니다.

### 대소문자 없이 3개 선택

```vb
# 대소문자 없이 3개 선택
#
# 일치하는 검색 패턴 대안의 수를 반환합니다.
#
# Integer - |를 통해 비어 있지 않은 대안 목록에 있는 0의 인덱스: success|failed는 success에 대해 0를 제공하고 failed에 대해 1를
# 제공합니다. 적합한 대안이 여러 개 있는 경우 템플릿의 첫 번째 대안이 사용됩니다. 일치하지 않거나 직접 Journal 이후에도 0. 이것은 작성자의 serial도
# 아니고 줄 번호도 아니고 메시지의 type도 아닙니다.

SUB Main()
    # -1는 레지스터를 비활성화합니다. 결과 0, 1, 2는 대안의 순서에 해당합니다.
    # 문자열에 여러 옵션이 포함된 경우 순서대로 첫 번째로 일치하는 패턴이 반환됩니다.

    # -1는 레지스터를 비활성화합니다. 결과 0, 1, 2는 대안의 순서에 해당합니다.
    IF UO.InJournal('mining|ore|empty', -1) > 0 THEN
        VAR kind = UO.FoundedParamId()
        UO.Print('Alternative: ' + STR(kind))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- -1는 레지스터를 비활성화합니다. 결과 0, 1, 2는 대안의 순서에 해당합니다.
- 문자열에 여러 옵션이 포함된 경우 순서대로 첫 번째로 일치하는 패턴이 반환됩니다.

### 다른 줄을 읽기 전에 결과 저장

```vb
# 다른 줄을 읽기 전에 결과 저장
#
# 일치하는 검색 패턴 대안의 수를 반환합니다.
#
# Integer - |를 통해 비어 있지 않은 대안 목록에 있는 0의 인덱스: success|failed는 success에 대해 0를 제공하고 failed에 대해 1를
# 제공합니다. 적합한 대안이 여러 개 있는 경우 템플릿의 첫 번째 대안이 사용됩니다. 일치하지 않거나 직접 Journal 이후에도 0. 이것은 작성자의 serial도
# 아니고 줄 번호도 아니고 메시지의 type도 아닙니다.

SUB Main()
    # Journal(0)는 선택을 취소하고 ID 대안을 재설정하므로 outcome가 미리 저장됩니다.
    # Journal 이후의 새 호출 getter는 더 이상 이전 패턴을 설명하지 않습니다.

    # Journal(0)는 선택을 취소하고 ID 대안을 재설정하므로 outcome가 미리 저장됩니다.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        VAR latest = UO.Journal(0)
        UO.Print('Saved outcome: ' + STR(outcome))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Journal(0)는 선택을 취소하고 ID 대안을 재설정하므로 outcome가 미리 저장됩니다.
- Journal 이후의 새 호출 getter는 더 이상 이전 패턴을 설명하지 않습니다.

---

[ru](API-UO-FoundedParamId) · [en](API-UO-FoundedParamId-en) · [uk](API-UO-FoundedParamId-uk) · [de](API-UO-FoundedParamId-de) · [fr](API-UO-FoundedParamId-fr) · [it](API-UO-FoundedParamId-it) · [es](API-UO-FoundedParamId-es) · [zh-tw](API-UO-FoundedParamId-zh-tw) · [ja](API-UO-FoundedParamId-ja) · [ko](API-UO-FoundedParamId-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
