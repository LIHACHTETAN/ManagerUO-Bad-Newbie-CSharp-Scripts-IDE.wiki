# UO.GetSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

オブジェクト名を serial に解決し、serial を hex 文字列としてフォーマットします。

## 正確な構文

```text
UO.GetSerial() -> String
UO.GetSerial(id:String) -> String
```

## パラメーター

- `id` — オプションの文字列: 標準のエイリアス、名前 AddObject、または数値テキスト (10 進数/hex)。引数を指定しないと、現在のキャラクターの serial が使用されます。

## 戻り値

"0x40001234" 形式の String は、0x の後に hex の 8 桁が続く一意の serial/ID オブジェクトです。未解決の名前は "0x00000000" によって指定されます。これはtypeではありません。数値テキストは、そのようなオブジェクトがロードされていない場合でも書式設定されます。 GetSerial 自体は Exists をチェックしません。

## 動作

- エイリアス名は、現在のスクリプト/クライアントの状態から読み取られます。保存された文字列 serial は、その後エイリアスが別のオブジェクトを指した場合でも、自動的には変更されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetSerial

オブジェクト名を serial に解決し、serial を hex 文字列としてフォーマットします。エイリアス名は、現在のスクリプト/クライアントの状態から読み取られます。保存された文字列 serial は、エイリアスがその後別のオブジェクトを指す場合でも、自動的には変更されません。

```csharp
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetSerial`.

#### 2. GetSerial

`GetSerial` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetSerial`.

外部コマンドの結果: "0x40001234" 形式の String - 一意の serial/ID オブジェクト、0x の後に hex の 8 桁。未解決の名前は "0x00000000" によって指定されます。これはtypeではありません。数値テキストは、そのようなオブジェクトがロードされていない場合でも書式設定されます。 GetSerial 自体は Exists をチェックしません。


## 使用例

### ID あなたのキャラクターを入手

```vb
# ID あなたのキャラクターを入手
#
# オブジェクト名を serial に解決し、serial を hex 文字列としてフォーマットします。
#
# "0x40001234" 形式の String は、0x の後に hex の 8 桁が続く一意の serial/ID オブジェクトです。未解決の名前は "0x00000000"
# によって指定されます。これはtypeではありません。数値テキストは、そのようなオブジェクトがロードされていない場合でも書式設定されます。 GetSerial 自体は Exists
# をチェックしません。

SUB Main()
    # パラメータはありません。self が選択されています。
    # serial - hex 文字列。値 0x00000000 は、serial 文字が存在しないことを意味します。

    # パラメータはありません。self が選択されています。
    VAR serial = UO.GetSerial()
    UO.Print(serial)
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません。self が選択されています。
- serial - hex 文字列。値 0x00000000 は、serial 文字が存在しないことを意味します。

### 自分で選んだ姓を使用するのが安全です

```vb
# 自分で選んだ姓を使用するのが安全です
#
# オブジェクト名を serial に解決し、serial を hex 文字列としてフォーマットします。
#
# "0x40001234" 形式の String は、0x の後に hex の 8 桁が続く一意の serial/ID オブジェクトです。未解決の名前は "0x00000000"
# によって指定されます。これはtypeではありません。数値テキストは、そのようなオブジェクトがロードされていない場合でも書式設定されます。 GetSerial 自体は Exists
# をチェックしません。

SUB Main()
    # id="lasttarget" は最後のターゲットの serial に解決されます。
    # Exists はオブジェクトの存在を確認し、GetName はクライアントに知られているその名前を読み取ります。

    # id="lasttarget" は最後のターゲットの serial に解決されます。
    VAR serial = UO.GetSerial('lasttarget')
    IF UO.Exists(serial) THEN
        UO.Print(UO.GetName(serial))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- id="lasttarget" は最後のターゲットの serial に解決されます。
- Exists はオブジェクトの存在を確認し、GetName はクライアントに知られているその名前を読み取ります。

### 数値表現を比較する

```vb
# 数値表現を比較する
#
# オブジェクト名を serial に解決し、serial を hex 文字列としてフォーマットします。
#
# "0x40001234" 形式の String は、0x の後に hex の 8 桁が続く一意の serial/ID オブジェクトです。未解決の名前は "0x00000000"
# によって指定されます。これはtypeではありません。数値テキストは、そのようなオブジェクトがロードされていない場合でも書式設定されます。 GetSerial 自体は Exists
# をチェックしません。

SUB Main()
    # id は、10 進数の serial 1073746484 の文字列です。
    # 結果の 0x40001234 は書式設定を示します。これは数値の一例であり、オブジェクトを作成するものではなく、その存在を保証するものでもありません。

    # id は、10 進数の serial 1073746484 の文字列です。
    VAR serial = UO.GetSerial('1073746484')
    UO.Print(serial)
END SUB
```

**パラメーターと実行の説明:**

- id は、10 進数の serial 1073746484 の文字列です。
- 結果の 0x40001234 は書式設定を示します。これは数値の一例であり、オブジェクトを作成するものではなく、その存在を保証するものでもありません。

---

[ru](API-UO-GetSerial) · [en](API-UO-GetSerial-en) · [uk](API-UO-GetSerial-uk) · [de](API-UO-GetSerial-de) · [fr](API-UO-GetSerial-fr) · [it](API-UO-GetSerial-it) · [es](API-UO-GetSerial-es) · [zh-tw](API-UO-GetSerial-zh-tw) · [ja](API-UO-GetSerial-ja) · [ko](API-UO-GetSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
