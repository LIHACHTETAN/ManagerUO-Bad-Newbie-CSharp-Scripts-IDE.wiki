# MemoryStream

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

HTTP_Get(URL,stream) などの互換性のある命令用に、メモリ内に空のバイナリ ストリームを作成します。

## 正確な構文

```text
MemoryStream() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Object MemoryStream。Array ではなく、文字列でもありません。そのメソッド: Length()/Position() は、バイト単位で Integer サイズ/位置を返します。 ReadByte() - 最後に 0..255 または -1。 ToArray() - Array Integer バイト。 Clear()、Rewind()、SaveToFile(fileName)はUnitを返します。

## 動作

- コンストラクターのパラメーターはありません。 Clear は長さと位置をリセットします。 Rewind は 0 にポジションを置きます。 ReadByte は成功すると 1 バイト進めます。
- ToArray は、読み取り位置に関係なく、すべてのバイトのコピーを作成します。 SaveToFile(fileName) は、これらのバイトを指定されたファイルに完全に書き込み、前の内容を置き換えます。親フォルダーが存在する必要があります。
- 2 つの別々の MemoryStream() は、同じバイトであっても異なるオブジェクトです。 2 番目の変数に代入すると、同じオブジェクトへの参照が保持されます。

### 内部関数: パラメータ、状態、および実際の実装

MemoryStream の作成と例のその後の操作が分析されます。コンストラクターは空のストリームを作成します。その後、WriteLn と ReadNumber がオブジェクト上で明示的に呼び出されます。

#### 1. MemoryStream

HTTP_Get(URL,stream) などの互換性のある命令用に、メモリ内に空のバイナリ ストリームを作成します。コンストラクターのパラメーターはありません。 Clear は長さと位置をリセットします。 Rewind は 0 にポジションを置きます。 ReadByte は成功すると 1 バイト進めます。 ToArray は、読み取り位置に関係なく、すべてのバイトのコピーを作成します。 SaveToFile(fileName) は、これらのバイトを指定されたファイルに完全に書き込み、前の内容を置き換えます。親フォルダーが存在する必要があります。 2 つの別々の MemoryStream() は、同じバイトであっても異なるオブジェクトです。 2 番目の変数に代入すると、同じオブジェクトへの参照が保持されます。

```csharp
public InjectionValue MemoryStream() => new InjectionValue(new MemoryStreamObject());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `MemoryStream`.

#### 2. MemoryStreamObject

`MemoryStreamObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal MemoryStreamObject() : base("MemoryStream")
        {
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Length", (Func<int>)Length));
            Register(new NativeSubrutineDefinition("Position", (Func<int>)Position));
            Register(new NativeSubrutineDefinition("Rewind", (Action)Rewind));
            Register(new NativeSubrutineDefinition("ReadByte", (Func<int>)ReadByte));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue>)ToArray));
            Register(new NativeSubrutineDefinition("SaveToFile", (Action<string>)SaveToFile));
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs`; 機能 `MemoryStreamObject`.

外部コマンドの結果は、Array ではなく、文字列でもなく、Object MemoryStream です。そのメソッド: Length()/Position() は、バイト単位で Integer サイズ/位置を返します。 ReadByte() - 最後に 0..255 または -1。 ToArray() - Array Integer バイト。 Clear()、Rewind()、SaveToFile(fileName)はUnitを返します。


## 使用例

### 空のストリームを確認する

```vb
# 空のストリームを確認する
#
# HTTP_Get(URL,stream) などの互換性のある命令用に、メモリ内に空のバイナリ ストリームを作成します。
#
# Object MemoryStream。Array ではなく、文字列でもありません。そのメソッド: Length()/Position() は、バイト単位で Integer
# サイズ/位置を返します。 ReadByte() - 最後に 0..255 または -1。 ToArray() - Array Integer バイト。
# Clear()、Rewind()、SaveToFile(fileName)はUnitを返します。

SUB Main()
    # 引数はありません。新しいストリームは空です。
    # Length() は 0 を与え、ReadByte() は -1 を与えます。 -1 は有効なバイトではありません。

    # 引数はありません。新しいストリームは空です。
    VAR stream = MemoryStream()
    UO.Print(STR(stream.Length()))
    UO.Print(STR(stream.ReadByte()))
END SUB
```

**パラメーターと実行の説明:**

- 引数はありません。新しいストリームは空です。
- Length() は 0 を与え、ReadByte() は -1 を与えます。 -1 は有効なバイトではありません。

### HTTPでバイナリデータを取得

```vb
# HTTPでバイナリデータを取得
#
# HTTP_Get(URL,stream) などの互換性のある命令用に、メモリ内に空のバイナリ ストリームを作成します。
#
# Object MemoryStream。Array ではなく、文字列でもありません。そのメソッド: Length()/Position() は、バイト単位で Integer
# サイズ/位置を返します。 ReadByte() - 最後に 0..255 または -1。 ToArray() - Array Integer バイト。
# Clear()、Rewind()、SaveToFile(fileName)はUnitを返します。

SUB Main()
    # HTTP_Get は URL とオブジェクト stream を受け取ります。独自の URL を使用してください。この例を実行すると、ネットワークにアクセスします。
    # ToArray は、デコードされたテキストではなく、バイトのコピーを返します。 0 のサイズ自体は、HTTP 応答の成功を確認するものではありません。契約 HTTP_Get
    # を考慮してください。

    # HTTP_Get は URL とオブジェクト stream を受け取ります。独自の URL を使用してください。この例を実行すると、ネットワークにアクセスします。
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    VAR bytes = stream.ToArray()
    UO.Print('Downloaded bytes: ' + STR(GetArrayLength(bytes)))
END SUB
```

**パラメーターと実行の説明:**

- HTTP_Get は URL とオブジェクト stream を受け取ります。独自の URL を使用してください。この例を実行すると、ネットワークにアクセスします。
- ToArray は、デコードされたテキストではなく、バイトのコピーを返します。 0 のサイズ自体は、HTTP 応答の成功を確認するものではありません。契約 HTTP_Get を考慮してください。

### 最初のバイトを再読み取りしてからクリアします

```vb
# 最初のバイトを再読み取りしてからクリアします
#
# HTTP_Get(URL,stream) などの互換性のある命令用に、メモリ内に空のバイナリ ストリームを作成します。
#
# Object MemoryStream。Array ではなく、文字列でもありません。そのメソッド: Length()/Position() は、バイト単位で Integer
# サイズ/位置を返します。 ReadByte() - 最後に 0..255 または -1。 ToArray() - Array Integer バイト。
# Clear()、Rewind()、SaveToFile(fileName)はUnitを返します。

SUB Main()
    # HTTP_Get の後は、読み取り前にバイトの存在がチェックされます。 Rewind は位置を先頭に戻します。
    # 最初のバイトの 2 つの読み取り値は同じです。 Clear は最後にすべてのストリーム データを削除します。オブジェクト自体は、次のリクエストに引き続き使用できます。

    # HTTP_Get の後は、読み取り前にバイトの存在がチェックされます。 Rewind は位置を先頭に戻します。
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    IF stream.Length() > 0 THEN
        VAR first = stream.ReadByte()
        stream.Rewind()
        UO.Print(STR(first = stream.ReadByte()))
    END IF
    stream.Clear()
END SUB
```

**パラメーターと実行の説明:**

- HTTP_Get の後は、読み取り前にバイトの存在がチェックされます。 Rewind は位置を先頭に戻します。
- 最初のバイトの 2 つの読み取り値は同じです。 Clear は最後にすべてのストリーム データを削除します。オブジェクト自体は、次のリクエストに引き続き使用できます。

---

[ru](API-MemoryStream) · [en](API-MemoryStream-en) · [uk](API-MemoryStream-uk) · [de](API-MemoryStream-de) · [fr](API-MemoryStream-fr) · [it](API-MemoryStream-it) · [es](API-MemoryStream-es) · [zh-tw](API-MemoryStream-zh-tw) · [ja](API-MemoryStream-ja) · [ko](API-MemoryStream-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
