# UO.ClientPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントのインストール/実行可能ディレクトリを返します。

## 正確な構文

```text
UO.ClientPath() -> String
```

## パラメーター

引数はありません。

## 戻り値

String — ディレクトリへのパス。これは、Boolean、配列、ID ではありません。空のパスは、値が使用できないことを意味します。これをデフォルトの現在の作業フォルダーとして使用しないでください。

## 動作

- CUOEnviroment.ExecutablePathと読みます。これは、運転ルート、ウェイポイントのリスト、スクリプト フォルダー、またはゲーム データへのパスではありません。
- このコマンドはパスを読み取るだけで、何も開いたり、作成したり、保存したりしません。末尾の区切り文字は想定されるべきではありません。例 helper は必要に応じて追加します。
- 名前はゲーム/クライアント API で、綴りは UO です。 ClientPath はクライアント ディレクトリを返し、ClientProfilePath はアクティブなプロファイル ディレクトリを返します。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ブランチ ClientPath を選択し、bridge.ClientPath を読み取ります。

InjectionValue のパスを値 String でラップします。ネットワーク要求はありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

CUOEnviroment.ExecutablePathと読みます。これは、運転ルート、ウェイポイントのリスト、スクリプト フォルダー、またはゲーム データへのパスではありません。


## 使用例

### パスを読む

```vb
# パスを読む
#
# クライアントのインストール/実行可能ディレクトリを返します。
#
# String — ディレクトリへのパス。これは、Boolean、配列、ID
# ではありません。空のパスは、値が使用できないことを意味します。これをデフォルトの現在の作業フォルダーとして使用しないでください。

SUB Main()
    # 議論はありません。 folder - 文字列;空の値は個別に処理されます。

    # 議論はありません。 folder - 文字列;空の値は個別に処理されます。
    VAR folder = UO.ClientPath()
    IF folder = "" THEN
        UO.Print("Folder is not available")
        RETURN
    END IF
    UO.Print(folder)
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。 folder - 文字列;空の値は個別に処理されます。

### クライアントフォルダーとプロファイルフォルダーを比較する

```vb
# クライアントフォルダーとプロファイルフォルダーを比較する
#
# クライアントのインストール/実行可能ディレクトリを返します。
#
# String — ディレクトリへのパス。これは、Boolean、配列、ID
# ではありません。空のパスは、値が使用できないことを意味します。これをデフォルトの現在の作業フォルダーとして使用しないでください。

SUB Main()
    # これらのフォルダーにはさまざまな目的があります。スクリプトは、構成やプロファイルを変更せずに両方の行を出力します。

    # これらのフォルダーにはさまざまな目的があります。スクリプトは、構成やプロファイルを変更せずに両方の行を出力します。
    VAR client = UO.ClientPath()
    VAR profile = UO.ClientProfilePath()
    UO.Print("Client: " + client)
    IF profile = "" THEN
        UO.Print("No current profile")
    ELSE
        UO.Print("Profile: " + profile)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- これらのフォルダーにはさまざまな目的があります。スクリプトは、構成やプロファイルを変更せずに両方の行を出力します。

### ファイルへのパスを構築する完全な機能

```vb
# ファイルへのパスを構築する完全な機能
#
# クライアントのインストール/実行可能ディレクトリを返します。
#
# String — ディレクトリへのパス。これは、Boolean、配列、ID
# ではありません。空のパスは、値が使用できないことを意味します。これをデフォルトの現在の作業フォルダーとして使用しないでください。

SUB Main()
    # ChildPath は全体が表示されます。folder は結果のディレクトリ、leaf はファイル名です。これは指定された名前の文字列連結であり、ユニバーサル パス
    # ノーマライザーではありません。
    # ファイルは作成も読み取りもされません。まず、結果の文字列を確認できます。

    VAR folder = UO.ClientPath()
    VAR filePath = ChildPath(folder, "sample.json")
    IF filePath <> "" THEN
        UO.Print("Example path: " + filePath)
    END IF
END SUB

FUNCTION ChildPath(folder, leaf)
    # 独自のファイルの名前のみ (例: sample.json)。
    IF folder = "" THEN
        RETURN ""
    END IF
    VAR last = Right(folder, 1)
    IF last = "/" OR last = "\" THEN
        RETURN folder + leaf
    END IF
    RETURN folder + "/" + leaf
END FUNCTION
```

**パラメーターと実行の説明:**

- ChildPath は全体が表示されます。folder は結果のディレクトリ、leaf はファイル名です。これは指定された名前の文字列連結であり、ユニバーサル パス ノーマライザーではありません。
- ファイルは作成も読み取りもされません。まず、結果の文字列を確認できます。

---

[ru](API-UO-ClientPath) · [en](API-UO-ClientPath-en) · [uk](API-UO-ClientPath-uk) · [de](API-UO-ClientPath-de) · [fr](API-UO-ClientPath-fr) · [it](API-UO-ClientPath-it) · [es](API-UO-ClientPath-es) · [zh-tw](API-UO-ClientPath-zh-tw) · [ja](API-UO-ClientPath-ja) · [ko](API-UO-ClientPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
