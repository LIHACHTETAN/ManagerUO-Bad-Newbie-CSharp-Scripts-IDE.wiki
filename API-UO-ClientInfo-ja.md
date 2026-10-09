# UO.ClientInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

実行中のクライアントに関する簡単な情報を読み取ります。

## 正確な構文

```text
UO.ClientInfo() -> Array
```

## パラメーター

引数はありません。

## 戻り値

3 つの String のうちの Array: [0] - 製品名、[1] - 実行中のクライアントのバージョン、[2] - クライアント ディレクトリ。インデックスは 0 で始まります。これは文字列 JSON や辞書ではありません。

## 動作

- データは RuntimeProductName、RuntimeProductVersion、ClientPath から読み取られます。このコマンドは何も変更せず、サーバーに何も送信しません。
- 一般的なヘルパー関数でインデックスを作成する前に、GetArrayLength を使用します。クライアント情報をキャラクター統計やサーバーのバージョンと混同しないでください。
- 現在のクライアント ClassicUO に関する情報を読み取ります。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

bridge の 3 つのプロパティを指定された順序で読み取ります。

3 つの文字列 InjectionValue の新しい配列を作成します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

この関数には、インストールされているプラグイン、コンピューター ハードウェア、または利用可能なスクリプトはリストされません。


## 使用例

### 3 つのフィールドすべてを読み取ります

```vb
# 3 つのフィールドすべてを読み取ります
#
# 実行中のクライアントに関する簡単な情報を読み取ります。
#
# 3 つの String のうちの Array: [0] - 製品名、[1] - 実行中のクライアントのバージョン、[2] - クライアント ディレクトリ。インデックスは 0
# で始まります。これは文字列 JSON や辞書ではありません。

SUB Main()
    # 0 - 製品、1 - バージョン、2 - カタログ。バージョン値は起動時に取得されます。この例では修正されていません。

    # 0 - 製品、1 - バージョン、2 - カタログ。バージョン値は起動時に取得されます。この例では修正されていません。
    VAR info = UO.ClientInfo()
    UO.Print("Product: " + info[0])
    UO.Print("Client version: " + info[1])
    UO.Print("Client folder: " + info[2])
END SUB
```

**パラメーターと実行の説明:**

- 0 - 製品、1 - バージョン、2 - カタログ。バージョン値は起動時に取得されます。この例では修正されていません。

### アレイをループスルーする

```vb
# アレイをループスルーする
#
# 実行中のクライアントに関する簡単な情報を読み取ります。
#
# 3 つの String のうちの Array: [0] - 製品名、[1] - 実行中のクライアントのバージョン、[2] - クライアント ディレクトリ。インデックスは 0
# で始まります。これは文字列 JSON や辞書ではありません。

SUB Main()
    # GetArrayLength はフィールドの数を返します。最後の有効なインデックスは、長さから 1 を引いたものと等しくなります。

    # GetArrayLength はフィールドの数を返します。最後の有効なインデックスは、長さから 1 を引いたものと等しくなります。
    VAR info = UO.ClientInfo()
    VAR i = 0
    WHILE i < GetArrayLength(info)
        UO.Print(CStr(i) + ": " + info[i])
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- GetArrayLength はフィールドの数を返します。最後の有効なインデックスは、長さから 1 を引いたものと等しくなります。

### クライアントの署名を取得するフル機能

```vb
# クライアントの署名を取得するフル機能
#
# 実行中のクライアントに関する簡単な情報を読み取ります。
#
# 3 つの String のうちの Array: [0] - 製品名、[1] - 実行中のクライアントのバージョン、[2] - クライアント ディレクトリ。インデックスは 0
# で始まります。これは文字列 JSON や辞書ではありません。

SUB Main()
    # ClientCaption は、タイトルとバージョンの文字列を返します。元の配列は変更されません。

    # ClientCaption は、タイトルとバージョンの文字列を返します。元の配列は変更されません。
    UO.Print(ClientCaption())
END SUB

FUNCTION ClientCaption()
    VAR info = UO.ClientInfo()
    IF GetArrayLength(info) < 2 THEN
        RETURN "Client information unavailable"
    END IF
    RETURN info[0] + " / " + info[1]
END FUNCTION
```

**パラメーターと実行の説明:**

- ClientCaption は、タイトルとバージョンの文字列を返します。元の配列は変更されません。

---

[ru](API-UO-ClientInfo) · [en](API-UO-ClientInfo-en) · [uk](API-UO-ClientInfo-uk) · [de](API-UO-ClientInfo-de) · [fr](API-UO-ClientInfo-fr) · [it](API-UO-ClientInfo-it) · [es](API-UO-ClientInfo-es) · [zh-tw](API-UO-ClientInfo-zh-tw) · [ja](API-UO-ClientInfo-ja) · [ko](API-UO-ClientInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
