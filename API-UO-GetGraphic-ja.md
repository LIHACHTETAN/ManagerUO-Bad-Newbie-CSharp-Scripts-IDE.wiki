# UO.GetGraphic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

項目の graphic または文字の body を読み取り、16 進数のテキストで返します。

## 正確な構文

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:Integer) -> String
UO.GetGraphic(id:String) -> String
```

## パラメーター

- `id` — 特定のオブジェクトの Serial、または解決可能なエイリアス ("self"、"backpack"、"lasttarget"、または保存された名前 AddObject など)。 Graphic/typeはここでは送信されません。引数のない形式では self を使用します。

## 戻り値

"0x0EED" 形式の String - グラフィカル type/body オブジェクト。これは固有の ID/serial ではありません。不明なオブジェクトの場合、bridge は、"0x0000" としてフォーマットされる graphic 0 を返します。このコマンドは true/false を返しません。

## 動作

- このコマンドはクライアントのローカル データを読み取ります。 target は送信されず、サーバー上のオブジェクトも変更されません。
- 数値 0 は有効なデータ値である可能性があります。オブジェクトの存在をプロパティの値だけでなく、Exists(serial) によってチェックします。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetGraphics

項目の graphic または文字の body を読み取り、16 進数のテキストで返します。このコマンドはクライアントのローカル データを読み取ります。 target は送信されず、サーバー上のオブジェクトも変更されません。数値 0 は有効なデータ値である可能性があります。プロパティの値だけでなく、Exists(serial) によってオブジェクトが存在しないことを確認します。

```csharp
public string GetGraphics() => GetGraphics(bridge.Self);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetGraphics`.

#### 2. GetGraphics

`GetGraphics` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetGraphics`.

#### 3. GetGraphics

`GetGraphics` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetGraphics` が呼び出されます。

```csharp
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetGraphics`.

#### 4. GetGraphics

`GetGraphics` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGraphics`.

外部コマンドの結果: "0x0EED" 形式の String - オブジェクトのグラフィカル type/body。これは固有の ID/serial ではありません。不明なオブジェクトの場合、bridge は、"0x0000" としてフォーマットされる graphic 0 を返します。このコマンドは true/false を返しません。


## 使用例

### 見つかったアイテムのtypeを確認してください

```vb
# 見つかったアイテムのtypeを確認してください
#
# 項目の graphic または文字の body を読み取り、16 進数のテキストで返します。
#
# "0x0EED" 形式の String - グラフィカル type/body オブジェクト。これは固有の ID/serial ではありません。不明なオブジェクトの場合、bridge
# は、"0x0000" としてフォーマットされる graphic 0 を返します。このコマンドは true/false を返しません。

SUB Main()
    # FindType は type ゴールドを受け取り、serial を返します。
    # GetGraphic(serial) はテキスト "0x0EED" を返します。変数 item と graphic は異なる意味を持ちます。

    # FindType は type ゴールドを受け取り、serial を返します。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetGraphic(item)
        UO.Print('Graphic: ' + graphic)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- FindType は type ゴールドを受け取り、serial を返します。
- GetGraphic(serial) はテキスト "0x0EED" を返します。変数 item と graphic は異なる意味を持ちます。

### あなたのキャラクターをbody読んでください

```vb
# あなたのキャラクターをbody読んでください
#
# 項目の graphic または文字の body を読み取り、16 進数のテキストで返します。
#
# "0x0EED" 形式の String - グラフィカル type/body オブジェクト。これは固有の ID/serial ではありません。不明なオブジェクトの場合、bridge
# は、"0x0000" としてフォーマットされる graphic 0 を返します。このコマンドは true/false を返しません。

SUB Main()
    # 引数のない形式では self を使用します。
    # body はキャラクターの登場コードであり、serial ではありません。

    # 引数のない形式では self を使用します。
    VAR body = UO.GetGraphic()
    UO.Print('Body graphic: ' + body)
END SUB
```

**パラメーターと実行の説明:**

- 引数のない形式では self を使用します。
- body はキャラクターの登場コードであり、serial ではありません。

### 読み取り graphic を新しい検索に渡します

```vb
# 読み取り graphic を新しい検索に渡します
#
# 項目の graphic または文字の body を読み取り、16 進数のテキストで返します。
#
# "0x0EED" 形式の String - グラフィカル type/body オブジェクト。これは固有の ID/serial ではありません。不明なオブジェクトの場合、bridge
# は、"0x0000" としてフォーマットされる graphic 0 を返します。このコマンドは true/false を返しません。

SUB Main()
    # lastobject - サンプル; graphic は文字列 hex であり、FindType は type として受け入れます。
    # -1 は任意の色を許可し、backpack は検索領域を指定します。 sameType は再び serial になります。

    # lastobject - サンプル; graphic は文字列 hex であり、FindType は type として受け入れます。
    VAR graphic = UO.GetGraphic('lastobject')
    VAR sameType = UO.FindType(graphic, -1, 'backpack')
    IF sameType <> '' THEN
        UO.Print('Matching serial: ' + sameType)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- lastobject - サンプル; graphic は文字列 hex であり、FindType は type として受け入れます。
- -1 は任意の色を許可し、backpack は検索領域を指定します。 sameType は再び serial になります。

---

[ru](API-UO-GetGraphic) · [en](API-UO-GetGraphic-en) · [uk](API-UO-GetGraphic-uk) · [de](API-UO-GetGraphic-de) · [fr](API-UO-GetGraphic-fr) · [it](API-UO-GetGraphic-it) · [es](API-UO-GetGraphic-es) · [zh-tw](API-UO-GetGraphic-zh-tw) · [ja](API-UO-GetGraphic-ja) · [ko](API-UO-GetGraphic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
