# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

対話型クエリ target を使用せずにオブジェクト名を保存します。

## 正確な構文

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## パラメーター

- `name` — レコード名は runtime Objects で、変換すると String になります。
- `object` — オプションの serial/リンク。それがなければ、GetLastObject は保存されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- State.Objects.Set は名前エントリを置き換えます。引数が 1 つの形式では、LastTarget ではなく、最後に使用されたオブジェクトが使用されます。ワールド内のオブジェクトの存在は、このブランチによって個別にチェックされません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

対話型クエリ target を使用せずにオブジェクト名を保存します。この段階で、`GetLastObject` が呼び出されます。 `Objects` のステータスが読み取られるか変更されます。 State.Objects.Set は名前エントリを置き換えます。引数が 1 つの形式では、LastTarget ではなく、最後に使用されたオブジェクトが使用されます。ワールド内のオブジェクトの存在は、このブランチによって個別にチェックされません。

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

`GetLastObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLastObject`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 最後のオブジェクトを保存する

```vb
# 最後のオブジェクトを保存する
#
# 対話型クエリ target を使用せずにオブジェクト名を保存します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 現在のLastObjectに名前が付けられています。

    # 現在のLastObjectに名前が付けられています。
    UO.EasyObject('last-used')
END SUB
```

**パラメーターと実行の説明:**

- 現在のLastObjectに名前が付けられています。

### 自分を救ってください

```vb
# 自分を救ってください
#
# 対話型クエリ target を使用せずにオブジェクト名を保存します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 2 つの引数の形式では、渡された serial が保持されます。

    # 2 つの引数の形式では、渡された serial が保持されます。
    UO.EasyObject('me',UO.Self())
END SUB
```

**パラメーターと実行の説明:**

- 2 つの引数の形式では、渡された serial が保持されます。

### 一時エントリの削除

```vb
# 一時エントリの削除
#
# 対話型クエリ target を使用せずにオブジェクト名を保存します。
#
# Unit - 戻り値はありません。

SUB Main()
    # Forget は、保存された名前の関連付けのみを削除します。

    # Forget は、保存された名前の関連付けのみを削除します。
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**パラメーターと実行の説明:**

- Forget は、保存された名前の関連付けのみを削除します。

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
