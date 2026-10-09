# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

hue オブジェクトを読み取り、16 進文字列としてフォーマットします。

## 正確な構文

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## パラメーター

- `id` — graphic/type ではなく、Serial/ID オブジェクト。番号、hex 文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

## 戻り値

"0x0481" - hue/カラーコードの形式の String、0x の後に hex の 4 桁。オブジェクトが見つからない場合は、"0x0000" が返されます。未塗装のアイテムでも同じコードが発生します。 graphic/typeやserial独自のカラーではありません。

## 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetColor

hue オブジェクトを読み取り、16 進文字列としてフォーマットします。クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Existsと特定のアクションの条件を確認してください。

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetColor`.

#### 2. GetColor

`GetColor` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetColor` が呼び出されます。

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetColor`.

#### 3. GetColor

`GetColor` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetColor`.

外部コマンドの結果: "0x0481" - hue/カラーコードの形式の String、0x の後に hex の 4 桁。オブジェクトが見つからない場合は、"0x0000" が返されます。未塗装のアイテムでも同じコードが発生します。 graphic/typeやserial独自のカラーではありません。


## 使用例

### 最後のアイテムの色を調べる

```vb
# 最後のアイテムの色を調べる
#
# hue オブジェクトを読み取り、16 進文字列としてフォーマットします。
#
# "0x0481" - hue/カラーコードの形式の String、0x の後に hex の 4 桁。オブジェクトが見つからない場合は、"0x0000"
# が返されます。未塗装のアイテムでも同じコードが発生します。 graphic/typeやserial独自のカラーではありません。

SUB Main()
    # id=lastobject - 最後に使用されたオブジェクト。
    # 結果はすでに hex 文字列になっており、Int2Hex は必要ありません。

    # id=lastobject - 最後に使用されたオブジェクト。
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**パラメーターと実行の説明:**

- id=lastobject - 最後に使用されたオブジェクト。
- 結果はすでに hex 文字列になっており、Int2Hex は必要ありません。

### 同じ色の物体を探す

```vb
# 同じ色の物体を探す
#
# hue オブジェクトを読み取り、16 進文字列としてフォーマットします。
#
# "0x0481" - hue/カラーコードの形式の String、0x の後に hex の 4 桁。オブジェクトが見つからない場合は、"0x0000"
# が返されます。未塗装のアイテムでも同じコードが発生します。 graphic/typeやserial独自のカラーではありません。

SUB Main()
    # type と hue はサンプルの異なる特性です。 FindType は両方の hex 表現を受け入れます。
    # match - serial または空の文字列が見つかりました。色はtypeに代わるものではありません。

    # type と hue はサンプルの異なる特性です。 FindType は両方の hex 表現を受け入れます。
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- type と hue はサンプルの異なる特性です。 FindType は両方の hex 表現を受け入れます。
- match - serial または空の文字列が見つかりました。色はtypeに代わるものではありません。

### 比較のために hue を整数に変換します

```vb
# 比較のために hue を整数に変換します
#
# hue オブジェクトを読み取り、16 進文字列としてフォーマットします。
#
# "0x0481" - hue/カラーコードの形式の String、0x の後に hex の 4 桁。オブジェクトが見つからない場合は、"0x0000"
# が返されます。未塗装のアイテムでも同じコードが発生します。 graphic/typeやserial独自のカラーではありません。

SUB Main()
    # GetColor は self を読み取ります。 Hex2Int は、hex テキストを Integer に変換します。
    # null hue は、それ自体では、そのキャラクターがワールドに存在するかどうかを示しません。

    # GetColor は self を読み取ります。 Hex2Int は、hex テキストを Integer に変換します。
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetColor は self を読み取ります。 Hex2Int は、hex テキストを Integer に変換します。
- null hue は、それ自体では、そのキャラクターがワールドに存在するかどうかを示しません。

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
