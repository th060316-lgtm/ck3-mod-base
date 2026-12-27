# 交易拠点MOD 最初の実装一式（Trade Post HQ）

状態：**未検証候補**（静的チェックのみ実施。ゲーム実機での起動確認は未実施）

## 確定前提（ユーザー決定 2026-12-26）

- 土台は CK3 1.21.0.3、建物の仕様と配置は 1.20.0.4、districts は丸ごと置換する。
- 交易機能は旧建物定義内のフィールドとして移植する（産出＝`province_modifier` の `trade_good_*_production_add`、需要＝`trade_good_need` ブロック）。
- 交易拠点は単一 domicile へ集約する。支店（交易拠点）の複数所持は再現しない。
- ルート起点延長の紐付けは、自作スクリプト（旧案B・案C）を廃止し、既存の仕組み（勅許・Patron関係・独占・交易同盟）で置き換えた。詳細は `紐付けは既存仕組みで置き換える.md`。

## 構成

| ファイル | 内容 |
|---|---|
| `descriptor.mod` | supported_version = 1.21.0.*、1.20.0.4 建物仕様である旨を明記 |
| `common/domiciles/types/00_tphq_domicile_types.txt` | 単一 domicile 型 `trade_company_hq`（商人本拠。1.21 の merchant_company の役割を集約） |
| `common/domiciles/buildings/00_tphq_hq_buildings.txt` | 本拠建物6チェーン×4段階（主建物・計算所・倉庫・金庫・見張塔・領事館）。領事館と主建物上位段階に `trade_good_need` |
| `common/buildings/00_tphq_trade_buildings.txt` | 旧式建物の移植サンプル2系統×4段階（交易港＝穀物産出、駐屯地＝穀物カテゴリ需要） |
| `localisation/english/tphq_l_english.yml` / `localisation/japanese/tphq_l_japanese.yml` | 新規キー全67件（日英） |

## 根拠

- 1.20.0.4 実物（`~/workspace/ck3-ref-upload/ck3/common/`）：domicile 型・建物の文法、estate 建物チェーン、common_tradeport / barracks の建物構造、scripted value 名。
- 1.21 仕様書（`~/workspace/ck3-ref-upload/research/trade-post-spec-from-code.md`）：merchant_company の性質（culture_and_faith、acumen、外部スロット基礎4、移動時の交易無効化）、交易モディファイア名（trade_capacity_add、trade_competitiveness_add）、カテゴリ名（luxury_items、food、crops 等）、コスト梯子。
- 需要ブロックの文法（`trade_good_need = { trade_good_category = ... amount = ... modifiers = {...} }`）は `macro-survey-20261226.md` の 1.21 実例（castle_garrison_1）による。

## 未達・未検証（正直な申告）

- 1.21 実ファイルは手元に無いため、以下は実物照合が済んでいない。
  - カテゴリ名 `crops` が穀物需要の正しいカテゴリか（仕様書のカテゴリ一覧からの採用）。
  - `trade_good_need` 内 `modifiers = {}` の内部構造（文法要約に基づく仮定で書いた）。
  - `can_have_trade_posts` を domicile 型の `allowed_for_character` で使う形が 1.21 で有効か。
  - `gdp_move_company_invalidate_trade_effect` の参照（1.21 側に存在することは仕様書で確認済みだが、本型からの呼び出し可否は未確認）。
- 仮置きの値：本拠建物の建設時間（180日）、domicile の移動コスト／クールダウン、穀物産出量（2/4/6/8）。
- グラフィックは 1.20.0.4 の camp / estate 資産の流用（仮置き）。
- 本一式は新規チェーンの追加であり、バニラ建物ファイル群の復元（巻き戻し本体）や history/provinces の初期配置、district 参照の閉鎖は含まない。別工程。
- GitHub への反映は行っていない。
