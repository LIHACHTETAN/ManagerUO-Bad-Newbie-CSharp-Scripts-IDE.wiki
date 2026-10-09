# UO.GetAltName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。

## 正確な構文

```text
UO.GetAltName(ObjID:Any) -> Any
```

## パラメーター

- `ObjID` — 必須の serial/ID オブジェクト。type や cliloc ではありません。使用できるのは、Integer、10 進数/hex 文字列、self、backpack、lasttarget、finditem、または名前 AddObject です。 0 はオブジェクトがないことを意味します。

## 戻り値

String — Mobile の Title フィールドのテキスト。タイトルが不明な場合、オブジェクトが文字ではない場合、または ID が欠落している場合は空の文字列。これは、serial、フルネーム、プロパティの配列ではありません。 GetAltName は GetTitle と同じフィールドを使用します。

## 動作

- 呼び出し自体はローカル データを読み取り、サーバーを待機せず、シングル クリックも送信しません。名前/タイトルをリクエストするには、ClickOnObject を個別に使用します。応答は非同期で返されます。
- 既存の文字には空の文字列も使用できます。 Exists チェックは、オブジェクトがロードされているかどうかという別の質問に答えます。
- プライマリディレクトリ:  Title フィールドにマップされます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。この段階で、`GetAltName` が呼び出されます。呼び出し自体はローカル データを読み取り、サーバーを待機せず、シングル クリックも送信しません。名前/タイトルをリクエストするには、ClickOnObject を個別に使用します。応答は非同期で返されます。既存の文字には空の文字列も使用できます。 Exists チェックは、オブジェクトがロードされているかどうかという別の質問に答えます。プライマリディレクトリ:  Title フィールドにマップされます。

```csharp
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetAltName

`GetAltName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetAltName(int id) => GetTitle(id);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetAltName`.

外部コマンドの結果: String - Mobile の Title フィールドのテキスト。タイトルが不明な場合、オブジェクトが文字ではない場合、または ID が欠落している場合は空の文字列。これは、serial、フルネーム、プロパティの配列ではありません。 GetAltName は GetTitle と同じフィールドを使用します。


## 使用例

### あなたのキャラクターのタイトル

```vb
# あなたのキャラクターのタイトル
#
# クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。
#
# String — Mobile の Title フィールドのテキスト。タイトルが不明な場合、オブジェクトが文字ではない場合、または ID
# が欠落している場合は空の文字列。これは、serial、フルネーム、プロパティの配列ではありません。 GetAltName は GetTitle と同じフィールドを使用します。

SUB Main()
    # ObjID=self は現在のクライアントのキャラクターです。
    # title にはタイトルのみが含まれます。フィールドが空であっても、スクリプト エラーを意味するものではありません。

    # ObjID=self は現在のクライアントのキャラクターです。
    VAR title = UO.GetAltName('self')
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
# String — Mobile の Title フィールドのテキスト。タイトルが不明な場合、オブジェクトが文字ではない場合、または ID
# が欠落している場合は空の文字列。これは、serial、フルネーム、プロパティの配列ではありません。 GetAltName は GetTitle と同じフィールドを使用します。

SUB Main()
    # ObjID=id — 最後のターゲットの serial。 GetNameとタイトルは別々に読みます。
    # 項目ターゲットには Title フィールドがないため、空の文字列が返されます。

    # ObjID=id — 最後のターゲットの serial。 GetNameとタイトルは別々に読みます。
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetAltName(id)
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
# String — Mobile の Title フィールドのテキスト。タイトルが不明な場合、オブジェクトが文字ではない場合、または ID
# が欠落している場合は空の文字列。これは、serial、フルネーム、プロパティの配列ではありません。 GetAltName は GetTitle と同じフィールドを使用します。

SUB Main()
    # 350 — シングルクリック後のミリ秒単位の一時停止の例。これは getter パラメータではありません。
    # サーバーが後で応答するか、タイトルを転送しない可能性があります。空の文字列の処理を保持します。

    # 350 — シングルクリック後のミリ秒単位の一時停止の例。これは getter パラメータではありません。
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetAltName(id))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 350 — シングルクリック後のミリ秒単位の一時停止の例。これは getter パラメータではありません。
- サーバーが後で応答するか、タイトルを転送しない可能性があります。空の文字列の処理を保持します。

---

[ru](API-UO-GetAltName) · [en](API-UO-GetAltName-en) · [uk](API-UO-GetAltName-uk) · [de](API-UO-GetAltName-de) · [fr](API-UO-GetAltName-fr) · [it](API-UO-GetAltName-it) · [es](API-UO-GetAltName-es) · [zh-tw](API-UO-GetAltName-zh-tw) · [ja](API-UO-GetAltName-ja) · [ko](API-UO-GetAltName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
