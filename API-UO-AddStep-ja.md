# UO.AddStep

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

渡された値を BASIC runtime 状態の legacy リスト `AddStep` に追加します。現在の実装では、呼び出しによってキャラクターが移動したり方向が変わったりすることはありません。

## 正確な構文

```text
UO.AddStep(directions:Any) -> Unit
```

## パラメーター

- `directions` — runtime がテキストに変換し、compatibility リスト `AddStep` に追加する値。方向自体は解釈できません。

## 戻り値

`Unit`。この呼び出しは値を返さず、移動を確認しません。

## 動作

- 各呼び出しでは、引数の文字列表現が現在の状態 runtime のリスト `AddStep` に追加されます。この legacy エントリはモーション コマンドを送信せず、現在の実装にはパブリック getter がありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

渡された値を BASIC runtime 状態の legacy リスト `AddStep` に追加します。現在の実装では、呼び出しによってキャラクターが移動したり方向が変わったりすることはありません。各呼び出しでは、引数の文字列表現が現在の状態 runtime のリスト `AddStep` に追加されます。この legacy エントリはモーション コマンドを送信せず、現在の実装ではパブリック getter を持ちません。

```csharp
case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

外部コマンド結果: `Unit`。この呼び出しは値を返さず、移動を確認しません。


## 使用例

### 値を legacy リストに書き込みます。キャラクターは動きません。

```vb
# 値を legacy リストに書き込みます。キャラクターは動きません。
#
# 渡された値を BASIC runtime 状態の legacy リスト `AddStep`
# に追加します。現在の実装では、呼び出しによってキャラクターが移動したり方向が変わったりすることはありません。
#
# `Unit`。この呼び出しは値を返さず、移動を確認しません。

SUB Main()
    # 値を legacy リストに書き込みます。キャラクターは動きません。

    # 値を legacy リストに書き込みます。キャラクターは動きません。
    UO.AddStep(2)
END SUB
```

**パラメーターと実行の説明:**

- 値を legacy リストに書き込みます。キャラクターは動きません。

### テキスト値を渡す: 指示として実行されるのではなく、レコードとして保存されます。

```vb
# テキスト値を渡す: 指示として実行されるのではなく、レコードとして保存されます。
#
# 渡された値を BASIC runtime 状態の legacy リスト `AddStep`
# に追加します。現在の実装では、呼び出しによってキャラクターが移動したり方向が変わったりすることはありません。
#
# `Unit`。この呼び出しは値を返さず、移動を確認しません。

SUB Main()
    # テキスト値を渡す: 指示として実行されるのではなく、レコードとして保存されます。

    # テキスト値を渡す: 指示として実行されるのではなく、レコードとして保存されます。
    VAR legacyValue = 'east'
    UO.AddStep(legacyValue)
END SUB
```

**パラメーターと実行の説明:**

- テキスト値を渡す: 指示として実行されるのではなく、レコードとして保存されます。

### 呼び出しごとに、現在の runtime の AddStep に個別のエントリが追加されます。

```vb
# 呼び出しごとに、現在の runtime の AddStep に個別のエントリが追加されます。
#
# 渡された値を BASIC runtime 状態の legacy リスト `AddStep`
# に追加します。現在の実装では、呼び出しによってキャラクターが移動したり方向が変わったりすることはありません。
#
# `Unit`。この呼び出しは値を返さず、移動を確認しません。

SUB Main()
    # 呼び出しごとに、現在の runtime の AddStep に個別のエントリが追加されます。

    # 呼び出しごとに、現在の runtime の AddStep に個別のエントリが追加されます。
    UO.AddStep(1)
    UO.AddStep(2)
END SUB
```

**パラメーターと実行の説明:**

- 呼び出しごとに、現在の runtime の AddStep に個別のエントリが追加されます。

---

[ru](API-UO-AddStep) · [en](API-UO-AddStep-en) · [uk](API-UO-AddStep-uk) · [de](API-UO-AddStep-de) · [fr](API-UO-AddStep-fr) · [it](API-UO-AddStep-it) · [es](API-UO-AddStep-es) · [zh-tw](API-UO-AddStep-zh-tw) · [ja](API-UO-AddStep-ja) · [ko](API-UO-AddStep-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
