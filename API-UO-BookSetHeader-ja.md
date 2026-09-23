# UO.BookSetHeader

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Books](UO-Topic-books)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

開いている編集可能な本の題名と著者を設定します。

## 正確な構文

```text
UO.BookSetHeader(Title:Any, Author:Any) -> Unit
```

## パラメーター

- `Title` — 題名。コマンドと画面のエディターは先頭47文字を保持します。
- `Author` — 著者。先頭29文字を保持します。

## 戻り値

Unit：戻り値なし。書き込み要求であり、TRUE/FALSEやサーバーの完了確認ではありません。サーバーは編集を拒否できます。

## 動作

- 先にゲーム操作で対象の本を開いてください。最後に開いた本が対象で、ID引数はありません。複数の本がある場合は対象を確認してください。Getは受信済みデータを読み、未受信ページを要求しません。
- マネージャーは画面がなくてもセッション内に本を保持します。ゲーム画面を閉じて開き直しても本と下書きは残ります。本自体を閉じると対象から外れ、切断時にはサーバーの本が消去されます。
- 編集可能な本だけに書き込めます。不正なページや長すぎる本文は拒否されます。BookSetTextは送信前に全ページを検査するため、後のページの不備による一部だけの書き込みはありません。

### 内部関数：呼び出しから結果まで

サーバーはヘッダー、ページ数、本文を送信します。SessionBooksはパケット全体を検査して保存し、表示を更新します。Basicはbridge経由で最後の本を選び、SessionBookは本文を読むか、検査後に書き込みパケットを送ります。ModernBookGumpは同じデータを表示し、画面切り離し時に下書きを保持します。

#### 1. GetOpenBook

先にゲーム操作で対象の本を開いてください。最後に開いた本が対象で、ID引数はありません。複数の本がある場合は対象を確認してください。Getは受信済みデータを読み、未受信ページを要求しません。

マネージャーは画面がなくてもセッション内に本を保持します。ゲーム画面を閉じて開き直しても本と下書きは残ります。本自体を閉じると対象から外れ、切断時にはサーバーの本が消去されます。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `GetOpenBook`.

#### 2. SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*

編集可能な本だけに書き込めます。不正なページや長すぎる本文は拒否されます。BookSetTextは送信前に全ページを検査するため、後のページの不備による一部だけの書き込みはありません。

Unit：戻り値なし。書き込み要求であり、TRUE/FALSEやサーバーの完了確認ではありません。サーバーは編集を拒否できます。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; 関数 `SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*`.

補助関数は全体を掲載しています。TRUEはローカル検査と呼び出しの実行を表すだけで、サーバー保存の確認ではありません。


## 使用例

### 直接使用

```vb
# 直接使用
#
# 開いている編集可能な本の題名と著者を設定します。
#
# Unit：戻り値なし。書き込み要求であり、TRUE/FALSEやサーバーの完了確認ではありません。サーバーは編集を拒否できます。

SUB Main()
    # 対象の本が開かれ、必要なページを受信済みで、書き込み時は編集可能であることが前提です。1、2、3はページ番号です。存在を確認してください。名前と本文は例です。

    UO.BookSetHeader("Mining route", "Alice")
END SUB
```

**パラメーターと実行の説明:**

- 対象の本が開かれ、必要なページを受信済みで、書き込み時は編集可能であることが前提です。1、2、3はページ番号です。存在を確認してください。名前と本文は例です。

### 実用例

```vb
# 実用例
#
# 開いている編集可能な本の題名と著者を設定します。
#
# Unit：戻り値なし。書き込み要求であり、TRUE/FALSEやサーバーの完了確認ではありません。サーバーは編集を拒否できます。

SUB Main()
    # 対象の本が開かれ、必要なページを受信済みで、書き込み時は編集可能であることが前提です。1、2、3はページ番号です。存在を確認してください。名前と本文は例です。

    VAR route = "Northern mine"
    VAR author = "Alice"
    UO.BookSetHeader("Route: " + route, author)
END SUB
```

**パラメーターと実行の説明:**

- 対象の本が開かれ、必要なページを受信済みで、書き込み時は編集可能であることが前提です。1、2、3はページ番号です。存在を確認してください。名前と本文は例です。

### 完全な補助関数

```vb
# 完全な補助関数
#
# 開いている編集可能な本の題名と著者を設定します。
#
# Unit：戻り値なし。書き込み要求であり、TRUE/FALSEやサーバーの完了確認ではありません。サーバーは編集を拒否できます。

SUB Main()
    # 対象の本が開かれ、必要なページを受信済みで、書き込み時は編集可能であることが前提です。1、2、3はページ番号です。存在を確認してください。名前と本文は例です。
    # 補助関数は全体を掲載しています。TRUEはローカル検査と呼び出しの実行を表すだけで、サーバー保存の確認ではありません。

    VAR requested = SetNotebookHeader("Supply list", "Alice")
END SUB

FUNCTION SetNotebookHeader(title, author)
    IF Len(title) > 47 OR Len(author) > 29 THEN
        RETURN FALSE
    END IF
    UO.BookSetHeader(title, author)
    RETURN TRUE
END FUNCTION
```

**パラメーターと実行の説明:**

- 対象の本が開かれ、必要なページを受信済みで、書き込み時は編集可能であることが前提です。1、2、3はページ番号です。存在を確認してください。名前と本文は例です。
- 補助関数は全体を掲載しています。TRUEはローカル検査と呼び出しの実行を表すだけで、サーバー保存の確認ではありません。

[Русский](API-UO-BookSetHeader) · [English](API-UO-BookSetHeader-en) · [Українська](API-UO-BookSetHeader-uk) · [Deutsch](API-UO-BookSetHeader-de) · [Français](API-UO-BookSetHeader-fr) · [Italiano](API-UO-BookSetHeader-it) · [Español](API-UO-BookSetHeader-es) · [繁體中文](API-UO-BookSetHeader-zh-tw) · [日本語](API-UO-BookSetHeader-ja) · [한국어](API-UO-BookSetHeader-ko)
