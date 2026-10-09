# UO.ApiParameterExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

組み込み値またはオブジェクトセレクターの登録を確認します。

## 正確な構文

```text
UO.ApiParameterExists(name:String) -> Integer
```

## パラメーター

- `name` — 必須 String：正確な登録名で、呼び出し式ではありません。大小文字と前後の空白を無視し、UO. は追加しません。空・不明は 0。自作プロシージャは対象外です。

## 戻り値

登録済みは Integer 1、それ以外は 0。TRUE/FALSE または 1/0 と比較できます。ゲーム物体、操作成功、サーバー許可を保証しません。

## 動作

- 大文字と小文字は区別しません。InjectionApi は接頭辞なしの Basic、InjectionApiUO は UO. 付きのゲーム呼び出しを登録します。古い短縮呼び出しには SC005 と登録済み UO. 名の候補が表示され、自動実行はされません。属性値にも UO. が必要です。ApiNameExists、ApiSignatureExists、ApiParameterExists は前後の空白を除き、接頭辞を補わず正確な登録名を検査します。サーバー状態ではなくメタデータの検査です。VB.NET のリフレクション演算子 GetType(TypeName) は未実装です。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ApiParameterExists

値 runtime または名前付きオブジェクトが登録されているかどうかを確認します。名前の大文字と小文字は重要ではありません。 InjectionApi はプレフィックスなしで Basic ライブラリを登録し、InjectionApiUO は UO を使用してゲーム呼び出しを登録します。古いショートコールでは、アナライザーは SC005 を出力し、登録された置換 UO を提案します。古い呼び出しが隠蔽されて実行されることはありません。キャラクターステータス値もUOが必要です。 ApiNameExists、ApiSignatureExists、および ApiParameterExists は、端の周囲のスペースを削除し、プレフィックスを追加せずに正確な登録名を確認します。これはメタデータのチェックであり、サーバーの状態ではありません。リフレクション演算子 VB.NET GetType(TypeName) はエンジンに実装されていません。

```csharp
public int ApiParameterExists(string name)
        {
            string value = (name ?? string.Empty).Trim();
            if (value.Length == 0)
                return 0;

            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))
                return 1;

            return metadata.IntrinsicVariableExists(value) ? 1 : 0;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ApiParameterExists`.

外部コマンドの結果: 登録が存在する場合は Integer 1、登録が存在しない場合は 0。 TRUE/FALSE または 1/0 との比較は許容されます。結果は、ゲーム オブジェクトの存在、アクションの成功、サーバーの解決を確認するものではありません。


## 使用例

### UO.ApiParameterExists — 1

```vb
# UO.ApiParameterExists — 1
#
# 組み込み値またはオブジェクトセレクターの登録を確認します。
#
# 登録済みは Integer 1、それ以外は 0。TRUE/FALSE または 1/0 と比較できます。ゲーム物体、操作成功、サーバー許可を保証しません。

SUB Main()
    # 例1は明示的な UO. ゲーム名を検査して 1 を返します。名前と必要な引数数は呼び出しに示されています。

    RETURN UO.ApiParameterExists('UO.GetHP')
END SUB
```

**パラメーターと実行の説明:**

- 例1は明示的な UO. ゲーム名を検査して 1 を返します。名前と必要な引数数は呼び出しに示されています。

### UO.ApiParameterExists — 2

```vb
# UO.ApiParameterExists — 2
#
# 組み込み値またはオブジェクトセレクターの登録を確認します。
#
# 登録済みは Integer 1、それ以外は 0。TRUE/FALSE または 1/0 と比較できます。ゲーム物体、操作成功、サーバー許可を保証しません。

SUB Main()
    # 例2は Basic またはセレクターを検査します。Int(value) はあり、Int() はなく、backpack はセレクターです。結果は 1 または "1:0"。

    VAR name = 'backpack'
    RETURN UO.ApiParameterExists(name)
END SUB
```

**パラメーターと実行の説明:**

- 例2は Basic またはセレクターを検査します。Int(value) はあり、Int() はなく、backpack はセレクターです。結果は 1 または "1:0"。

### UO.ApiParameterExists — 3

```vb
# UO.ApiParameterExists — 3
#
# 組み込み値またはオブジェクトセレクターの登録を確認します。
#
# 登録済みは Integer 1、それ以外は 0。TRUE/FALSE または 1/0 と比較できます。ゲーム物体、操作成功、サーバー許可を保証しません。

SUB Main()
    # 例3は補助関数の全体を定義し、削除済み短名や未対応の引数数を有効な形と比較します。name、first、second、count は名前／個数をそのまま渡します。呼び出し検査は
    # 0、値検査は "0:1"。

    RETURN CompareNames('GetHP','UO.GetHP')
END SUB

FUNCTION CompareNames(first,second)
    RETURN CStr(UO.ApiParameterExists(first)) + ":" + CStr(UO.ApiParameterExists(second))
END FUNCTION
```

**パラメーターと実行の説明:**

- 例3は補助関数の全体を定義し、削除済み短名や未対応の引数数を有効な形と比較します。name、first、second、count は名前／個数をそのまま渡します。呼び出し検査は 0、値検査は "0:1"。

---

[ru](API-UO-ApiParameterExists) · [en](API-UO-ApiParameterExists-en) · [uk](API-UO-ApiParameterExists-uk) · [de](API-UO-ApiParameterExists-de) · [fr](API-UO-ApiParameterExists-fr) · [it](API-UO-ApiParameterExists-it) · [es](API-UO-ApiParameterExists-es) · [zh-tw](API-UO-ApiParameterExists-zh-tw) · [ja](API-UO-ApiParameterExists-ja) · [ko](API-UO-ApiParameterExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
