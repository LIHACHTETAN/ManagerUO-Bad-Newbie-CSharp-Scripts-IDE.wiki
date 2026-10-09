# UO.FindType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの hex-string serial です。空の文字列は一致しないことを意味します。チーム自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。

## 正確な構文

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
```

## パラメーター

- `type` — 項目の 1 つの graphic または文字の body: 整数または数値文字列。 0x0EED - ゴールド; 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。 type 0x0190 には 0x0191 は含まれません。男女両方のキャラクターのリストについては、GetMobiles を body="0x0190|0x0191" とともに使用します。マスクはこの単一の引数 FindType には渡されません。負の値または 0xFFFF を指定すると、タイプ フィルターが削除されます。
- `color` — Hue/color: 整数または数値文字列。 -1 または 0xFFFF は任意の色を意味します。 0 - 具体的には hue 0。 2 つの引数形式の特徴: 2 番目の位置の "ground"、"backpack"、"my" 行は、色の代わりに検索領域を選択します。 "my" は、ロードされたサブコンテナのバイパスを有効にします。
- `container` — 検索エリア: "ground" - 世界、"backpack" - バックパックの最上位、"my" - 短い形式でロードされたサブコンテナを備えたバックパック。コンテナの serial または保存されたオブジェクト名を渡すこともできます。コンテナは自動的には開きません。引数の拡張形式 7 ～ 14 は、指定されたコンテナーの内容を直接反復し、recursive フラグを持ちません。
- `range` — 4 つの引数形式の 4 番目の引数: セル内の距離。負の値の場合は、一般的な FindDistance 設定が使用されます。 0 は、同じセル上の一致のみを残します。コンテナ内のアイテムの場合、ワールド内でのコンテナの位置が考慮されます。
- `distance` — 5 つの引数の形式での、位置 4 のセル内の距離。 -1 は FindDistance を使用します。 0 以上の数値は、明示的な制限を設定します。これはルートの長さではなく、検索半径です。
- `recursive` — 5 つの引数の形式の 5 番目の引数のみ: 1/TRUE - ロードされたサブコンテナも検索します。 0/FALSE - 最上位のみ。これはnotorietyではありません。 6 引数形式に切り替えると、5 の位置の意味が変わります。
- `notoriety` — 引数形式 6 ～ 14 内の 5 の位置。キャラクター評判: 0 unknown、1 innocent、2 ally、3 attackable、4 criminal、5 enemy、6 murderer、 7 invulnerable。数値、文字列 "3|6"、または値の配列を渡すことができます。 -1、0xFFFF、または "any" はフィルターを無効にします。フィルターがアクティブな場合、項目は除外されます。これらの項目には notoriety がありません。
- `nearest` — 位置 6: 1/TRUE - 最も近い適切な文字を選択し、拡張形式では 7 ～ 14 - 許可されたタイプの最も近い候補を選択します。距離が等しい場合は、serial が使用されます。 0/FALSE は検索順序を保持します。 6 引数形式では、項目の検索を進めるときに通常の項目検索順序が使用されます。
- `maxZ` — 位置 7: Z と自キャラの絶対高低差の最大値。 0 - 同じ高さ。 -1 は FindVertical を受け取ります。コンテナ内のアイテムについては、コンテナの高さがチェックされます。階数ではありません。
- `mobileOnly` — ポジション 8: 1/TRUE - キャラクターとモブのみを残します。 0/FALSE - アイテムも許可します。引数がない場合は、FALSE。
- `itemOnly` — 位置 9: 1/TRUE - アイテムのみを残します。 0/FALSE - 文字も許可されます。欠落している場合は、FALSE。 mobileOnly=TRUE と itemOnly=TRUE を同時に実行すると、空の結果が得られます。
- `includeIgnored` — 位置 10: 1/TRUE - IgnoreList からのオブジェクトを許可します。 0/FALSE - それらを除外します。デフォルトはFALSE。 IgnoreList コマンド自体は変更されません。
- `includeSelf` — 11 のポジション: 1/TRUE - mobile 候補の中から独自のキャラクターを許可します。 0/FALSE - 削除します。デフォルトはFALSE。アイテムには影響しません。
- `aliveOnly` — 位置 12: 1/TRUE - 死亡したキャラクターを除外します。 0/FALSE - 両方の状態を許可します。デフォルトはFALSE。このフィルターはアイテムの健全性をチェックしません。
- `visibleOnly` — ポジション 13: 1/TRUE - IsVisible の肯定的なチェックが必要です。 0/FALSE - 使用しないでください。デフォルトはFALSE。このコマンドは依然として、クライアントに既知のオブジェクトに対してのみ機能します。
- `nameMask` — 位置 14: 名前のテキスト部分。大文字と小文字は区別されません。文字列 "orc|troll" では、2 つの一致のいずれかが許可されます。区切り文字にはカンマやセミコロンも使用できます。空の文字列 "any" または "-1" はフィルターを削除します。これは部分文字列検索であり、正規表現や * を使用したマスクではありません。引数が欠落している場合、フィルターは無効になります。

## 戻り値

String: たとえば、"0x40001234"。何も見つからない場合 - ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。

## 動作

- 1 ～ 14 引数を含むフォームがありますが、これは任意にスキップされたパラメータを持つ 1 つの長い署名ではありません。正確な構文行を選択します。引数は位置的に渡されます。
- フォーム 1 ～ 5 は通常の検索を使用し、FindItem/FindCount/結果リストを更新します。 6 ～ 14 フォームの場合は、返された文字列を直接使用します。文字フィルタリングは別の方法で行われ、これらの共有値の更新は保証されません。
- 短い形式の場合、デフォルトでは、再帰なしで、ワールド、任意の色、距離 FindDistance が検索されます。 "my" というラインは、サブコンテナを備えたバックパックの特別な短縮形です。
- 引数が 6 つの形式では、まず一致する文字を探します。 notoriety フィルターと適切な文字がない場合でも、オブジェクトの検索は可能です。フォーム 7 ～ 14 は、許可された候補を結合し、追加のフィルターを適用します。
- 引数が 5 つから 6 つになった点は特に重要です。recursive は notoriety になり、nearest は 6 番目の引数になります。 5 の位置にある値 1 は、再帰的走査ではなく、innocent を意味します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. FindType

クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。 The result is hex-string serial of the selected object;空の文字列は一致しないことを意味します。チーム自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。 There are forms with 1–14 arguments, but this is not one long signature with randomly skipped parameters.正確な構文行を選択します。引数は位置的に渡されます。 Forms 1–5 use normal search and update FindItem/FindCount/result list. 6 ～ 14 フォームの場合は、返された文字列を直接使用します。文字フィルタリングは別の方法で行われ、これらの共有値の更新は保証されません。短い形式の場合、デフォルトでは、再帰なしで、ワールド、任意の色、距離 FindDistance が検索されます。 "my" というラインは、サブコンテナを備えたバックパックの特別な短縮形です。引数が 6 つの形式では、まず一致する文字を探します。 In the absence of the notoriety filter and a suitable character, searching for objects is possible. Forms 7–14 combine allowed candidates and apply additional filters.引数の数が 5 から 6 に変更されたことは特に重要です。recursive は notoriety に置き換えられ、nearest が 6 番目の引数になります。 The value 1 at position 5 then means innocent, not a recursive traversal.

```csharp
public string FindType(InjectionValue type)
            => FindType(ResolveType(type));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 2. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string FindType(int type)
            => FindType(type, -1, -1);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 3. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string FindType(InjectionValue type, InjectionValue color)
        {
            if (color.Kind == InjectionValueKind.String
                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))
            {
                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 4. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`FindType` が呼び出されます。

```csharp
return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }

        private void RegisterCompactSearchApi(Metadata targetMetadata)
        {
            RegisterClassMaskApi(targetMetadata);
            // FindNotoriety(type, notoriety [, distance [, nearest [, maxZ [, color [, container]]]]])
            for (int arity = 2; arity <= 7; arity++)
            {
                int capturedArity = arity;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 5. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 6. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 7. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 8. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 9. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`FindType` が呼び出されます。

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 10. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`FindType` が呼び出されます。

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 11. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 12. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`FindType` が呼び出されます。

```csharp
public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindType`.

#### 13. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 14. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 15. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 16. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
            // for Stealth compatibility calls (FindTypeEx/CountEx/etc.).
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 17. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
            // notoriety/nearest search remains available in the six-argument overload.
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 5, values =>
                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4])),
                new[] { "type", "color", "container", "distance", "recursive" },
                CompactRoute("FindType", new[] { "type", "color", "container", "distance", "recursive" }, 5,
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 18. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
                InjectionValueKind.String));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 6, values =>
                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5]),
                new[] { "type", "color", "container", "distance", "notoriety", "nearest" },
                CompactRoute("CompactFindType", new[] { "type", "color", "container", "distance", "notoriety", "nearest" }, 6,
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 19. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
                string[] names = { "type", "color", "container", "distance", "notoriety", "nearest", "maxZ", "mobileOnly", "itemOnly", "includeIgnored", "includeSelf", "aliveOnly", "visibleOnly", "nameMask" };
                metadata.Add(new NativeSubrutineDefinition("UO.FindType", capturedArity,
                    values => CompactFindTypeExtended(values), names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactFindTypeExtended", names, capturedArity,
                        "BRIDGE CONTRACT -> IApiBridge.GetMobiles",
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 20. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `IgnoreTypeLists`、`SelectedIgnoreList`のステータスを読み取りまたは変更します。

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `FindType`.

外部コマンドの結果: String: たとえば、"0x40001234"。何も見つからない場合 - ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。


## 使用例

### バックパックの最上位でゴールドを見つけ、結果の不足を処理します

```vb
# バックパックの最上位でゴールドを見つけ、結果の不足を処理します
#
# クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの
# hex-string serial です。空の文字列は一致しないことを意味します。チーム自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。
#
# String: たとえば、"0x40001234"。何も見つからない場合 -
# ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。

SUB Main()
    # 1: type=0x0EED - 金を探しています。
    # 2: color=-1 - 任意の hue。
    # 3: container="backpack" - バックパックの直接の内容のみ。
    # gold は文字列 serial を受け取ります。 gold="" チェックは、オブジェクトの不在と見つかったオブジェクトを区別します。 Info(gold)
    # は情報を表示します。金は動かない。

    # 1: type=0x0EED - 金を探しています。
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1: type=0x0EED - 金を探しています。
- 2: color=-1 - 任意の hue。
- 3: container="backpack" - バックパックの直接の内容のみ。
- gold は文字列 serial を受け取ります。 gold="" チェックは、オブジェクトの不在と見つかったオブジェクトを区別します。 Info(gold) は情報を表示します。金は動かない。

### ロードされたバックパックバッグ内のアイテムを再帰的に検索します

```vb
# ロードされたバックパックバッグ内のアイテムを再帰的に検索します
#
# クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの
# hex-string serial です。空の文字列は一致しないことを意味します。チーム自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。
#
# String: たとえば、"0x40001234"。何も見つからない場合 -
# ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。

SUB Main()
    # 1: wantedType には graphic 0x0EED が含まれます。
    # 2: -1 はカラーフィルターを取り外します。
    # 3: "backpack" はルート コンテナを選択します。
    # 4: -1 は現在の FindDistance を使用します。
    # 5: recursive=1 はサブコンテナのトラバーサルを有効にします。これは 5 つの引数の形式です。サーバーがまだ送信していない閉じたバッグの内容は、この方法ではロードされません。
    # AddObject は、結果を確認した後のみ、見つかった serial を found_gold という名前で保存します。

    # 1: wantedType には graphic 0x0EED が含まれます。
    VAR wantedType = 0x0EED
    VAR recursive = 1
    VAR found = UO.FindType(wantedType, -1, 'backpack', -1, recursive)
    IF found <> '' THEN
        UO.AddObject('found_gold', found)
        UO.Print('Saved object: ' + found)
    ELSE
        UO.Print('No matching item in loaded containers')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1: wantedType には graphic 0x0EED が含まれます。
- 2: -1 はカラーフィルターを取り外します。
- 3: "backpack" はルート コンテナを選択します。
- 4: -1 は現在の FindDistance を使用します。
- 5: recursive=1 はサブコンテナのトラバーサルを有効にします。これは 5 つの引数の形式です。サーバーがまだ送信していない閉じたバッグの内容は、この方法ではロードされません。
- AddObject は、結果を確認した後のみ、見つかった serial を found_gold という名前で保存します。

### 2 つの評判のいずれかに最も近いキャラクターを見つけます

```vb
# 2 つの評判のいずれかに最も近いキャラクターを見つけます
#
# クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの
# hex-string serial です。空の文字列は一致しないことを意味します。チーム自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。
#
# String: たとえば、"0x40001234"。何も見つからない場合 -
# ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。

SUB Main()
    # 1: body=-1 は、任意の body を許可します。
    # 2: color=-1 は任意の色を許可します。
    # 3: "ground" はロードされたワールド オブジェクトを意味します。
    # 4: radius=10 は、距離を 10 セルに制限します。
    # 5: reputation="3|6" - attackable または murderer。これはrecursiveではなくnotorietyです。
    # 6: nearest=1 は、最も近いものを選択するように求めます。レピュテーション フィルターでは項目が除外されます。この例は情報を表示するだけであり、ターゲットを攻撃しません。

    # 1: body=-1 は、任意の body を許可します。
    VAR body = -1
    VAR radius = 10
    VAR reputation = '3|6'
    VAR nearest = 1
    VAR found = UO.FindType(body, -1, 'ground', radius, reputation, nearest)
    IF found <> '' THEN
        UO.Print('Matching mobile: ' + found)
        UO.Info(found)
    ELSE
        UO.Print('No matching mobile within the radius')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1: body=-1 は、任意の body を許可します。
- 2: color=-1 は任意の色を許可します。
- 3: "ground" はロードされたワールド オブジェクトを意味します。
- 4: radius=10 は、距離を 10 セルに制限します。
- 5: reputation="3|6" - attackable または murderer。これはrecursiveではなくnotorietyです。
- 6: nearest=1 は、最も近いものを選択するように求めます。レピュテーション フィルターでは項目が除外されます。この例は情報を表示するだけであり、ターゲットを攻撃しません。

### 14 個のパラメータすべて: 適切な名前が付いた生きた可視Mob

```vb
# 14 個のパラメータすべて: 適切な名前が付いた生きた可視Mob
#
# クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの
# hex-string serial です。空の文字列は一致しないことを意味します。チーム自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。
#
# String: たとえば、"0x40001234"。何も見つからない場合 -
# ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。

SUB Main()
    # 1 body=-1、2 hue=-1は種類、色に制限はありません。
    # 3 scope="ground" - 世界中で検索します。 4 radius=5 - 5 セル以内。
    # 5 reputation=-1 は任意の notoriety を許可します。 6 nearest=1 は最も近いものを選択します。
    # 7 maxZ=16 では、最大 16 単位の絶対高低差が許可されます。
    # 8 mobileOnly=1 は項目を除外します。 9 itemOnly=0 は暴徒を禁止しません。
    # 10 includeIgnored=0 は、IgnoreList の効果を保持します。
    # 11 includeSelf=0 は彼のキャラクターを除外します。
    # 12 aliveOnly=1 および 13 visibleOnly=1 は、表示されている候補を生かしたままにします。
    # 14 names="orc|troll" には、クライアントがすでに知っている名前の部分文字列 orc または troll が必要です。すべてのフィルターは同時に実行する必要があります。

    # 1 body=-1、2 hue=-1は種類、色に制限はありません。
    VAR body = -1
    VAR hue = -1
    VAR scope = 'ground'
    VAR radius = 5
    VAR reputation = -1
    VAR nearest = 1
    VAR maxZ = 16
    VAR mobileOnly = 1
    VAR itemOnly = 0
    VAR includeIgnored = 0
    VAR includeSelf = 0
    VAR aliveOnly = 1
    VAR visibleOnly = 1
    VAR names = 'orc|troll'
    VAR found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names)
    IF found = '' THEN
        UO.Print('No loaded mobile satisfies every filter')
    ELSE
        UO.Print('Selected serial: ' + found)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1 body=-1、2 hue=-1は種類、色に制限はありません。
- 3 scope="ground" - 世界中で検索します。 4 radius=5 - 5 セル以内。
- 5 reputation=-1 は任意の notoriety を許可します。 6 nearest=1 は最も近いものを選択します。
- 7 maxZ=16 では、最大 16 単位の絶対高低差が許可されます。
- 8 mobileOnly=1 は項目を除外します。 9 itemOnly=0 は暴徒を禁止しません。
- 10 includeIgnored=0 は、IgnoreList の効果を保持します。
- 11 includeSelf=0 は彼のキャラクターを除外します。
- 12 aliveOnly=1 および 13 visibleOnly=1 は、表示されている候補を生かしたままにします。
- 14 names="orc|troll" には、クライアントがすでに知っている名前の部分文字列 orc または troll が必要です。すべてのフィルターは同時に実行する必要があります。

### バックパック検索の短縮形

```vb
# バックパック検索の短縮形
#
# クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの
# hex-string serial です。空の文字列は一致しないことを意味します。チーム自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。
#
# String: たとえば、"0x40001234"。何も見つからない場合 -
# ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。

SUB Main()
    # 1 wantedType=0x0EED - ゴールド。
    # 2 "my" は 2 つの引数形式の特別な文字列です。バックパックを選択し、再帰と任意の色を有効にします。ここで、2 番目の引数は hue ではありません。
    # 最上位レベルの場合は、"my" の代わりに "backpack" を渡します。世界のために - "ground"。逆に2番目の番号はカラーフィルターになります。

    # 1 wantedType=0x0EED - ゴールド。
    VAR wantedType = 0x0EED
    VAR found = UO.FindType(wantedType, 'my')
    IF found <> '' THEN
        UO.Print('Found in backpack or a loaded subcontainer: ' + found)
    ELSE
        UO.Print('Nothing found')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1 wantedType=0x0EED - ゴールド。
- 2 "my" は 2 つの引数形式の特別な文字列です。バックパックを選択し、再帰と任意の色を有効にします。ここで、2 番目の引数は hue ではありません。
- 最上位レベルの場合は、"my" の代わりに "backpack" を渡します。世界のために - "ground"。逆に2番目の番号はカラーフィルターになります。

---

[ru](API-UO-FindType) · [en](API-UO-FindType-en) · [uk](API-UO-FindType-uk) · [de](API-UO-FindType-de) · [fr](API-UO-FindType-fr) · [it](API-UO-FindType-it) · [es](API-UO-FindType-es) · [zh-tw](API-UO-FindType-zh-tw) · [ja](API-UO-FindType-ja) · [ko](API-UO-FindType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
