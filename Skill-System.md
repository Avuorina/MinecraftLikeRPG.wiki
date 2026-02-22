# 🎮 スキルリファレンス

> データパック **MinecraftLikeRPG** のスキルシステム完全ガイド

---

## ⚡ クイックスタート

```mcfunction
# 1. スキルデータを Storage にセット
data modify storage skill: data set value {Skill:"Motion",Direction:[180f,-15f],Speed:1.0d}

# 2. 実行！
function skill:execute
```

---

## 🔀 実行フロー

```mermaid
flowchart LR
    A["MOBのターン関数"] --> B["data modify storage skill: data set value"]
    B --> C["function skill:execute"]
    C --> D{"Skillタイプ?"}
    D -->|Motion| E["skill:motion/execute"]
    D -->|Attack| F["skill:attack/execute"]
    D -->|ChangeStatus| G["skill:change_status/execute"]
    D -->|Summon| H["skill:summon/execute"]
    D -->|ChangeNBT| I["skill:change_nbt/execute"]
```

> **注意**: `skill:execute` 終了後、`skill: data` は自動削除される。

---

## 📋 スキル一覧

| スキル名 | 説明 | 実装状態 |
|---|---|---|
| `Motion` | エンティティに速度を与える（吹き飛ばし・突進） | ✅ 完成 |
| `Attack` | ダメージを与える | 🚧 実装中 |
| `ChangeStatus` | ステータス（スコアボード値）を変更 | ✅ 完成 |
| `Summon` | MOBを召喚する | ✅ 完成 |
| `ChangeNBT` | エンティティのNBTを直接変更 | ✅ 完成 |

---

## 💨 Motion

エンティティに **速度（Motion）** を与える。ノックバック・突進・吹き飛ばしに使用。

### パラメータ

| パラメータ | 型 | 必須 | 説明 |
|---|---|---|---|
| `Skill` | String | ✅ | `"Motion"` 固定 |
| `Direction` | `[Float, Float]` | ❌ | `[yaw, pitch]`。省略時は実行者の向き |
| `Speed` | Double | ✅ | 速度の大きさ |
| `SpeedRange` | Double | ❌ | 速度のランダム幅（± SpeedRange） |

### Direction チートシート

```
     [0f,-90f] ↑ 真上
          |
[90f,0f] <+> [270f,0f]
  (西)    |    (東)
          ↓
     [0f,90f]  真下

[0f, 0f]   = 南/前方
[180f, 0f] = 北/後方（ノックバック定番）
```

### 実行フロー

```mermaid
flowchart TD
    A["skill:motion/execute"] --> B["計算用マーカーを原点に配置"]
    B --> C{"Direction あり?"}
    C -->|Yes| D["skill:motion/direction (回転設定)"]
    C -->|No| E["実行者の向きを維持"]
    D --> F["skill:motion/vector"]
    E --> F
    F --> G["マーカーを前方1ブロック移動 (単位ベクトル)"]
    G --> H["Speed x SpeedRange を計算"]
    H --> I["各軸の Pos から Motion を計算"]
    I --> J["entity @s の Motion に適用"]
```

### 使用例

```mcfunction
# 後方ノックバック
data modify storage skill: data set value {Skill:"Motion",Direction:[180f,-15f],Speed:1.0d,SpeedRange:0.2}
function skill:execute

# 真上に吹き飛ばす
data modify storage skill: data set value {Skill:"Motion",Direction:[0f,-90f],Speed:0.5d}
function skill:execute

# 実行者の向きに突進
data modify storage skill: data set value {Skill:"Motion",Speed:0.8d}
function skill:execute
```

---

## ⚔️ Attack

> 🚧 **実装中** — 現在はプレースホルダー

### パラメータ

| パラメータ | 型 | 必須 | 説明 |
|---|---|---|---|
| `Skill` | String | ✅ | `"Attack"` 固定 |
| `Type` | String | ❌ | 攻撃タイプ（`"fireball"` など）※未実装 |
| `Damage` | Int | ❌ | ダメージ量 ※未実装 |

```mcfunction
data modify storage skill: data set value {Skill:"Attack",Type:"fireball",Damage:10}
function skill:execute
```

---

## 📊 ChangeStatus

エンティティのステータスを **加算（add）** または **上書き（set）** する。

### パラメータ

| パラメータ | 型 | 必須 | 説明 |
|---|---|---|---|
| `Skill` | String | ✅ | `"ChangeStatus"` 固定 |
| `add` | Object | ❌ | 指定値を **加算** |
| `set` | Object | ❌ | 指定値に **上書き** |

> `add` と `set` は同時に指定可能。処理順: `add` → `set`

### フィールド一覧

| フィールド | スコアボード | 説明 |
|---|---|---|
| `STR` | `STR` | 物理攻撃力 |
| `ATK` | `ATK` | 攻撃力 |
| `DEF` | `DEF` | 防御力 |
| `AGI` | `AGI` | 素早さ |
| `INT` | `INT` | 魔力 |
| `SPD` | `SPD` | 速度 |
| `LUCK` | `LUCK` | 運 |
| `MaxHP` | `HPMax` | 最大HP（HP再計算あり） |

### 使用例

```mcfunction
# ATK を 10 加算
data modify storage skill: data set value {Skill:"ChangeStatus",add:{ATK:10}}
function skill:execute

# DEF を 5 に固定
data modify storage skill: data set value {Skill:"ChangeStatus",set:{DEF:5}}
function skill:execute

# 複数同時変更
data modify storage skill: data set value {Skill:"ChangeStatus",add:{ATK:5,DEF:3},set:{SPD:10}}
function skill:execute
```

---

## 👾 Summon

MOBを召喚する。`api:mob/summon` を介して Bank データで召喚。

### パラメータ

| パラメータ | 型 | 必須 | 説明 |
|---|---|---|---|
| `Skill` | String | ✅ | `"Summon"` 固定 |
| `MobID` | String | ✅ | MOBのID番号（例: `"001"`） |
| `Count` | Int | ❌ | 召喚数（デフォルト: `1`） |
| `Offset` | `[Double, Double, Double]` | ❌ | ローカル座標オフセット `[x, y, z]` |
| `Spread` | Double | ❌ | ランダム拡散半径（ブロック数） |

### 処理フロー

```mermaid
flowchart TD
    A["skill:summon/execute"] --> B{"MobID あり?"}
    B -->|No| ERR["エラー & return fail"]
    B -->|Yes| C["api:Argument.ID をセット"]
    C --> D["#count = Count (デフォルト1)"]
    D --> LOOP["skill:summon/loop"]
    LOOP --> E["基準点(SummonOrigin)の決定"]
    E --> G{"Offset あり?"}
    G -->|Yes| H["apply_offset で基準点を移動"]
    G -->|No| J{"Spread あり?"}
    H --> J
    J -->|Yes| K["指定範囲内でランダムに拡散"]
    K --> L["地形スキャン<br>(浮いてたら下へ/埋まってたら上へ)"]
    L --> SAFE{"安全か?<br>(safe_zone判定)"}
    SAFE -->|Yes| M["確定位置(SummonTarget)"]
    SAFE -->|No (最大10回)| K
    SAFE -->|No (10回満了)| M_COMPROMISE["基準点に妥協"]
    M_COMPROMISE --> M
    J -->|No| M
    M --> N["api:mob/summon で MOB 召喚"]
    N --> O["マーカー削除"]
    O --> P{"#count > 0?"}
    P -->|Yes| LOOP
    P -->|No| END["完了"]
```

### 使用例

```mcfunction
# ゴブリン（001）を 1 体召喚
data modify storage skill: data set value {Skill:"Summon",MobID:"001"}
function skill:execute

# スケルトン（003）を 3 体・半径 3 ブロックに拡散
data modify storage skill: data set value {Skill:"Summon",MobID:"003",Count:3,Spread:3.0}
function skill:execute

# 1 ブロック前方にオフセット召喚
data modify storage skill: data set value {Skill:"Summon",MobID:"002",Offset:[0.0,0.0,1.0]}
function skill:execute
```

---

## 🔧 ChangeNBT

実行者のNBTを直接マージする。

> ⚠️ **注意**: 誤ったNBTを適用するとエンティティが破損する可能性がある。

### パラメータ

| パラメータ | 型 | 必須 | 説明 |
|---|---|---|---|
| `Skill` | String | ✅ | `"ChangeNBT"` 固定 |
| `NBT` | String（NBT形式） | ✅ | エンティティにマージするNBT |

```mcfunction
# 60 tick 炎上させる
data modify storage skill: data set value {Skill:"ChangeNBT",NBT:{Fire:60s}}
function skill:execute
```

---

## 📝 mobs.csv の書き方

### トリガー列

| 列名 | トリガー | タイミング |
|---|---|---|
| `初期` | `init` | スポーン時に **1 回** |
| `死` | `death` | 死亡時 |
| `ダメージ` | `on_hurt` | ダメージ受けたとき |
| `攻撃` | `on_attack` | 攻撃したとき |

> `初期` 列が空でターンデータも無い場合、[init.mcfunction](file:///c:/Users/nhs50030/curseforge/minecraft/Instances/RPG/saves/RPG%E9%96%8B%E7%99%BA%E7%94%A8/datapacks/MinecraftLikeRPG/data/bank/function/mob/006.test_master/init.mcfunction) は **生成されない**。

### ターン列（定期実行）

| 列名 | 説明 |
|---|---|
| `TURN` | ターン番号（1, 2, 3, ...） |
| `Interval` | 実行間隔（tick。20tick = 1秒） |
| `SKILL` | スキルJSON |
| `確率` | 発動確率（%）省略時100% |
| `MP` | MPコスト |

### 記入例

**初期列**:
```
{Skill:"Motion",Direction:[180f,-15f],Speed:0.5d}
```

**ターン設定**:

| TURN | Interval | SKILL | 確率 |
|---|---|---|---|
| 1 | 60 | `{Skill:"Motion",Direction:[180f,0f],Speed:0.8d}` | 100 |
| 2 | 40 | `{Skill:"Summon",MobID:"001",Count:2,Spread:2.0}` | 50 |
| 3 | 80 | `{Skill:"ChangeStatus",add:{ATK:5}}` | 100 |

### 生成ファイル構造

```
bank/function/mob/001.goblin/
 ├─ register.mcfunction
 ├─ summon/.mcfunction
 ├─ init.mcfunction          ← スキル/ターンがある場合のみ
 ├─ death.mcfunction
 ├─ .mcfunction              ← Tick関数（毎tick実行）
 ├─ turn_distributor.mcfunction
 └─ turn/
     ├─ turn_1.mcfunction
     ├─ turn_2.mcfunction
     └─ turn_3.mcfunction
```
