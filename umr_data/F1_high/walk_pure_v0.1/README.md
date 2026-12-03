# walk_pure_v0.1（一阶段纯净全向行走 · 慢走增强版）

- **目标机器人**：Weichai F1-29（29 DoF，`base_link` 根连杆，50 Hz mjlab tracking 格式）
- **数据规模**：**103 条** / **71,834 帧** / **23.94 min**（1436.7 s @ 50 Hz）
- **体积**：`npz/` 约 18.3 MB；`replay/` 约 335.5 MB（25 fps，768×512，带顶部实时 HUD）
- **目录结构**：
  - `npz/`：全部 50 Hz 参考轨迹（`.npz`）
  - `replay/`：与 `npz/` 逐条同名的 MuJoCo 参考轨迹回放视频（`.mp4`）
  - `manifest.json`：数据集构建来源与分流清单
  - `index.csv`：逐条物理与速度指标明细表

## 来源与构建说明

- **`walk_pure_v0` 基础纯净集（80 条）**：由 `datasets/f1_umr`（97 条）经全量 MuJoCo 人工审片剔除 17 条瑕疵/杂烩片段得到。
- **`cmu_slow_top25` 慢走补充（17 条）**：由本机 `CMU.tar.bz2` 真实 UMR 重定向并人工审片保留，显著强化 `0.1–0.3 m/s` 慢直行多样性与慢后退覆盖。
- **`from_g1_walk__*__slow*` 纯净慢直走子段（6 条）**：由 `walk_slow_candidates` 严格过滤 `max_tilt ≤ 10°` 保留（实测倾角 `7.2°–9.1°`，`vx 0.40–0.54 m/s`）。

## 物理与速度统计总览

| 指标 | 统计值 |
|---|---|
| 接地质量（脚底最低点 `sole_z`） | `p50 = +0.0025 m`，`min = -0.0000 m`（无穿地），触地率（≤1 cm）**86.8%** |
| 骨盆高度 `root_z` | `0.544 – 0.656 m`（中位 `0.607 m`，站姿 `0.61 m`） |
| 躯干倾角 `tilt` | `p95 = 9.3°`，`max = 24.4°` |
| 机体系前进速度 `vx` | `p1=-0.69` / `p5=-0.38` / `p50=+0.17` / `p95=+0.88` / `p99=+1.22` / `max=+1.84 m/s` |
| 机体系侧移 `|vy|` / 转向 `|wz|` | `|vy| p95=0.35, max=1.12 m/s`；`|wz| p95=1.81, max=6.61 rad/s` |
| 单关节角速度 `max|jv|` | `p99 = 5.92 rad/s`，`max = 12.41 rad/s`（F1 电机额定 `14.66 rad/s`） |
| `vx` 速度段帧占比 | 后退(<-0.15): **8.9%** ｜ 站立([-0.15,0.15)): **39.8%** ｜ 慢走([0.15,0.6)): **31.2%** ｜ 中快走([0.6,1.2)): **19.1%** ｜ 快走/起跑([1.2,1.8)): **1.1%** ｜ 跑(≥1.8): **0.0%** |

## 全部 103 条参考轨迹与回放清单

| # | 片段名 | 时长 | `z` 范围 (m) | `sole_min` | 触地率 | `max_tilt` | `vx` (min..max) | `|jv|_max` | 轨迹 / 回放 |
|---:|---|---:|---|---:|---:|---:|---|---:|---|
| 000 | `accad_capability_candidates__Female1_A2_sway_t2` | 15.96s | 0.602–0.618 | -0.0000 | 100.0% | 17.1° | `-0.13..+0.08` | 5.5 | [npz](npz/accad_capability_candidates__Female1_A2_sway_t2.npz) · [mp4](replay/accad_capability_candidates__Female1_A2_sway_t2.mp4) |
| 001 | `accad_capability_candidates__Male1_A2_sway` | 9.04s | 0.604–0.618 | -0.0000 | 100.0% | 11.5° | `-0.06..+0.14` | 8.5 | [npz](npz/accad_capability_candidates__Male1_A2_sway.npz) · [mp4](replay/accad_capability_candidates__Male1_A2_sway.mp4) |
| 002 | `accad_capability_candidates__Male1_A2_sway_t2` | 9.38s | 0.604–0.611 | -0.0000 | 100.0% | 4.6° | `-0.04..+0.04` | 5.4 | [npz](npz/accad_capability_candidates__Male1_A2_sway_t2.npz) · [mp4](replay/accad_capability_candidates__Male1_A2_sway_t2.mp4) |
| 003 | `accad_capability_candidates__Male1_A2_sway_t3` | 9.72s | 0.598–0.621 | -0.0000 | 100.0% | 10.3° | `-0.13..+0.47` | 9.4 | [npz](npz/accad_capability_candidates__Male1_A2_sway_t3.npz) · [mp4](replay/accad_capability_candidates__Male1_A2_sway_t3.mp4) |
| 004 | `accad_capability_candidates__Male1_B22_side_left` | 4.64s | 0.566–0.639 | -0.0000 | 94.0% | 15.9° | `-0.14..+0.12` | 3.9 | [npz](npz/accad_capability_candidates__Male1_B22_side_left.npz) · [mp4](replay/accad_capability_candidates__Male1_B22_side_left.mp4) |
| 005 | `accad_capability_candidates__Male1_B23_side_right` | 3.60s | 0.578–0.626 | -0.0000 | 92.2% | 10.4° | `-0.06..+0.19` | 3.2 | [npz](npz/accad_capability_candidates__Male1_B23_side_right.npz) · [mp4](replay/accad_capability_candidates__Male1_B23_side_right.mp4) |
| 006 | `accad_capability_candidates__Male2_A2_sway` | 10.68s | 0.607–0.611 | -0.0000 | 100.0% | 4.7° | `-0.04..+0.05` | 2.4 | [npz](npz/accad_capability_candidates__Male2_A2_sway.npz) · [mp4](replay/accad_capability_candidates__Male2_A2_sway.mp4) |
| 007 | `accad_capability_candidates__Male2_B22_side_left` | 2.48s | 0.563–0.608 | -0.0000 | 100.0% | 5.9° | `-0.10..+0.11` | 2.9 | [npz](npz/accad_capability_candidates__Male2_B22_side_left.npz) · [mp4](replay/accad_capability_candidates__Male2_B22_side_left.mp4) |
| 008 | `accad_capability_candidates__Male2_B23_side_right` | 3.02s | 0.548–0.606 | -0.0000 | 100.0% | 7.7° | `-0.15..+0.10` | 3.2 | [npz](npz/accad_capability_candidates__Male2_B23_side_right.npz) · [mp4](replay/accad_capability_candidates__Male2_B23_side_right.mp4) |
| 009 | `accad_general__A1_stand` | 3.02s | 0.602–0.603 | -0.0000 | 100.0% | 1.8° | `-0.02..+0.10` | 8.7 | [npz](npz/accad_general__A1_stand.npz) · [mp4](replay/accad_general__A1_stand.mp4) |
| 010 | `accad_general__A2_sway` | 12.04s | 0.599–0.616 | -0.0000 | 100.0% | 15.7° | `-0.11..+0.08` | 3.9 | [npz](npz/accad_general__A2_sway.npz) · [mp4](replay/accad_general__A2_sway.mp4) |
| 011 | `accad_walking__B1_stand_to_walk` | 6.24s | 0.577–0.632 | -0.0000 | 80.8% | 12.7° | `-0.00..+0.87` | 4.7 | [npz](npz/accad_walking__B1_stand_to_walk.npz) · [mp4](replay/accad_walking__B1_stand_to_walk.mp4) |
| 012 | `accad_walking__B2_walk_to_stand` | 5.70s | 0.573–0.621 | -0.0000 | 80.4% | 9.4° | `-0.13..+0.92` | 5.5 | [npz](npz/accad_walking__B2_walk_to_stand.npz) · [mp4](replay/accad_walking__B2_walk_to_stand.mp4) |
| 013 | `accad_walking__B3_walk1` | 7.64s | 0.575–0.636 | -0.0000 | 66.5% | 9.1° | `+0.55..+1.05` | 5.9 | [npz](npz/accad_walking__B3_walk1.npz) · [mp4](replay/accad_walking__B3_walk1.mp4) |
| 014 | `accad_walking__B4_stand_to_walk_back` | 7.56s | 0.587–0.625 | -0.0000 | 87.6% | 11.0° | `-0.78..+0.03` | 4.1 | [npz](npz/accad_walking__B4_stand_to_walk_back.npz) · [mp4](replay/accad_walking__B4_stand_to_walk_back.mp4) |
| 015 | `accad_walking_extra__Female1_B10_walk_turn_left_45` | 7.92s | 0.573–0.628 | -0.0000 | 78.5% | 10.2° | `+0.01..+1.06` | 9.1 | [npz](npz/accad_walking_extra__Female1_B10_walk_turn_left_45.npz) · [mp4](replay/accad_walking_extra__Female1_B10_walk_turn_left_45.mp4) |
| 016 | `accad_walking_extra__Female1_B11_walk_turn_left_135` | 9.38s | 0.567–0.630 | -0.0000 | 79.5% | 10.1° | `-0.00..+1.07` | 5.9 | [npz](npz/accad_walking_extra__Female1_B11_walk_turn_left_135.npz) · [mp4](replay/accad_walking_extra__Female1_B11_walk_turn_left_135.mp4) |
| 017 | `accad_walking_extra__Female1_B13_walk_turn_right_45` | 8.32s | 0.573–0.630 | -0.0000 | 64.7% | 7.6° | `-0.00..+1.06` | 5.7 | [npz](npz/accad_walking_extra__Female1_B13_walk_turn_right_45.npz) · [mp4](replay/accad_walking_extra__Female1_B13_walk_turn_right_45.mp4) |
| 018 | `accad_walking_extra__Female1_B14_walk_turn_right_135` | 8.98s | 0.572–0.629 | -0.0000 | 82.9% | 11.3° | `+0.06..+1.06` | 7.5 | [npz](npz/accad_walking_extra__Female1_B14_walk_turn_right_135.npz) · [mp4](replay/accad_walking_extra__Female1_B14_walk_turn_right_135.mp4) |
| 019 | `accad_walking_extra__Female1_B15_walk_turn_around` | 10.62s | 0.574–0.622 | -0.0000 | 85.3% | 8.7° | `+0.00..+1.05` | 5.9 | [npz](npz/accad_walking_extra__Female1_B15_walk_turn_around.npz) · [mp4](replay/accad_walking_extra__Female1_B15_walk_turn_around.mp4) |
| 020 | `accad_walking_extra__Female1_B16_walk_turn_change_direction` | 11.04s | 0.569–0.633 | -0.0000 | 78.4% | 8.1° | `-0.03..+1.06` | 6.3 | [npz](npz/accad_walking_extra__Female1_B16_walk_turn_change_direction.npz) · [mp4](replay/accad_walking_extra__Female1_B16_walk_turn_change_direction.mp4) |
| 021 | `accad_walking_extra__Female1_B2_walk_to_stand_t2` | 4.92s | 0.575–0.623 | -0.0000 | 84.6% | 8.1° | `-0.01..+0.95` | 5.4 | [npz](npz/accad_walking_extra__Female1_B2_walk_to_stand_t2.npz) · [mp4](replay/accad_walking_extra__Female1_B2_walk_to_stand_t2.mp4) |
| 022 | `accad_walking_extra__Female1_B5_walk_backwards` | 11.54s | 0.582–0.637 | -0.0000 | 69.0% | 9.6° | `-1.00..+0.01` | 6.5 | [npz](npz/accad_walking_extra__Female1_B5_walk_backwards.npz) · [mp4](replay/accad_walking_extra__Female1_B5_walk_backwards.mp4) |
| 023 | `accad_walking_extra__Female1_B6_walk_backwards_to_stand` | 8.18s | 0.590–0.625 | -0.0000 | 87.3% | 9.1° | `-0.77..+0.04` | 7.1 | [npz](npz/accad_walking_extra__Female1_B6_walk_backwards_to_stand.npz) · [mp4](replay/accad_walking_extra__Female1_B6_walk_backwards_to_stand.mp4) |
| 024 | `accad_walking_extra__Female1_B7_walk_backwards_turn_forwards` | 8.66s | 0.575–0.638 | -0.0000 | 63.5% | 9.7° | `-0.86..+1.14` | 6.2 | [npz](npz/accad_walking_extra__Female1_B7_walk_backwards_turn_forwards.npz) · [mp4](replay/accad_walking_extra__Female1_B7_walk_backwards_turn_forwards.mp4) |
| 025 | `accad_walking_extra__Female1_B9_walk_turn_left_90` | 7.12s | 0.570–0.626 | -0.0000 | 84.6% | 10.1° | `-0.01..+1.03` | 5.7 | [npz](npz/accad_walking_extra__Female1_B9_walk_turn_left_90.npz) · [mp4](replay/accad_walking_extra__Female1_B9_walk_turn_left_90.mp4) |
| 026 | `accad_walking_extra__Male1_Walk_B10_turn_left_45` | 8.44s | 0.591–0.631 | -0.0000 | 84.8% | 10.5° | `-0.49..+0.96` | 4.9 | [npz](npz/accad_walking_extra__Male1_Walk_B10_turn_left_45.npz) · [mp4](replay/accad_walking_extra__Male1_Walk_B10_turn_left_45.mp4) |
| 027 | `accad_walking_extra__Male1_Walk_B13_turn_right_45` | 9.32s | 0.591–0.625 | -0.0000 | 84.5% | 14.2° | `-0.10..+0.98` | 4.7 | [npz](npz/accad_walking_extra__Male1_Walk_B13_turn_right_45.npz) · [mp4](replay/accad_walking_extra__Male1_Walk_B13_turn_right_45.mp4) |
| 028 | `accad_walking_extra__Male1_Walk_B15_turn_around` | 11.40s | 0.586–0.628 | -0.0000 | 82.6% | 11.6° | `-0.02..+0.95` | 4.8 | [npz](npz/accad_walking_extra__Male1_Walk_B15_turn_around.npz) · [mp4](replay/accad_walking_extra__Male1_Walk_B15_turn_around.mp4) |
| 029 | `accad_walking_extra__Male1_Walk_B16_turn_change` | 12.12s | 0.588–0.633 | -0.0000 | 86.5% | 12.8° | `-0.13..+0.91` | 4.8 | [npz](npz/accad_walking_extra__Male1_Walk_B16_turn_change.npz) · [mp4](replay/accad_walking_extra__Male1_Walk_B16_turn_change.mp4) |
| 030 | `accad_walking_extra__Male1_Walk_B4_stand_to_walk_back` | 12.98s | 0.595–0.627 | -0.0000 | 85.4% | 7.8° | `-0.79..+0.01` | 6.2 | [npz](npz/accad_walking_extra__Male1_Walk_B4_stand_to_walk_back.npz) · [mp4](replay/accad_walking_extra__Male1_Walk_B4_stand_to_walk_back.mp4) |
| 031 | `accad_walking_extra__Male2_B10_turn_left_45` | 6.00s | 0.560–0.623 | -0.0000 | 96.0% | 9.3° | `+0.00..+1.31` | 8.3 | [npz](npz/accad_walking_extra__Male2_B10_turn_left_45.npz) · [mp4](replay/accad_walking_extra__Male2_B10_turn_left_45.mp4) |
| 032 | `accad_walking_extra__Male2_B11_turn_left_135` | 6.50s | 0.562–0.617 | -0.0000 | 93.2% | 10.6° | `+0.02..+1.34` | 12.2 | [npz](npz/accad_walking_extra__Male2_B11_turn_left_135.npz) · [mp4](replay/accad_walking_extra__Male2_B11_turn_left_135.mp4) |
| 033 | `accad_walking_extra__Male2_B13_turn_right_90` | 5.62s | 0.564–0.623 | -0.0000 | 60.9% | 9.8° | `+0.02..+1.35` | 6.0 | [npz](npz/accad_walking_extra__Male2_B13_turn_right_90.npz) · [mp4](replay/accad_walking_extra__Male2_B13_turn_right_90.mp4) |
| 034 | `accad_walking_extra__Male2_B14_turn_right_45_t2` | 5.82s | 0.568–0.619 | -0.0000 | 76.6% | 11.7° | `-0.00..+1.38` | 6.6 | [npz](npz/accad_walking_extra__Male2_B14_turn_right_45_t2.npz) · [mp4](replay/accad_walking_extra__Male2_B14_turn_right_45_t2.mp4) |
| 035 | `accad_walking_extra__Male2_B15_turn_around` | 7.52s | 0.562–0.627 | -0.0000 | 73.4% | 10.8° | `-0.12..+1.37` | 10.9 | [npz](npz/accad_walking_extra__Male2_B15_turn_around.npz) · [mp4](replay/accad_walking_extra__Male2_B15_turn_around.mp4) |
| 036 | `accad_walking_extra__Male2_B4_stand_to_walk_backwards` | 4.62s | 0.576–0.628 | -0.0000 | 79.2% | 9.5° | `-1.27..+0.05` | 3.9 | [npz](npz/accad_walking_extra__Male2_B4_stand_to_walk_backwards.npz) · [mp4](replay/accad_walking_extra__Male2_B4_stand_to_walk_backwards.mp4) |
| 037 | `accad_walking_extra__Male2_B9_turn_left_90` | 5.04s | 0.564–0.615 | -0.0000 | 94.8% | 10.7° | `+0.07..+1.26` | 6.7 | [npz](npz/accad_walking_extra__Male2_B9_turn_left_90.npz) · [mp4](replay/accad_walking_extra__Male2_B9_turn_left_90.mp4) |
| 038 | `cmu_capability_candidates__CMU_111_26_side_left` | 2.02s | 0.595–0.617 | -0.0000 | 100.0% | 7.9° | `-0.04..+0.11` | 2.5 | [npz](npz/cmu_capability_candidates__CMU_111_26_side_left.npz) · [mp4](replay/cmu_capability_candidates__CMU_111_26_side_left.mp4) |
| 039 | `cmu_capability_candidates__CMU_111_26_side_right` | 2.06s | 0.593–0.620 | -0.0000 | 100.0% | 10.2° | `-0.11..+0.08` | 2.3 | [npz](npz/cmu_capability_candidates__CMU_111_26_side_right.npz) · [mp4](replay/cmu_capability_candidates__CMU_111_26_side_right.mp4) |
| 040 | `cmu_capability_candidates__CMU_35_27_side_left` | 2.02s | 0.607–0.618 | -0.0000 | 100.0% | 5.2° | `-0.05..+0.05` | 3.9 | [npz](npz/cmu_capability_candidates__CMU_35_27_side_left.npz) · [mp4](replay/cmu_capability_candidates__CMU_35_27_side_left.mp4) |
| 041 | `cmu_capability_candidates__CMU_35_27_side_right` | 2.06s | 0.611–0.630 | -0.0000 | 83.5% | 3.9° | `-0.08..+0.01` | 3.0 | [npz](npz/cmu_capability_candidates__CMU_35_27_side_right.npz) · [mp4](replay/cmu_capability_candidates__CMU_35_27_side_right.mp4) |
| 042 | `cmu_capability_candidates__CMU_40_02_arc_left` | 2.42s | 0.590–0.629 | -0.0000 | 86.0% | 7.6° | `-0.61..+0.82` | 4.8 | [npz](npz/cmu_capability_candidates__CMU_40_02_arc_left.npz) · [mp4](replay/cmu_capability_candidates__CMU_40_02_arc_left.mp4) |
| 043 | `cmu_capability_candidates__CMU_40_02_arc_right` | 2.40s | 0.592–0.620 | -0.0000 | 82.5% | 6.5° | `-0.46..+0.76` | 4.7 | [npz](npz/cmu_capability_candidates__CMU_40_02_arc_right.npz) · [mp4](replay/cmu_capability_candidates__CMU_40_02_arc_right.mp4) |
| 044 | `cmu_capability_candidates__CMU_41_02_arc_left` | 2.36s | 0.599–0.620 | -0.0000 | 94.1% | 7.4° | `-0.24..+0.68` | 4.8 | [npz](npz/cmu_capability_candidates__CMU_41_02_arc_left.npz) · [mp4](replay/cmu_capability_candidates__CMU_41_02_arc_left.mp4) |
| 045 | `cmu_capability_candidates__CMU_41_02_arc_right` | 2.36s | 0.600–0.624 | -0.0000 | 82.2% | 5.0° | `-0.04..+0.57` | 4.7 | [npz](npz/cmu_capability_candidates__CMU_41_02_arc_right.npz) · [mp4](replay/cmu_capability_candidates__CMU_41_02_arc_right.mp4) |
| 046 | `cmu_capability_candidates__CMU_41_03_sidestep_right` | 2.44s | 0.597–0.618 | -0.0000 | 90.2% | 5.7° | `-0.08..+0.10` | 3.2 | [npz](npz/cmu_capability_candidates__CMU_41_03_sidestep_right.npz) · [mp4](replay/cmu_capability_candidates__CMU_41_03_sidestep_right.mp4) |
| 047 | `cmu_capability_candidates__CMU_69_16_pivot` | 9.42s | 0.604–0.626 | -0.0000 | 90.0% | 7.8° | `-0.11..+0.19` | 3.2 | [npz](npz/cmu_capability_candidates__CMU_69_16_pivot.npz) · [mp4](replay/cmu_capability_candidates__CMU_69_16_pivot.mp4) |
| 048 | `cmu_capability_candidates__CMU_69_17_pivot` | 8.34s | 0.604–0.624 | -0.0000 | 87.1% | 6.9° | `-0.10..+0.12` | 2.2 | [npz](npz/cmu_capability_candidates__CMU_69_17_pivot.npz) · [mp4](replay/cmu_capability_candidates__CMU_69_17_pivot.mp4) |
| 049 | `cmu_capability_candidates__CMU_69_18_pivot` | 8.80s | 0.606–0.624 | -0.0000 | 93.9% | 9.8° | `-0.17..+0.09` | 3.3 | [npz](npz/cmu_capability_candidates__CMU_69_18_pivot.npz) · [mp4](replay/cmu_capability_candidates__CMU_69_18_pivot.mp4) |
| 050 | `cmu_capability_candidates__CMU_69_19_pivot` | 9.34s | 0.605–0.626 | -0.0000 | 94.6% | 9.7° | `-0.13..+0.09` | 3.2 | [npz](npz/cmu_capability_candidates__CMU_69_19_pivot.npz) · [mp4](replay/cmu_capability_candidates__CMU_69_19_pivot.mp4) |
| 051 | `cmu_capability_candidates__CMU_76_10_pivot_right` | 2.16s | 0.606–0.614 | -0.0000 | 100.0% | 3.4° | `-0.04..+0.21` | 1.4 | [npz](npz/cmu_capability_candidates__CMU_76_10_pivot_right.npz) · [mp4](replay/cmu_capability_candidates__CMU_76_10_pivot_right.mp4) |
| 052 | `cmu_locomotion__CMU_82_08` | 14.18s | 0.585–0.628 | -0.0000 | 94.4% | 6.0° | `-0.05..+0.88` | 5.0 | [npz](npz/cmu_locomotion__CMU_82_08.npz) · [mp4](replay/cmu_locomotion__CMU_82_08.mp4) |
| 053 | `cmu_locomotion__CMU_82_14` | 7.58s | 0.556–0.627 | -0.0000 | 83.9% | 6.1° | `+0.02..+1.06` | 5.8 | [npz](npz/cmu_locomotion__CMU_82_14.npz) · [mp4](replay/cmu_locomotion__CMU_82_14.mp4) |
| 054 | `cmu_locomotion__CMU_91_10` | 8.02s | 0.591–0.613 | -0.0000 | 100.0% | 5.3° | `-0.15..+0.55` | 3.7 | [npz](npz/cmu_locomotion__CMU_91_10.npz) · [mp4](replay/cmu_locomotion__CMU_91_10.mp4) |
| 055 | `cmu_locomotion__CMU_91_27` | 8.02s | 0.583–0.617 | -0.0000 | 100.0% | 7.1° | `-0.18..+0.69` | 4.1 | [npz](npz/cmu_locomotion__CMU_91_27.npz) · [mp4](replay/cmu_locomotion__CMU_91_27.mp4) |
| 056 | `cmu_slow_top25__CMU_107_03` | 8.56s | 0.585–0.619 | -0.0000 | 100.0% | 8.6° | `-0.04..+0.61` | 5.7 | [npz](npz/cmu_slow_top25__CMU_107_03.npz) · [mp4](replay/cmu_slow_top25__CMU_107_03.mp4) |
| 057 | `cmu_slow_top25__CMU_107_05` | 7.20s | 0.586–0.617 | -0.0000 | 100.0% | 7.8° | `-0.03..+0.71` | 4.8 | [npz](npz/cmu_slow_top25__CMU_107_05.npz) · [mp4](replay/cmu_slow_top25__CMU_107_05.mp4) |
| 058 | `cmu_slow_top25__CMU_111_01` | 8.34s | 0.596–0.624 | -0.0000 | 96.9% | 7.6° | `-0.55..+0.43` | 6.2 | [npz](npz/cmu_slow_top25__CMU_111_01.npz) · [mp4](replay/cmu_slow_top25__CMU_111_01.mp4) |
| 059 | `cmu_slow_top25__CMU_111_29` | 4.56s | 0.588–0.647 | -0.0000 | 97.8% | 14.9° | `-0.09..+0.58` | 7.4 | [npz](npz/cmu_slow_top25__CMU_111_29.npz) · [mp4](replay/cmu_slow_top25__CMU_111_29.mp4) |
| 060 | `cmu_slow_top25__CMU_113_01` | 6.98s | 0.596–0.631 | -0.0000 | 79.7% | 6.9° | `-0.78..+0.04` | 5.0 | [npz](npz/cmu_slow_top25__CMU_113_01.npz) · [mp4](replay/cmu_slow_top25__CMU_113_01.mp4) |
| 061 | `cmu_slow_top25__CMU_123_01` | 5.98s | 0.594–0.624 | -0.0000 | 90.0% | 7.0° | `-0.10..+0.73` | 4.8 | [npz](npz/cmu_slow_top25__CMU_123_01.npz) · [mp4](replay/cmu_slow_top25__CMU_123_01.mp4) |
| 062 | `cmu_slow_top25__CMU_123_02` | 6.34s | 0.591–0.627 | -0.0000 | 82.3% | 6.4° | `-0.02..+0.73` | 4.6 | [npz](npz/cmu_slow_top25__CMU_123_02.npz) · [mp4](replay/cmu_slow_top25__CMU_123_02.mp4) |
| 063 | `cmu_slow_top25__CMU_123_12` | 6.64s | 0.596–0.626 | -0.0000 | 81.9% | 7.0° | `-0.07..+0.71` | 5.5 | [npz](npz/cmu_slow_top25__CMU_123_12.npz) · [mp4](replay/cmu_slow_top25__CMU_123_12.mp4) |
| 064 | `cmu_slow_top25__CMU_132_47` | 12.60s | 0.583–0.619 | -0.0000 | 98.4% | 7.4° | `-0.03..+0.49` | 4.7 | [npz](npz/cmu_slow_top25__CMU_132_47.npz) · [mp4](replay/cmu_slow_top25__CMU_132_47.mp4) |
| 065 | `cmu_slow_top25__CMU_132_48` | 13.56s | 0.582–0.617 | -0.0000 | 100.0% | 7.9° | `-0.00..+0.41` | 6.1 | [npz](npz/cmu_slow_top25__CMU_132_48.npz) · [mp4](replay/cmu_slow_top25__CMU_132_48.mp4) |
| 066 | `cmu_slow_top25__CMU_136_25` | 14.92s | 0.587–0.623 | -0.0000 | 91.3% | 9.3° | `-0.53..+0.02` | 4.1 | [npz](npz/cmu_slow_top25__CMU_136_25.npz) · [mp4](replay/cmu_slow_top25__CMU_136_25.mp4) |
| 067 | `cmu_slow_top25__CMU_136_26` | 11.86s | 0.590–0.624 | -0.0000 | 92.6% | 10.8° | `-0.56..+0.04` | 4.3 | [npz](npz/cmu_slow_top25__CMU_136_26.npz) · [mp4](replay/cmu_slow_top25__CMU_136_26.mp4) |
| 068 | `cmu_slow_top25__CMU_70_01` | 5.98s | 0.597–0.627 | -0.0000 | 87.3% | 9.1° | `-0.10..+0.74` | 4.6 | [npz](npz/cmu_slow_top25__CMU_70_01.npz) · [mp4](replay/cmu_slow_top25__CMU_70_01.mp4) |
| 069 | `cmu_slow_top25__CMU_70_02` | 6.34s | 0.590–0.630 | -0.0000 | 82.3% | 6.3° | `-0.02..+0.75` | 4.6 | [npz](npz/cmu_slow_top25__CMU_70_02.npz) · [mp4](replay/cmu_slow_top25__CMU_70_02.mp4) |
| 070 | `cmu_slow_top25__CMU_73_02` | 6.34s | 0.590–0.630 | -0.0000 | 82.3% | 6.3° | `-0.02..+0.75` | 4.6 | [npz](npz/cmu_slow_top25__CMU_73_02.npz) · [mp4](replay/cmu_slow_top25__CMU_73_02.mp4) |
| 071 | `cmu_slow_top25__CMU_74_20` | 9.60s | 0.588–0.625 | -0.0000 | 95.2% | 12.6° | `-0.04..+0.69` | 3.3 | [npz](npz/cmu_slow_top25__CMU_74_20.npz) · [mp4](replay/cmu_slow_top25__CMU_74_20.mp4) |
| 072 | `cmu_slow_top25__CMU_84_20` | 9.60s | 0.587–0.628 | -0.0000 | 86.0% | 10.2° | `-0.03..+0.69` | 3.7 | [npz](npz/cmu_slow_top25__CMU_84_20.npz) · [mp4](replay/cmu_slow_top25__CMU_84_20.mp4) |
| 073 | `from_g1_walk__120_19` | 106.62s | 0.586–0.630 | -0.0000 | 94.5% | 8.3° | `-0.19..+0.60` | 3.9 | [npz](npz/from_g1_walk__120_19.npz) · [mp4](replay/from_g1_walk__120_19.mp4) |
| 074 | `from_g1_walk__120_20` | 89.46s | 0.587–0.624 | -0.0000 | 95.2% | 8.9° | `-0.17..+0.67` | 4.4 | [npz](npz/from_g1_walk__120_20.npz) · [mp4](replay/from_g1_walk__120_20.mp4) |
| 075 | `from_g1_walk__15_03` | 104.60s | 0.588–0.642 | -0.0000 | 66.5% | 10.1° | `-0.24..+0.96` | 7.5 | [npz](npz/from_g1_walk__15_03.npz) · [mp4](replay/from_g1_walk__15_03.mp4) |
| 076 | `from_g1_walk__15_14` | 74.90s | 0.589–0.643 | -0.0000 | 66.7% | 10.3° | `-0.42..+0.98` | 7.0 | [npz](npz/from_g1_walk__15_14.npz) · [mp4](replay/from_g1_walk__15_14.mp4) |
| 077 | `from_g1_walk__35_27` | 81.74s | 0.593–0.639 | -0.0000 | 80.5% | 9.5° | `-0.60..+0.88` | 6.6 | [npz](npz/from_g1_walk__35_27.npz) · [mp4](replay/from_g1_walk__35_27.mp4) |
| 078 | `from_g1_walk__86_10__slow00_09s_13s` | 3.64s | 0.582–0.627 | -0.0000 | 85.7% | 8.1° | `+0.38..+0.71` | 4.6 | [npz](npz/from_g1_walk__86_10__slow00_09s_13s.npz) · [mp4](replay/from_g1_walk__86_10__slow00_09s_13s.mp4) |
| 079 | `from_g1_walk__HDM_bk_01-01_01_120` | 85.70s | 0.569–0.632 | -0.0000 | 95.1% | 23.2° | `-0.87..+0.94` | 12.4 | [npz](npz/from_g1_walk__HDM_bk_01-01_01_120.npz) · [mp4](replay/from_g1_walk__HDM_bk_01-01_01_120.mp4) |
| 080 | `from_g1_walk__HDM_bk_01-01_02_120` | 72.90s | 0.567–0.631 | -0.0000 | 94.4% | 24.4° | `-0.91..+0.96` | 7.6 | [npz](npz/from_g1_walk__HDM_bk_01-01_02_120.npz) · [mp4](replay/from_g1_walk__HDM_bk_01-01_02_120.mp4) |
| 081 | `from_g1_walk__HDM_bk_01-01_03_120__slow00_53s_58s` | 5.58s | 0.588–0.622 | -0.0000 | 96.8% | 8.5° | `+0.16..+0.72` | 5.2 | [npz](npz/from_g1_walk__HDM_bk_01-01_03_120__slow00_53s_58s.npz) · [mp4](replay/from_g1_walk__HDM_bk_01-01_03_120__slow00_53s_58s.mp4) |
| 082 | `from_g1_walk__HDM_dg_01-01_01_120__slow00_46s_50s` | 4.32s | 0.576–0.619 | -0.0000 | 92.1% | 8.0° | `+0.21..+0.76` | 4.7 | [npz](npz/from_g1_walk__HDM_dg_01-01_01_120__slow00_46s_50s.npz) · [mp4](replay/from_g1_walk__HDM_dg_01-01_01_120__slow00_46s_50s.mp4) |
| 083 | `from_g1_walk__HDM_dg_01-03_03_120` | 29.88s | 0.555–0.656 | -0.0000 | 73.6% | 19.0° | `-0.40..+1.84` | 11.7 | [npz](npz/from_g1_walk__HDM_dg_01-03_03_120.npz) · [mp4](replay/from_g1_walk__HDM_dg_01-03_03_120.mp4) |
| 084 | `from_g1_walk__HDM_mm_01-01_01_120__slow00_44s_50s` | 5.64s | 0.587–0.619 | -0.0000 | 92.9% | 9.1° | `+0.22..+0.66` | 3.2 | [npz](npz/from_g1_walk__HDM_mm_01-01_01_120__slow00_44s_50s.npz) · [mp4](replay/from_g1_walk__HDM_mm_01-01_01_120__slow00_44s_50s.mp4) |
| 085 | `from_g1_walk__HDM_mm_01-01_01_120__slow01_59s_65s` | 6.10s | 0.564–0.610 | -0.0000 | 98.7% | 8.8° | `+0.21..+0.69` | 2.8 | [npz](npz/from_g1_walk__HDM_mm_01-01_01_120__slow01_59s_65s.npz) · [mp4](replay/from_g1_walk__HDM_mm_01-01_01_120__slow01_59s_65s.mp4) |
| 086 | `from_g1_walk__HDM_mm_01-01_02_120__slow00_42s_48s` | 6.36s | 0.591–0.619 | -0.0000 | 98.7% | 7.2° | `+0.09..+0.57` | 3.8 | [npz](npz/from_g1_walk__HDM_mm_01-01_02_120__slow00_42s_48s.npz) · [mp4](replay/from_g1_walk__HDM_mm_01-01_02_120__slow00_42s_48s.mp4) |
| 087 | `from_g1_walk__HDM_mm_01-03_01_120` | 32.74s | 0.559–0.647 | -0.0000 | 75.1% | 19.9° | `-0.35..+1.76` | 9.1 | [npz](npz/from_g1_walk__HDM_mm_01-03_01_120.npz) · [mp4](replay/from_g1_walk__HDM_mm_01-03_01_120.mp4) |
| 088 | `from_g1_walk__HDM_mm_01-03_02_120` | 33.52s | 0.561–0.642 | -0.0000 | 79.8% | 23.0° | `-0.18..+1.62` | 9.0 | [npz](npz/from_g1_walk__HDM_mm_01-03_02_120.npz) · [mp4](replay/from_g1_walk__HDM_mm_01-03_02_120.mp4) |
| 089 | `from_g1_walk__HDM_tr_03-01_01_120` | 78.84s | 0.544–0.624 | -0.0000 | 96.7% | 14.8° | `-0.91..+0.93` | 5.8 | [npz](npz/from_g1_walk__HDM_tr_03-01_01_120.npz) · [mp4](replay/from_g1_walk__HDM_tr_03-01_01_120.mp4) |
| 090 | `hdm05_capability_candidates__HDM05_bk01_sidestep_pause_switch` | 7.54s | 0.587–0.627 | -0.0000 | 97.3% | 8.4° | `-0.16..+0.39` | 4.4 | [npz](npz/hdm05_capability_candidates__HDM05_bk01_sidestep_pause_switch.npz) · [mp4](replay/hdm05_capability_candidates__HDM05_bk01_sidestep_pause_switch.mp4) |
| 091 | `hdm05_capability_candidates__HDM05_bk02_slow_back` | 2.54s | 0.597–0.627 | -0.0000 | 93.7% | 7.8° | `-0.60..+0.11` | 4.4 | [npz](npz/hdm05_capability_candidates__HDM05_bk02_slow_back.npz) · [mp4](replay/hdm05_capability_candidates__HDM05_bk02_slow_back.mp4) |
| 092 | `hdm05_capability_candidates__HDM05_bk02_slow_forward` | 2.62s | 0.565–0.622 | -0.0000 | 100.0% | 12.6° | `-0.37..+0.43` | 4.2 | [npz](npz/hdm05_capability_candidates__HDM05_bk02_slow_forward.npz) · [mp4](replay/hdm05_capability_candidates__HDM05_bk02_slow_forward.mp4) |
| 093 | `hdm05_capability_candidates__HDM05_tr01_pivot_left` | 2.38s | 0.600–0.619 | -0.0000 | 100.0% | 13.2° | `-0.11..+0.35` | 2.9 | [npz](npz/hdm05_capability_candidates__HDM05_tr01_pivot_left.npz) · [mp4](replay/hdm05_capability_candidates__HDM05_tr01_pivot_left.mp4) |
| 094 | `hdm05_capability_candidates__HDM05_tr01_sidestep_pause_switch` | 8.10s | 0.574–0.622 | -0.0000 | 100.0% | 9.9° | `-0.07..+0.23` | 3.2 | [npz](npz/hdm05_capability_candidates__HDM05_tr01_sidestep_pause_switch.npz) · [mp4](replay/hdm05_capability_candidates__HDM05_tr01_sidestep_pause_switch.mp4) |
| 095 | `hdm05_capability_candidates__HDM05_tr03_diagonal_left` | 2.62s | 0.576–0.616 | -0.0000 | 100.0% | 6.1° | `+0.01..+0.23` | 2.9 | [npz](npz/hdm05_capability_candidates__HDM05_tr03_diagonal_left.npz) · [mp4](replay/hdm05_capability_candidates__HDM05_tr03_diagonal_left.mp4) |
| 096 | `hdm05_locomotion__HDM05_back_01` | 4.52s | 0.594–0.620 | -0.0000 | 94.2% | 9.4° | `-0.66..-0.03` | 3.2 | [npz](npz/hdm05_locomotion__HDM05_back_01.npz) · [mp4](replay/hdm05_locomotion__HDM05_back_01.mp4) |
| 097 | `hdm05_locomotion__HDM05_back_02` | 4.52s | 0.591–0.622 | -0.0000 | 85.0% | 9.9° | `-0.83..+0.26` | 3.6 | [npz](npz/hdm05_locomotion__HDM05_back_02.npz) · [mp4](replay/hdm05_locomotion__HDM05_back_02.mp4) |
| 098 | `hdm05_locomotion__HDM05_left_01` | 4.52s | 0.578–0.621 | -0.0000 | 100.0% | 5.2° | `-0.07..+0.13` | 2.8 | [npz](npz/hdm05_locomotion__HDM05_left_01.npz) · [mp4](replay/hdm05_locomotion__HDM05_left_01.mp4) |
| 099 | `hdm05_locomotion__HDM05_left_02` | 4.52s | 0.572–0.620 | -0.0000 | 97.3% | 13.9° | `-0.26..+0.10` | 3.3 | [npz](npz/hdm05_locomotion__HDM05_left_02.npz) · [mp4](replay/hdm05_locomotion__HDM05_left_02.mp4) |
| 100 | `lafan1_locomotion__LAFAN_pause_restart_multiple_s3` | 8.12s | 0.558–0.613 | -0.0000 | 85.5% | 14.9° | `-0.06..+1.54` | 8.5 | [npz](npz/lafan1_locomotion__LAFAN_pause_restart_multiple_s3.npz) · [mp4](replay/lafan1_locomotion__LAFAN_pause_restart_multiple_s3.mp4) |
| 101 | `lafan1_locomotion__LAFAN_slow_walk2_s4` | 9.98s | 0.575–0.625 | -0.0000 | 92.8% | 12.5° | `-0.13..+0.32` | 3.5 | [npz](npz/lafan1_locomotion__LAFAN_slow_walk2_s4.npz) · [mp4](replay/lafan1_locomotion__LAFAN_slow_walk2_s4.mp4) |
| 102 | `lafan1_locomotion__LAFAN_walk_s1` | 7.98s | 0.568–0.615 | -0.0000 | 78.7% | 8.8° | `+0.49..+0.88` | 6.9 | [npz](npz/lafan1_locomotion__LAFAN_walk_s1.npz) · [mp4](replay/lafan1_locomotion__LAFAN_walk_s1.mp4) |
