# System Flow

各システムの処理フロー図です。

## 目次

1. [🧟 MOB召喚システム](#-mob召喚システム)
2. [⚔️ プレイヤー攻撃システム](#-プレイヤー攻撃システム)
3. [💥 MOB被ダメージ/死亡システム](#-mob被ダメージ死亡システム)
4. [💙 MPバー表示システム](#-mpバー表示システム)
5. [❤️ HPバー表示システム](#-hpバー表示システム)
6. [💚 MOB HPバー表示システム](#-mob-hpバー表示システム)
7. [🆙 レベルアップ & ステータスシステム](#-レベルアップ--ステータスシステム)
8. [🏃 MOB AI Motionシステム](#-mob-ai-motionシステム)

---

## 🧟 MOB召喚システム

ID指定でMOBを召喚・初期化するシステムです。データの**定義**（register）と**召喚**（summon）が分離され、マクロを活用した動的ファイル呼び出しを実現しています。

```mermaid
graph TD
    A["/function debug:summon/001.goblin"] --> B["Storage api: Argument.ID = '001'"]
    B --> C["api:mob/summon"]
    C --> D{ID存在チェック}
    D -->|なし| E[エラーメッセージ]
    D -->|あり| F["api:mob/core/summon"]
    F --> G["bank:mob ID設定"]
    G --> H["bank_manager:mob/summon/register"]
    H --> I["$function bank:mob/alias/001/register"]
    I --> J["bank:mob/001.goblin/register"]
    J --> K["Storage bank:mob データ登録"]
    K --> L["bank_manager:mob/trigger/summon/macro"]
    L --> M["$function bank:mob/alias/001/summon"]
    M --> N["summon zombie ~ ~ ~ {Tags:[Init]}"]
    N --> O["bank_manager:mob/summon/init"]
    O --> P[ステータス適用/CustomName設定]
    P --> Q[✅ 召喚完了]
```

### ステータス適用計算
- `Factor = 100 + (LevelDiff × 5)`
- **MaxHP**: `Status.HPMax × Factor / 100`
- **STR**: `Status.ATK × Factor / 100`
- **DEF**: `Status.DEF × Factor / 100`
- **GOLD**: `Status.GOLD × Factor / 100`

---

## ⚔️ プレイヤー攻撃システム

InteractionエンティティとAdvancementを組み合わせた**二重検知システム**です。

```mermaid
graph TD
    A["advancement lib:player_hurt_entity"] --> B["player:attack/"]
    B --> C[ダメージ計算]
    C --> D["tag=Attacker 付与"]
    D --> E{攻撃方法判定}
    E -->|Interaction検知 ≤10block| F["player:attack/target"]
    E -->|advancement検知 ≤100block| G["filter/8 → filter/0"]
    F --> H["tag=Hit 付与"]
    G --> H
    H --> I["bank_manager:mob/hurt/hit"]
    I --> J[ノックバック]
    J --> K[ダメージ演出]
    K --> L[HP減算]
    L --> M{HP <= 0?}
    M -->|Yes| N["bank_manager:mob/death/"]
    M -->|No| O[ダメージログ表示]
```

### ダメージ計算
```mcfunction
# アイテムの基礎攻撃力を取得
execute store result score &BaseDmg _ run data get entity @s SelectedItem.components."minecraft:custom_data".BankItem[0].ATK

# STR補正を適用
scoreboard players operation &Dmg _ = &BaseDmg _
scoreboard players operation &Dmg _ *= @s STR
scoreboard players operation &Dmg _ /= $100 Const
```

### 武器リーチ
| 武器種 | Reach値 | 実距離 |
|---|---|---|
| 素手 | 8 | 2.0 block |
| 剣 | 12 | 3.0 block |
| 斧 | 10 | 2.5 block |
| 槍 | 30 | 7.5 block |

---

## 💥 MOB被ダメージ/死亡システム

```mermaid
graph TD
    A["bank_manager:mob/hurt/hit"] --> B[ノックバック計算]
    B --> C["AEC召喚 0,0,0 → ^,^,^0.4"]
    C --> D[Position取得]
    D --> E["Y軸を0.32に固定"]
    E --> F[XZPower倍率適用]
    F --> G[Motionに適用]
    G --> H[ダメージ演出]
    H --> I{MOBタイプ}
    I -->|Undead| J[instant_health]
    I -->|その他| K[instant_damage]
    K --> L[HP減算]
    J --> L
    L --> M["HPバー更新 mob_manager:hp_bar/update"]
    M --> N{HP <= 0?}
    N -->|Yes| O["death/"]
    N -->|No| P[ダメージログ表示]
```

### 死亡時EXP計算
| レベル差 | EXP倍率 |
|---|---|
| +5以上（格上） | × 150% |
| 0 〜 +4（同格） | × 100% |
| -5 〜 -1（格下） | × 50% |
| -6以下（雑魚） | × 10% |

### GOLD計算
```
DropGold × 5 × random(80~120%) / 10
```

---

## 💙 MPバー表示システム

Vanilla XPバーを活用したMP表示です。

```mermaid
graph TD
    Tick["player:tick"] --> RegenTick["player:status/mp/regen/tick"]
    RegenTick --> Timer["MPRegenTimer += MPRegen"]
    Timer -->|2000以上| Recover["MP + 1"]
    RegenTick --> Ratio["MPRatio = MP × 1002 / MaxMP"]
    Ratio --> Changed{変化あり?}
    Changed -->|Yes| BarSet["player:status/mp/bar/set"]
    Changed -->|No| Skip["スキップ"]
    BarSet --> SetLevel["xp set MP levels (macro)"]
    SetLevel --> CalcXP["player:status/mp/calc_xp"]
    CalcXP --> SetPoints["xp set Points points (macro)"]
```

### XP容量計算（Vanilla公式）
- Lv 0-15: `2 × Lv + 7`
- Lv 16-30: `5 × Lv - 38`
- Lv 31+: `9 × Lv - 158`

---

## ❤️ HPバー表示システム

```mcfunction
# HP比率計算
scoreboard players operation @s HPRatio = @s HP
scoreboard players operation @s HPRatio *= $10000 Const
scoreboard players operation @s HPRatio /= @s MaxHP
scoreboard players operation @s HPRatio *= $20 Const
scoreboard players operation @s HPRatio /= $10000 Const

# 最低1ハート表示
execute if score @s HP matches 1.. if score @s HPRatio matches ..0 run scoreboard players set @s HPRatio 1

# ハート反映
$attribute @s generic.max_health base set $(Health)
```

---

## 💚 MOB HPバー表示システム

`mob_manager` ネームスペースで管理。MOBの頭上に `text_display` でHPバーを表示します。

```mermaid
graph TD
    Hit["bank_manager:mob/hurt/hit"] --> Update["mob_manager:hp_bar/update"]
    Update --> Calc["HPRatio計算 (0-10000)"]
    Calc --> Init{HPバー存在?}
    Init -->|No| Summon["text_display召喚 (tag=HPBar)"]
    Init -->|Yes| Next
    Summon --> Next
    Next --> Dispatch["hp_bar/apply_text_dispatcher"]
    Dispatch -->|HPRatioに応じた分岐| Color["緑/黄/赤 の文字適用"]
    Color --> Name["CustomName (Level/Name) も同期"]
```

---

## 🆙 レベルアップ & ステータスシステム

```mermaid
graph TD
    Tick["player:tick"] --> Check{EXP >= nextEXP?}
    Check -->|Yes| LevelUp["player:level/up/"]
    LevelUp --> IncLv["LV + 1"]
    IncLv --> ConsExp["EXP消費"]
    ConsExp --> CalcNext["nextEXP再計算"]
    CalcNext --> Point["StatusPoint + 3"]
    Point --> Heal["HP/MP全回復"]
    Heal --> Effect["エフェクト&通知"]
    Effect --> Recurse{まだEXP余ってる?}
    Recurse -->|Yes| LevelUp
```

### ステータス割り振り
```
/trigger Menu set 1
→ player:status/allocation_screen
→ Tellraw UI 表示
→ クリックでステータス + 1 & StatusPoint - 1
```

---

## 🏃 MOB AI Motionシステム

```mcfunction
data modify storage skill: data set value {
    Skill: "Motion",
    Direction: [180f, -15f],  # [Yaw, Pitch]
    Speed: 1.0d,              # 速度倍率
    SpeedRange: 0.2d,         # 速度のランダム幅 (optional)
    Absolute: 1b              # 1b=絶対角, なし=相対角 (optional)
}
function skill:execute
```

| キー | 型 | 説明 |
|---|---|---|
| `Skill` | String | `"Motion"` 固定 |
| `Direction` | List | `[Yaw, Pitch]` 回転角度 |
| `Speed` | Double | ベクトルの長さ（強さ） |
| `Absolute` | Byte | `1b` = 絶対角度 |
| `SpeedRange` | Double | 速度ランダム幅（±Range） |
