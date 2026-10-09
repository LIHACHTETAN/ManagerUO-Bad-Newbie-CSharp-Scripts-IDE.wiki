# UO.LOSOptions

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカルパラメータマスクLOS runtimeを読み取るか保存します。

## 正確な構文

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

## パラメーター

- `value` — オプションのInteger;引数なしは読み取り専用です。このスレッドでは、範囲と個々のビットはチェックされません。 下位バイト（value & 0xFF）がアルゴリズム 1..4 を選び、その他は CheckLosCell で 3 を使います。1/2 は Wall と Impassable、3 は NoShoot も遮断します。4 は 0x200 のときだけ NoShoot を有効にし、0x400 のときだけ Window 障害物を無視します。0x100 は全アルゴリズムで斜めの各ステップの両側セルも検査します。value=0 は追加 CheckLosCell・対角検査を無効にしますが、BadLocations と CheckWorldStep は残ります。4+0x100+0x200+0x400 は custom と三つのフラグです。setter は元の Integer を保存し、正規化しません。

## 戻り値

録画可能後は Integer ～ state.LosOptions。これはパラメータ コード/マスクであり、Boolean ではなく、可視性チェックの結果でもありません。

## 動作

- 引数が指定された場合、ExecuteClientApiCompatibility は state.LosOptions を割り当て、同じフィールドを返します。この呼び出しでは CheckLOS は実行されず、壁もチェックされません。
- この設定は runtime に属します。これはサーバーの可視性を保証するものではなく、障害物を通り抜ける方法でもありません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。
- 下位バイト（value & 0xFF）がアルゴリズム 1..4 を選び、その他は CheckLosCell で 3 を使います。1/2 は Wall と Impassable、3 は NoShoot も遮断します。4 は 0x200 のときだけ NoShoot を有効にし、0x400 のときだけ Window 障害物を無視します。0x100 は全アルゴリズムで斜めの各ステップの両側セルも検査します。value=0 は追加 CheckLosCell・対角検査を無効にしますが、BadLocations と CheckWorldStep は残ります。4+0x100+0x200+0x400 は custom と三つのフラグです。setter は元の Integer を保存し、正規化しません。
- 長さがゼロでない射線は、現在の _world.Map/World.Map だけを読みます。CheckWorldStep は WorldNum == _world.MapIndex と生存中の Player.Pathfinder を必要とし、他の facet は読み込み・問い合わせしません。地図・プレイヤー・pathfinder 不在や不可のステップは 0。X/Y が同じならセルループを省略し、X/Y が 0..65535、WorldNum が 0..255、abs(Zfrom-Zto)<=20 なら、地図不在や別地図番号でも 1 です。幾何や到達可能性の証明ではありません。サーバーの LOS 判断ではなくローカル検査です。
- CheckLosCell はセル内の読み込み済み Land/Static/Multi/Item を調べます。Impassable Land は abs(rayZ-land.Z)<=20 で遮断します。Static/Multi/Item のフラグは tile.Z-2 .. tile.Z+max(1,Height)+2 で適用し、custom で許可した Window は Wall/Impassable/NoShoot より先に除外します。X/Y は Bresenham、最大 4096 ステップです。Z は CheckWorldStep の表面結果を使い、Zto へ線形補間しません。終点の高さ許容差は 20 です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ローカルパラメータマスクLOS runtimeを読み取るか保存します。

録画可能後は Integer ～ state.LosOptions。これはパラメータ コード/マスクであり、Boolean ではなく、可視性チェックの結果でもありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

下位バイト（value & 0xFF）がアルゴリズム 1..4 を選び、その他は CheckLosCell で 3 を使います。1/2 は Wall と Impassable、3 は NoShoot も遮断します。4 は 0x200 のときだけ NoShoot を有効にし、0x400 のときだけ Window 障害物を無視します。0x100 は全アルゴリズムで斜めの各ステップの両側セルも検査します。value=0 は追加 CheckLosCell・対角検査を無効にしますが、BadLocations と CheckWorldStep は残ります。4+0x100+0x200+0x400 は custom と三つのフラグです。setter は元の Integer を保存し、正規化しません。

長さがゼロでない射線は、現在の _world.Map/World.Map だけを読みます。CheckWorldStep は WorldNum == _world.MapIndex と生存中の Player.Pathfinder を必要とし、他の facet は読み込み・問い合わせしません。地図・プレイヤー・pathfinder 不在や不可のステップは 0。X/Y が同じならセルループを省略し、X/Y が 0..65535、WorldNum が 0..255、abs(Zfrom-Zto)<=20 なら、地図不在や別地図番号でも 1 です。幾何や到達可能性の証明ではありません。サーバーの LOS 判断ではなくローカル検査です。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

長さがゼロでない射線は、現在の _world.Map/World.Map だけを読みます。CheckWorldStep は WorldNum == _world.MapIndex と生存中の Player.Pathfinder を必要とし、他の facet は読み込み・問い合わせしません。地図・プレイヤー・pathfinder 不在や不可のステップは 0。X/Y が同じならセルループを省略し、X/Y が 0..65535、WorldNum が 0..255、abs(Zfrom-Zto)<=20 なら、地図不在や別地図番号でも 1 です。幾何や到達可能性の証明ではありません。サーバーの LOS 判断ではなくローカル検査です。

CheckLosCell はセル内の読み込み済み Land/Static/Multi/Item を調べます。Impassable Land は abs(rayZ-land.Z)<=20 で遮断します。Static/Multi/Item のフラグは tile.Z-2 .. tile.Z+max(1,Height)+2 で適用し、custom で許可した Window は Wall/Impassable/NoShoot より先に除外します。X/Y は Bresenham、最大 4096 ステップです。Z は CheckWorldStep の表面結果を使い、Zto へ線形補間しません。終点の高さ許容差は 20 です。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CheckWorldStep`.

#### 4. CheckLosCell

下位バイト（value & 0xFF）がアルゴリズム 1..4 を選び、その他は CheckLosCell で 3 を使います。1/2 は Wall と Impassable、3 は NoShoot も遮断します。4 は 0x200 のときだけ NoShoot を有効にし、0x400 のときだけ Window 障害物を無視します。0x100 は全アルゴリズムで斜めの各ステップの両側セルも検査します。value=0 は追加 CheckLosCell・対角検査を無効にしますが、BadLocations と CheckWorldStep は残ります。4+0x100+0x200+0x400 は custom と三つのフラグです。setter は元の Integer を保存し、正規化しません。

CheckLosCell はセル内の読み込み済み Land/Static/Multi/Item を調べます。Impassable Land は abs(rayZ-land.Z)<=20 で遮断します。Static/Multi/Item のフラグは tile.Z-2 .. tile.Z+max(1,Height)+2 で適用し、custom で許可した Window は Wall/Impassable/NoShoot より先に除外します。X/Y は Bresenham、最大 4096 ステップです。Z は CheckWorldStep の表面結果を使い、Zto へ線形補間しません。終点の高さ許容差は 20 です。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CheckLosCell`.

この設定は runtime に属します。これはサーバーの可視性を保証するものではなく、障害物を通り抜ける方法でもありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカルパラメータマスクLOS runtimeを読み取るか保存します。
#
# 録画可能後は Integer ～ state.LosOptions。これはパラメータ コード/マスクであり、Boolean ではなく、
# 視認性チェックの結果です。

Sub Main()
    # ローカルパラメータマスクLOS runtimeを読み取るか保存します。

    # ローカルパラメータマスクLOS runtimeを読み取るか保存します。
    UO.Print(UO.LOSOptions())
End Sub
```

**パラメーターと実行の説明:**

- ローカルパラメータマスクLOS runtimeを読み取るか保存します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカルパラメータマスクLOS runtimeを読み取るか保存します。
#
# 録画可能後は Integer ～ state.LosOptions。これはパラメータ コード/マスクであり、Boolean ではなく、
# 視認性チェックの結果です。

Sub Main()
    # ExecuteClientApiCompatibility は引数を指定して state.LosOptions を代入し、返します
    # これは同じフィールドです。この呼び出しでは CheckLOS は実行されず、壁もチェックされません。

    # 引数が指定された場合、ExecuteClientApiCompatibility は state.LosOptions を割り当て、同じフィールドを返します。この呼び出しでは CheckLOS は実行されず、壁もチェックされません。
    Dim before = UO.LOSOptions()
    UO.Print(UO.LOSOptions(0))
    UO.LOSOptions(before)
End Sub
```

**パラメーターと実行の説明:**

- 引数が指定された場合、ExecuteClientApiCompatibility は state.LosOptions を割り当て、同じフィールドを返します。この呼び出しでは CheckLOS は実行されず、壁もチェックされません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカルパラメータマスクLOS runtimeを読み取るか保存します。
#
# 録画可能後は Integer ～ state.LosOptions。これはパラメータ コード/マスクであり、Boolean ではなく、
# 視認性チェックの結果です。

Sub Main()
    # この設定は runtime に属します。サーバーの可視性を保証するものではなく、方法でもありません
    # 障害物を通過して移動します。

    # この設定は runtime に属します。これはサーバーの可視性を保証するものではなく、障害物を通り抜ける方法でもありません。
    Dim original = UO.LOSOptions()
    UO.LOSOptions(original)
    UO.Print(UO.LOSOptions() = original)
End Sub
```

**パラメーターと実行の説明:**

- この設定は runtime に属します。これはサーバーの可視性を保証するものではなく、障害物を通り抜ける方法でもありません。

---

[ru](API-UO-LOSOptions) · [en](API-UO-LOSOptions-en) · [uk](API-UO-LOSOptions-uk) · [de](API-UO-LOSOptions-de) · [fr](API-UO-LOSOptions-fr) · [it](API-UO-LOSOptions-it) · [es](API-UO-LOSOptions-es) · [zh-tw](API-UO-LOSOptions-zh-tw) · [ja](API-UO-LOSOptions-ja) · [ko](API-UO-LOSOptions-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
