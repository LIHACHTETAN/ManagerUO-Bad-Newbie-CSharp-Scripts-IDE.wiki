# UO.GetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

項目の数値 graphic または文字の body を読み取ります。

## 正確な構文

```text
UO.GetType(ObjID:Any) -> Any
```

## パラメーター

- `ObjID` — 必須 serial/ID ゲーム オブジェクトまたは文字列エイリアス "self"、"backpack"、"lasttarget"、または名前 AddObject。これは、graphic/type や Basic のような名前ではありません。自分自身を読み取るには、明示的に "self" を渡します。引数のない形式は存在しません。

## 戻り値

Integer - アイテムの graphic/type、またはキャラクターの body。たとえば、ゴールドの場合は 0x0EED (3821)。オブジェクトが見つからない場合は、値 0 が返されます。 GetType は、serial またはテキスト "0x…" を返しません。文字列形式は GetGraphic で与えられます。

## 動作

- このコマンドはクライアントのローカル データを読み取ります。 target は送信されず、サーバー上のオブジェクトも変更されません。
- 数値 0 は有効なデータ値である可能性があります。オブジェクトの存在をプロパティの値だけでなく、Exists(serial) によってチェックします。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

項目の数値 graphic または文字の body を読み取ります。

登録フォーム:
```text
UO.GetType(ObjID:Any) -> Any
```

このコマンドはクライアントのローカル データを読み取ります。 target は送信されず、サーバー上のオブジェクトも変更されません。

テストされたフラグメント C#:
```csharp
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetGraphics

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

数値 0 は有効なデータ値である可能性があります。オブジェクトの存在をプロパティの値だけでなく、Exists(serial) によってチェックします。

テストされたフラグメント C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGraphics`.

Integer - アイテムの graphic/type、またはキャラクターの body。たとえば、ゴールドの場合は 0x0EED (3821)。オブジェクトが見つからない場合は、値 0 が返されます。 GetType は、serial またはテキスト "0x…" を返しません。文字列形式は GetGraphic で与えられます。


## 使用例

### 数値 type を定数と比較します

```vb
# 数値 type を定数と比較します
#
# 項目の数値 graphic または文字の body を読み取ります。
#
# Integer - アイテムの graphic/type、またはキャラクターの body。たとえば、ゴールドの場合は 0x0EED (3821)。
# オブジェクトが見つからない場合は、値 0 が返されます。 GetType は、serial またはテキスト "0x…" を返しません。
# 文字列形式は GetGraphic で与えられます。

SUB Main()
    # ObjID="lastobject" - 特定のオブジェクトのエイリアス。
    # 0x0EED は graphic の番号です。比較では、そのような serial を持つオブジェクトは検索されません。

    VAR graphic = UO.GetType('lastobject')
    IF graphic = 0x0EED THEN
        UO.Print('Gold graphic')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ObjID="lastobject" - 特定のオブジェクトのエイリアス。
- 0x0EED は graphic の番号です。比較では、そのような serial を持つオブジェクトは検索されません。

### 自分だけのバックパック type を手に入れましょう

```vb
# 自分だけのバックパック type を手に入れましょう
#
# 項目の数値 graphic または文字の body を読み取ります。
#
# Integer - アイテムの graphic/type、またはキャラクターの body。たとえば、ゴールドの場合は 0x0EED (3821)。
# オブジェクトが見つからない場合は、値 0 が返されます。 GetType は、serial またはテキスト "0x…" を返しません。
# 文字列形式は GetGraphic で与えられます。

SUB Main()
    # ObjID="backpack" - 現在のバックパック。
    # CStr は、返された数値を出力用にフォーマットします。

    VAR graphic = UO.GetType('backpack')
    UO.Print('Backpack type: ' + CStr(graphic))
END SUB
```

**パラメーターと実行の説明:**

- ObjID="backpack" - 現在のバックパック。
- CStr は、返された数値を出力用にフォーマットします。

### type を読み取る前にオブジェクトの存在を確認してください

```vb
# type を読み取る前にオブジェクトの存在を確認してください
#
# 項目の数値 graphic または文字の body を読み取ります。
#
# Integer - アイテムの graphic/type、またはキャラクターの body。たとえば、ゴールドの場合は 0x0EED (3821)。
# オブジェクトが見つからない場合は、値 0 が返されます。 GetType は、serial またはテキスト "0x…" を返しません。
# 文字列形式は GetGraphic で与えられます。

SUB Main()
    # 空の文字列 FindType は、Exists の前にチェックされます。
    # Exists はブール値 1/0 を返します。 GetType は数値 graphic を返します。

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.Exists(item) THEN
            UO.Print('Type: ' + CStr(UO.GetType(item)))
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 空の文字列 FindType は、Exists の前にチェックされます。
- Exists はブール値 1/0 を返します。 GetType は数値 graphic を返します。

---

[ru](API-UO-GetType) · [en](API-UO-GetType-en) · [uk](API-UO-GetType-uk) · [de](API-UO-GetType-de) · [fr](API-UO-GetType-fr) · [it](API-UO-GetType-it) · [es](API-UO-GetType-es) · [zh-tw](API-UO-GetType-zh-tw) · [ja](API-UO-GetType-ja) · [ko](API-UO-GetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
