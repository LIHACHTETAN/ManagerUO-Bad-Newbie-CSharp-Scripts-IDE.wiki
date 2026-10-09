# UO.DropCheckCoord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

地面にアイテムをドロップするときの座標範囲チェックを読み取りまたは変更します。

## 正確な構文

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```

## パラメーター

- `value` — オプションの値: 0 は無効にし、ゼロ以外の Integer は有効にします。引数がない場合、状態は読み取られるだけです。

## 戻り値

Integer 0/1 - 可能な記録後の現在の状態。どちらの形式も数値を返します。

## 動作

- MoveItemChecked は、地面に割り当てられ、フラグがオンになっている場合、キャラクターから 2 セルを超える Chebyshev 距離 X/Y を拒否します。このチェックでは座標は変更されず、サーバーの転送許可もチェックされません。コンテナの割り当てはこのフラグに限定されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

地面にアイテムをドロップするときの座標範囲チェックを読み取りまたは変更します。 `DropCheckCoord` のステータスが読み取られるか変更されます。 MoveItemChecked は、地面に割り当てられ、フラグがオンになっている場合、キャラクターから 2 セルを超える Chebyshev 距離 X/Y を拒否します。このチェックでは座標は変更されず、サーバーの転送許可もチェックされません。コンテナの割り当てはこのフラグに限定されません。

```csharp
case "dropcheckcoord":
                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.DropCheckCoord);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンドの結果: Integer 0/1 - 可能な記録後の現在の状態。どちらの形式も数値を返します。


## 使用例

### 読み取りフラグ

```vb
# 読み取りフラグ
#
# 地面にアイテムをドロップするときの座標範囲チェックを読み取りまたは変更します。
#
# Integer 0/1 - 可能な記録後の現在の状態。どちらの形式も数値を返します。

SUB Main()
    # 読み取りは、現在の正規化された設定を返します。

    # 読み取りは、現在の正規化された設定を返します。
    VAR enabled = UO.DropCheckCoord()
    UO.Print(STR(enabled))
END SUB
```

**パラメーターと実行の説明:**

- 読み取りは、現在の正規化された設定を返します。

### 範囲保護を有効にする

```vb
# 範囲保護を有効にする
#
# 地面にアイテムをドロップするときの座標範囲チェックを読み取りまたは変更します。
#
# Integer 0/1 - 可能な記録後の現在の状態。どちらの形式も数値を返します。

SUB Main()
    # MoveItemChecked を介した地上転送は 2 マスに制限されるようになりました。

    # MoveItemChecked を介した地上転送は 2 マスに制限されるようになりました。
    VAR enabled = UO.DropCheckCoord(1)
    UO.Print(STR(enabled))
END SUB
```

**パラメーターと実行の説明:**

- MoveItemChecked を介した地上転送は 2 マスに制限されるようになりました。

### 設定を復元する

```vb
# 設定を復元する
#
# 地面にアイテムをドロップするときの座標範囲チェックを読み取りまたは変更します。
#
# Integer 0/1 - 可能な記録後の現在の状態。どちらの形式も数値を返します。

SUB Main()
    # 元の値が保存され、明示的に復元されます。

    # 元の値が保存され、明示的に復元されます。
    VAR old = UO.DropCheckCoord()
    VAR temporary = UO.DropCheckCoord(0)
    VAR restored = UO.DropCheckCoord(old)
END SUB
```

**パラメーターと実行の説明:**

- 元の値が保存され、明示的に復元されます。

---

[ru](API-UO-DropCheckCoord) · [en](API-UO-DropCheckCoord-en) · [uk](API-UO-DropCheckCoord-uk) · [de](API-UO-DropCheckCoord-de) · [fr](API-UO-DropCheckCoord-fr) · [it](API-UO-DropCheckCoord-it) · [es](API-UO-DropCheckCoord-es) · [zh-tw](API-UO-DropCheckCoord-zh-tw) · [ja](API-UO-DropCheckCoord-ja) · [ko](API-UO-DropCheckCoord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
