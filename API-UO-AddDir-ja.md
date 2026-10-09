# UO.AddDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

BASIC runtime 状態の legacy リスト `AddDir` に文字列エントリを追加します。現在の実装では、これは移動コマンドやキャラクターの方向の変更ではありません。

## 正確な構文

```text
UO.AddDir(directions:Any) -> Unit
```

## パラメーター

- `directions` — legacy リストに格納されている文字列。値の意味と形式は、それを使用する互換性のあるスクリプトによって異なります。

## 戻り値

`Unit`。追記した内容は動作確認ではありません。

## 動作

- 値は、現在の状態 runtime のリスト `AddDir` に追加されます。呼び出し自体はモーション パケットを送信せず、キャラクターを動かしません。また、このリストを読み取るための文書化されたパブリック getter もありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

BASIC runtime 状態の legacy リスト `AddDir` に文字列エントリを追加します。現在の実装では、これは移動コマンドやキャラクターの方向の変更ではありません。値は、現在の状態 runtime のリスト `AddDir` に追加されます。呼び出し自体はモーション パケットを送信せず、キャラクターを動かしません。また、このリストを読み取るための文書化されたパブリック getter もありません。

```csharp
case "adddir":
                case "addfindlist":
                case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

外部コマンド結果: `Unit`。追記した内容は動作確認ではありません。


## 使用例

### キャラクターを移動せずに、互換性のある legacy エントリとして方向を保存します。

```vb
# キャラクターを移動せずに、互換性のある legacy エントリとして方向を保存します。
#
# BASIC runtime 状態の legacy リスト `AddDir` に文字列エントリを追加します。現在の実装では、これは移動コマンドやキャラクターの方向の変更ではありません。
#
# `Unit`。追記した内容は動作確認ではありません。

SUB Main()
    # キャラクターを移動せずに、互換性のある legacy エントリとして方向を保存します。

    # キャラクターを移動せずに、互換性のある legacy エントリとして方向を保存します。
    UO.AddDir('E')
END SUB
```

**パラメーターと実行の説明:**

- キャラクターを移動せずに、互換性のある legacy エントリとして方向を保存します。

### 変数の値を legacy リスト AddDir に渡します。

```vb
# 変数の値を legacy リスト AddDir に渡します。
#
# BASIC runtime 状態の legacy リスト `AddDir` に文字列エントリを追加します。現在の実装では、これは移動コマンドやキャラクターの方向の変更ではありません。
#
# `Unit`。追記した内容は動作確認ではありません。

SUB Main()
    # 変数の値を legacy リスト AddDir に渡します。

    # 変数の値を legacy リスト AddDir に渡します。
    VAR directionEntry = 'north-east'
    UO.AddDir(directionEntry)
END SUB
```

**パラメーターと実行の説明:**

- 変数の値を legacy リスト AddDir に渡します。

### 呼び出しごとに、runtime 状態に別の文字列エントリが追加されます。

```vb
# 呼び出しごとに、runtime 状態に別の文字列エントリが追加されます。
#
# BASIC runtime 状態の legacy リスト `AddDir` に文字列エントリを追加します。現在の実装では、これは移動コマンドやキャラクターの方向の変更ではありません。
#
# `Unit`。追記した内容は動作確認ではありません。

SUB AddLegacyDirection(entry AS String)
    # 呼び出しごとに、runtime 状態に別の文字列エントリが追加されます。
    UO.AddDir(entry)
END SUB

SUB Main()
    # 呼び出しごとに、runtime 状態に別の文字列エントリが追加されます。
    # 補助プロシージャもモーション コマンドを送信しません。

    # 補助プロシージャもモーション コマンドを送信しません。
    AddLegacyDirection('W')
END SUB
```

**パラメーターと実行の説明:**

- 呼び出しごとに、runtime 状態に別の文字列エントリが追加されます。
- 補助プロシージャもモーション コマンドを送信しません。

---

[ru](API-UO-AddDir) · [en](API-UO-AddDir-en) · [uk](API-UO-AddDir-uk) · [de](API-UO-AddDir-de) · [fr](API-UO-AddDir-fr) · [it](API-UO-AddDir-it) · [es](API-UO-AddDir-es) · [zh-tw](API-UO-AddDir-zh-tw) · [ja](API-UO-AddDir-ja) · [ko](API-UO-AddDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
