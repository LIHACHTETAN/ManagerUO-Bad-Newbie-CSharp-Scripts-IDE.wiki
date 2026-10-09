# File

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

整数を行ごとに読み取り、ローカル ファイルに書き込むためのオブジェクトを作成します。 File の呼び出し自体ではファイルは開きません。

## 正確な構文

```text
File(fileName:Any) -> Any
```

## パラメーター

- `fileName` — ファイルへのパスを文字列として指定します。絶対パスは正確な場所を選択します。相対値は、クライアント プロセスの作業ディレクトリから解決されます。親フォルダーが存在する必要があります。

## 戻り値

Object (メソッド Open()、Create()、Close()、WriteLn(value)、ReadNumber()。これはスクリプト オブジェクトであり、serial、コンテンツ テキスト、または Integer ハンドルではありません。オープン時または書き込み時にパス/アクセスエラーが発生します。

## 動作

- Open() は、既存のファイルを最初から読み取るために開きます。 Create() は書き込み用のファイルを作成するか、以前の内容を完全にリセットします。これはappendではありません。 Open/Create を繰り返すと、最初に前のモードが閉じられます。
- WriteLn(value) は、値の文字列表現と改行を書き込み、バッファをフラッシュします。このメソッドは Unit を返します。このモードを使用しないと、Create はレコードを黙って失うのではなく、エラーを引き起こします。
- ReadNumber() は次の行を読み取り、Integer を返します。数値以外の文字列、空の文字列、オーバーフロー、またはファイルの終わりでは、0 が返されます。このメソッドには個別の機能 EOF はありません。既知の数のレコードを使用します。
- Open/Create/Close は Unit を返します。 Close はファイルを解放します。 Closeを繰り返しても安全です。終了したら、ファイルを明示的に閉じます。 IDE エディターでスクリプトを開くには、このオブジェクトではなく、別のボタン File/Open を使用します。

### 内部関数: パラメータ、状態、および実際の実装

File の作成と例のその後の操作が分析されます。 File(path) はプライベート ハンドルを作成します。 Open、Create、および Close は、このオブジェクトのメソッドへの個別の呼び出しです。

#### 1. File

整数を行ごとに読み取り、ローカル ファイルに書き込むためのオブジェクトを作成します。 File の呼び出し自体ではファイルは開きません。 Open() は、既存のファイルを最初から読み取るために開きます。 Create() は書き込み用のファイルを作成するか、以前の内容を完全にリセットします。これはappendではありません。 Open/Create を繰り返すと、最初に前のモードが閉じられます。 WriteLn(value) は、値の文字列表現と改行を書き込み、バッファをフラッシュします。このメソッドは Unit を返します。モードを使用しない場合、Create はレコードを黙って失うのではなく、エラーを引き起こします。 ReadNumber() は次の行を読み取り、Integer を返します。数値以外の文字列、空の文字列、オーバーフロー、またはファイルの終わりでは、0 が返されます。このメソッドには個別の符号 EOF はありません。既知の数のレコードを使用します。 Open/Create/Close は Unit を返します。 Close はファイルを解放します。 Closeを繰り返すと安全です。終了したら、ファイルを明示的に閉じます。 IDE エディターでスクリプトを開くには、このオブジェクトではなく、別のボタン File/Open を使用します。

```csharp
public InjectionValue File(InjectionValue fileName) => new InjectionValue(FileObject.Create((string)fileName));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `File`.

#### 2. Create

`Create` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal static FileObject Create(string fileName)
            => new FileObject(fileName);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 機能 `Create`.

#### 3. Create

`Create` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void Create()
        {
            Close();
            stream = File.Create(fileName);
            writer = new StreamWriter(stream);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 機能 `Create`.

#### 4. Open

`Open` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void Open()
        {
            Close();
            stream = File.OpenRead(fileName);
            reader = new StreamReader(stream);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 機能 `Open`.

#### 5. Close

`Close` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void Close()
        {
            try
            {
                // Dispose the wrappers before the underlying stream: a writer
                // still needs its stream to flush when changing access mode.
                writer?.Dispose();
                reader?.Dispose();
            }
            finally
            {
                stream?.Dispose();
                stream = null;
                reader = null;
                writer = null;
            }
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; 機能 `Close`.

外部コマンドの結果: Open()、Create()、Close()、WriteLn(value)、ReadNumber() メソッドを使用した Object。これはスクリプト オブジェクトであり、serial、コンテンツ テキスト、または Integer ハンドルではありません。オープン時または書き込み時にパス/アクセスエラーが発生します。


## 使用例

### 2 つの数値文字列を含むファイルを作成する

```vb
# 2 つの数値文字列を含むファイルを作成する
#
# 整数を行ごとに読み取り、ローカル ファイルに書き込むためのオブジェクトを作成します。 File の呼び出し自体ではファイルは開きません。
#
# Object (メソッド Open()、Create()、Close()、WriteLn(value)、ReadNumber()。これはスクリプト
# オブジェクトであり、serial、コンテンツ テキスト、または Integer ハンドルではありません。オープン時または書き込み時にパス/アクセスエラーが発生します。

SUB Main()
    # fileName は相対近似パスです。 Create はこのファイルを完全に上書きします。必要なデータが含まれていない名前を選択してください。
    # 2 つの WriteLn は、文字列 50 と 350 を作成します。これらのメソッドは、書き込まれた行数を返しません。 Close が終了します。

    # fileName は相対近似パスです。 Create はこのファイルを完全に上書きします。必要なデータが含まれていない名前を選択してください。
    VAR file = File('yoko-counts-example.txt')
    file.Create()
    file.WriteLn(50)
    file.WriteLn(350)
    file.Close()
END SUB
```

**パラメーターと実行の説明:**

- fileName は相対近似パスです。 Create はこのファイルを完全に上書きします。必要なデータが含まれていない名前を選択してください。
- 2 つの WriteLn は、文字列 50 と 350 を作成します。これらのメソッドは、書き込まれた行数を返しません。 Close が終了します。

### 有名な 2 行を読んでください

```vb
# 有名な 2 行を読んでください
#
# 整数を行ごとに読み取り、ローカル ファイルに書き込むためのオブジェクトを作成します。 File の呼び出し自体ではファイルは開きません。
#
# Object (メソッド Open()、Create()、Close()、WriteLn(value)、ReadNumber()。これはスクリプト
# オブジェクトであり、serial、コンテンツ テキスト、または Integer ハンドルではありません。オープン時または書き込み時にパス/アクセスエラーが発生します。

SUB Main()
    # 実行する前に、前の例のように、ファイルに 2 つの数値文字列が含まれている必要があります。
    # ReadNumber は、各行の番号を順番に返します。 0 は成功を証明しません。これは、EOF または無効な文字列を意味します。

    # 実行する前に、前の例のように、ファイルに 2 つの数値文字列が含まれている必要があります。
    VAR file = File('yoko-counts-example.txt')
    file.Open()
    VAR count = file.ReadNumber()
    VAR delay = file.ReadNumber()
    file.Close()
    UO.Print('Count=' + STR(count) + '; delay=' + STR(delay))
END SUB
```

**パラメーターと実行の説明:**

- 実行する前に、前の例のように、ファイルに 2 つの数値文字列が含まれている必要があります。
- ReadNumber は、各行の番号を順番に返します。 0 は成功を証明しません。これは、EOF または無効な文字列を意味します。

### 同じオブジェクトによる書き込みから読み取りへの切り替え

```vb
# 同じオブジェクトによる書き込みから読み取りへの切り替え
#
# 整数を行ごとに読み取り、ローカル ファイルに書き込むためのオブジェクトを作成します。 File の呼び出し自体ではファイルは開きません。
#
# Object (メソッド Open()、Create()、Close()、WriteLn(value)、ReadNumber()。これはスクリプト
# オブジェクトであり、serial、コンテンツ テキスト、または Integer ハンドルではありません。オープン時または書き込み時にパス/アクセスエラーが発生します。

SUB Main()
    # Create は別のサンプル ファイルを上書きし、WriteLn は 7 を上書きします。
    # Open は書き込みモードを閉じ、最初から読み取りモードを開きます。 value は 7 を受信します。同じパスに 2 番目の File オブジェクトを作成する必要はありません。

    # Create は別のサンプル ファイルを上書きし、WriteLn は 7 を上書きします。
    VAR file = File('yoko-switch-example.txt')
    file.Create()
    file.WriteLn(7)
    file.Open()
    VAR value = file.ReadNumber()
    file.Close()
    UO.Print(STR(value))
END SUB
```

**パラメーターと実行の説明:**

- Create は別のサンプル ファイルを上書きし、WriteLn は 7 を上書きします。
- Open は書き込みモードを閉じ、最初から読み取りモードを開きます。 value は 7 を受信します。同じパスに 2 番目の File オブジェクトを作成する必要はありません。

---

[ru](API-File) · [en](API-File-en) · [uk](API-File-uk) · [de](API-File-de) · [fr](API-File-fr) · [it](API-File-it) · [es](API-File-es) · [zh-tw](API-File-zh-tw) · [ja](API-File-ja) · [ko](API-File-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
