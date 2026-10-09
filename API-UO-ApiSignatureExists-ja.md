# UO.ApiSignatureExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ネイティブ名と引数の個数を確認します。

## 正確な構文

```text
UO.ApiSignatureExists(name:String, argumentCount:Integer) -> Integer
```

## パラメーター

- `name` — 必須 String：正確な登録名で、呼び出し式ではありません。大小文字と前後の空白を無視し、UO. は追加しません。空・不明は 0。自作プロシージャは対象外です。
- `argumentCount` — 必須 Integer：明示した省略可能引数を含む位置引数の総数。負数や未対応の個数は 0。値の型は確認しません。

## 戻り値

登録済みは Integer 1、それ以外は 0。TRUE/FALSE または 1/0 と比較できます。ゲーム物体、操作成功、サーバー許可を保証しません。

## 動作

- 大文字と小文字は区別しません。InjectionApi は接頭辞なしの Basic、InjectionApiUO は UO. 付きのゲーム呼び出しを登録します。古い短縮呼び出しには SC005 と登録済み UO. 名の候補が表示され、自動実行はされません。属性値にも UO. が必要です。ApiNameExists、ApiSignatureExists、ApiParameterExists は前後の空白を除き、接頭辞を補わず正確な登録名を検査します。サーバー状態ではなくメタデータの検査です。VB.NET のリフレクション演算子 GetType(TypeName) は未実装です。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ApiSignatureExists

指定された数の引数を使用して名前の登録をテストします。名前の大文字と小文字は重要ではありません。 InjectionApi はプレフィックスなしで Basic ライブラリを登録し、InjectionApiUO は UO を使用してゲーム呼び出しを登録します。古いショートコールでは、アナライザーは SC005 を出力し、登録された置換 UO を提案します。古い呼び出しが隠蔽されて実行されることはありません。キャラクターステータス値もUOが必要です。 ApiNameExists、ApiSignatureExists、および ApiParameterExists は、端の周囲のスペースを削除し、プレフィックスを追加せずに正確な登録名を確認します。これはメタデータのチェックであり、サーバーの状態ではありません。リフレクション演算子 VB.NET GetType(TypeName) はエンジンに実装されていません。

```csharp
public int ApiSignatureExists(string name, int argumentCount)
            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ApiSignatureExists`.

外部コマンドの結果: 登録が存在する場合は Integer 1、登録が存在しない場合は 0。 TRUE/FALSE または 1/0 との比較は許容されます。結果は、ゲーム オブジェクトの存在、アクションの成功、サーバーの解決を確認するものではありません。


## 使用例

### UO.ApiSignatureExists — 1

```vb
# UO.ApiSignatureExists — 1
#
# ネイティブ名と引数の個数を確認します。
#
# 登録済みは Integer 1、それ以外は 0。TRUE/FALSE または 1/0 と比較できます。ゲーム物体、操作成功、サーバー許可を保証しません。

SUB Main()
    # 例1は明示的な UO. ゲーム名を検査して 1 を返します。名前と必要な引数数は呼び出しに示されています。

    RETURN UO.ApiSignatureExists('UO.GetType',1)
END SUB
```

**パラメーターと実行の説明:**

- 例1は明示的な UO. ゲーム名を検査して 1 を返します。名前と必要な引数数は呼び出しに示されています。

### UO.ApiSignatureExists — 2

```vb
# UO.ApiSignatureExists — 2
#
# ネイティブ名と引数の個数を確認します。
#
# 登録済みは Integer 1、それ以外は 0。TRUE/FALSE または 1/0 と比較できます。ゲーム物体、操作成功、サーバー許可を保証しません。

SUB Main()
    # 例2は Basic またはセレクターを検査します。Int(value) はあり、Int() はなく、backpack はセレクターです。結果は 1 または "1:0"。

    RETURN CStr(UO.ApiSignatureExists('Int',1)) + ':' + CStr(UO.ApiSignatureExists('Int',0))
END SUB
```

**パラメーターと実行の説明:**

- 例2は Basic またはセレクターを検査します。Int(value) はあり、Int() はなく、backpack はセレクターです。結果は 1 または "1:0"。

### UO.ApiSignatureExists — 3

```vb
# UO.ApiSignatureExists — 3
#
# ネイティブ名と引数の個数を確認します。
#
# 登録済みは Integer 1、それ以外は 0。TRUE/FALSE または 1/0 と比較できます。ゲーム物体、操作成功、サーバー許可を保証しません。

SUB Main()
    # 例3は補助関数の全体を定義し、削除済み短名や未対応の引数数を有効な形と比較します。name、first、second、count は名前／個数をそのまま渡します。呼び出し検査は
    # 0、値検査は "0:1"。

    RETURN CheckForm('UO.GetType',0)
END SUB

FUNCTION CheckForm(name,count)
    RETURN UO.ApiSignatureExists(name,count)
END FUNCTION
```

**パラメーターと実行の説明:**

- 例3は補助関数の全体を定義し、削除済み短名や未対応の引数数を有効な形と比較します。name、first、second、count は名前／個数をそのまま渡します。呼び出し検査は 0、値検査は "0:1"。

---

[ru](API-UO-ApiSignatureExists) · [en](API-UO-ApiSignatureExists-en) · [uk](API-UO-ApiSignatureExists-uk) · [de](API-UO-ApiSignatureExists-de) · [fr](API-UO-ApiSignatureExists-fr) · [it](API-UO-ApiSignatureExists-it) · [es](API-UO-ApiSignatureExists-es) · [zh-tw](API-UO-ApiSignatureExists-zh-tw) · [ja](API-UO-ApiSignatureExists-ja) · [ko](API-UO-ApiSignatureExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
