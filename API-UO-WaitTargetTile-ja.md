# UO.WaitTargetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

オプションのタイル グラフィックを使用して座標ターゲットを準備します。

## 正確な構文

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
```

## パラメーター

- `selector` — 引数が 1 つあるフォームのみ: 文字列 "lasttile"、保存されたポイントを繰り返します。
- `type` — Graphic/type タイル、0..65535、serial ではありません。ゼロは、グラフィックスが指定されていない座標ターゲットを示します。 4 つの引数形式で表示されます。 x/y/z の形式では、0 と同じになります。
- `X` — 現在のマップ上の世界座標 X、0..65535。これは画面のピクセルやガンプ座標ではありません。
- `x` — 現在のマップ上の世界座標 X、0..65535。これは画面のピクセルやガンプ座標ではありません。
- `Y` — 現在のマップ上の世界座標 Y、0..65535。
- `y` — 現在のマップ上の世界座標 Y、0..65535。
- `Z` — ゲーム ポイントの高さ。ネットワーク target の場合は、-128..127 を使用します。これは床や機器の層ではありません。
- `z` — ゲーム ポイントの高さ。ネットワーク target の場合は、-128..127 を使用します。これは床や機器の層ではありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

## 動作

- チームは応答を準備するだけであり、アイテム、スキル、呪文自体は使用しません。次のサーバー ターゲットは、クライアント フレームの処理時に準備されたターゲットを受け取ります。
- 連続した呼び出しにより、共通のクライアント キューが形成されます。オブジェクトと座標ターゲットは一度に 1 つずつ処理されます。ローカル選択ウィンドウ ClientRequest*/Info/コンテナーはそれを消費しません。
- CancelWaitTarget はキューをクリアします。 TerminateAll は完全にクリーンアップします。まだ実行中のプロシージャを停止すると、そのプロシージャ自体の保留中の応答も無効になります。通常、短い手順を完了しても、準備されたターゲットはキャンセルされません。
- 応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitTargetTile

オプションのタイル グラフィックを使用して座標ターゲットを準備します。

登録フォーム:
```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```

チームは応答を準備するだけであり、アイテム、スキル、呪文自体は使用しません。次のサーバー ターゲットは、クライアント フレームの処理時に準備されたターゲットを受け取ります。

テストされたフラグメント C#:
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetTile`.

#### 2. WaitTargetTile

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

連続した呼び出しにより、共通のクライアント キューが形成されます。オブジェクトと座標ターゲットは一度に 1 つずつ処理されます。ローカル選択ウィンドウ ClientRequest*/Info/コンテナーはそれを消費しません。

テストされたフラグメント C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetTile`.

#### 3. WaitTargetTile

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

CancelWaitTarget はキューをクリアします。 TerminateAll は完全にクリーンアップします。まだ実行中のプロシージャを停止すると、そのプロシージャ自体の保留中の応答も無効になります。通常、短い手順を完了しても、準備されたターゲットはキャンセルされません。

テストされたフラグメント C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetTile`.

#### 4. LastTile

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

テストされたフラグメント C#:
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `LastTile`.

#### 5. CancelNextTarget

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

テストされたフラグメント C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CancelNextTarget`.

#### 6. WaitTargetTile

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

テストされたフラグメント C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetTile`.

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。


## 使用例

### graphicなしのコーディネート

```vb
# graphicなしのコーディネート
#
# オプションのタイル グラフィックを使用して座標ターゲットを準備します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # x=1445、y=1690、z=0;欠落している type は 0 と同等です。
    # これが世界の要点です。このコマンドはキャラクターを移動したり、ガンプにアイテムを配置したりしません。

    UO.CancelWaitTarget()
    UO.WaitTargetTile(1445, 1690, 0)
END SUB
```

**パラメーターと実行の説明:**

- x=1445、y=1690、z=0;欠落している type は 0 と同等です。
- これが世界の要点です。このコマンドはキャラクターを移動したり、ガンプにアイテムを配置したりしません。

### graphicタイルを明示的に示す

```vb
# graphicタイルを明示的に示す
#
# オプションのタイル グラフィックを使用して座標ターゲットを準備します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # type=0x0CCA - グラフィックの例。選択したタイルの実際の type を使用します。 x/y/z - 彼の世界
    # 位置。
    # Graphic と座標は、目的のマップ オブジェクトを記述する必要があります。サーバーはターゲットの有効性をチェックします。

    UO.CancelWaitTarget()
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0)
END SUB
```

**パラメーターと実行の説明:**

- type=0x0CCA - グラフィックの例。選択したタイルの実際の type を使用します。 x/y/z はその世界的な位置です。
- Graphic と座標は、目的のマップ オブジェクトを記述する必要があります。サーバーはターゲットの有効性をチェックします。

### 最後の target の保存されたポイントを繰り返します

```vb
# 最後の target の保存されたポイントを繰り返します
#
# オプションのタイル グラフィックを使用して座標ターゲットを準備します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # selector では、文字列 lasttile の大文字と小文字を区別することのみが許可されます。別の文字列または数値
    # 単一引数形式ではエラーが発生します。
    # TargetManager のタイルの最後のフィールドが使用されます。最初の選択肢の前では null にすることができます。
    # まず、ゲーム内の目的のポイントを選択します。 3 つまたは 4 つの引数を使用すると、明示的に設定できます。

    UO.WaitTargetTile('lasttile')
END SUB
```

**パラメーターと実行の説明:**

- selector では、文字列 lasttile の大文字と小文字を区別することのみが許可されます。 1 引数形式の別の文字列または数値を使用すると、エラーが発生します。
- TargetManager のタイルの最後のフィールドが使用されます。最初の選択の前にゼロにすることもできます。まず、ゲーム内の目的のポイントを選択します。 3 つまたは 4 つの引数を使用すると、明示的に設定できます。

---

[ru](API-UO-WaitTargetTile) · [en](API-UO-WaitTargetTile-en) · [uk](API-UO-WaitTargetTile-uk) · [de](API-UO-WaitTargetTile-de) · [fr](API-UO-WaitTargetTile-fr) · [it](API-UO-WaitTargetTile-it) · [es](API-UO-WaitTargetTile-es) · [zh-tw](API-UO-WaitTargetTile-zh-tw) · [ja](API-UO-WaitTargetTile-ja) · [ko](API-UO-WaitTargetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
