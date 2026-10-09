# UO.GetTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。

## 正確な構文

```text
UO.GetTitle(ObjID:Any) -> Any
```

## パラメーター

- `ObjID` — 必須の serial/ID オブジェクト。type や cliloc ではありません。使用できるのは、Integer、10 進数/hex 文字列、self、backpack、lasttarget、finditem、または名前 AddObject です。 0 はオブジェクトがないことを意味します。

## 戻り値

String — Mobile の Title フィールドのテキスト。タイトルが不明な場合、オブジェクトが文字ではない場合、または ID が欠落している場合は空の文字列。これは、serial、フルネーム、プロパティの配列ではありません。 GetAltName は GetTitle と同じフィールドを使用します。

## 動作

- 呼び出し自体はローカル データを読み取り、サーバーを待機せず、シングル クリックも送信しません。名前/タイトルをリクエストするには、ClickOnObject を個別に使用します。応答は非同期で返されます。
- 既存の文字には空の文字列も使用できます。 Exists チェックは、オブジェクトがロードされているかどうかという別の質問に答えます。
- プライマリディレクトリ:  Title フィールドにマップされます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。

登録フォーム:
```text
UO.GetTitle(ObjID:Any) -> Any
```

呼び出し自体はローカル データを読み取り、サーバーを待機せず、シングル クリックも送信しません。名前/タイトルをリクエストするには、ClickOnObject を個別に使用します。応答は非同期で返されます。

テストされたフラグメント C#:
```csharp
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetTitle

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

既存の文字には空の文字列も使用できます。 Exists チェックは、オブジェクトがロードされているかどうかという別の質問に答えます。

テストされたフラグメント C#:
```csharp
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetTitle`.

String — Mobile の Title フィールドのテキスト。タイトルが不明な場合、オブジェクトが文字ではない場合、または ID が欠落している場合は空の文字列。これは、serial、フルネーム、プロパティの配列ではありません。 GetAltName は GetTitle と同じフィールドを使用します。


## 使用例

### あなたのキャラクターのタイトル

```vb
# あなたのキャラクターのタイトル
#
# クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。
#
# String — Mobile の Title フィールドのテキスト。タイトルが不明、オブジェクトが不明の場合は空の文字列
# 文字または ID がありません。これは、serial ではなく、フルネームでも、プロパティの配列でもありません。 GetAltName
# GetTitle と同じフィールドを使用します。

SUB Main()
    # ObjID=self は現在のクライアントのキャラクターです。
    # title にはタイトルのみが含まれます。フィールドが空であっても、スクリプト エラーを意味するものではありません。

    VAR title = UO.GetTitle('self')
    UO.Print(title)
END SUB
```

**パラメーターと実行の説明:**

- ObjID=self は現在のクライアントのキャラクターです。
- title にはタイトルのみが含まれます。フィールドが空であっても、スクリプト エラーを意味するものではありません。

### 選択した文字を確認する

```vb
# 選択した文字を確認する
#
# クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。
#
# String — Mobile の Title フィールドのテキスト。タイトルが不明、オブジェクトが不明の場合は空の文字列
# 文字または ID がありません。これは、serial ではなく、フルネームでも、プロパティの配列でもありません。 GetAltName
# GetTitle と同じフィールドを使用します。

SUB Main()
    # ObjID=id — 最後のターゲットの serial。 GetNameとタイトルは別々に読みます。
    # 項目ターゲットには Title フィールドがないため、空の文字列が返されます。

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetTitle(id)
        IF title <> '' THEN
            UO.Print(UO.GetName(id) + ' ' + title)
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ObjID=id — 最後のターゲットの serial。 GetNameとタイトルは別々に読みます。
- 項目ターゲットには Title フィールドがないため、空の文字列が返されます。

### 読む前に名前をリクエストしてください

```vb
# 読む前に名前をリクエストしてください
#
# クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。
#
# String — Mobile の Title フィールドのテキスト。タイトルが不明、オブジェクトが不明の場合は空の文字列
# 文字または ID がありません。これは、serial ではなく、フルネームでも、プロパティの配列でもありません。 GetAltName
# GetTitle と同じフィールドを使用します。

SUB Main()
    # 350 — シングルクリック後のミリ秒単位の一時停止の例。これは getter パラメータではありません。
    # サーバーが後で応答するか、タイトルを転送しない可能性があります。空の文字列の処理を保持します。

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetTitle(id))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 350 — シングルクリック後のミリ秒単位の一時停止の例。これは getter パラメータではありません。
- サーバーが後で応答するか、タイトルを転送しない可能性があります。空の文字列の処理を保持します。

---

[ru](API-UO-GetTitle) · [en](API-UO-GetTitle-en) · [uk](API-UO-GetTitle-uk) · [de](API-UO-GetTitle-de) · [fr](API-UO-GetTitle-fr) · [it](API-UO-GetTitle-it) · [es](API-UO-GetTitle-es) · [zh-tw](API-UO-GetTitle-zh-tw) · [ja](API-UO-GetTitle-ja) · [ko](API-UO-GetTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
