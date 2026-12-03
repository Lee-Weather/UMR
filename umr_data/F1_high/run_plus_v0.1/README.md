# run_plus_v0.1（二阶段高动态跑步 / 跑转 / 急停 / 推恢复）

- **目标机器人**：Weichai F1-29（29 DoF，`base_link` 根连杆，50 Hz mjlab tracking 格式）
- **数据规模**：**47 条** / **11,243 帧** / **3.75 min**（224.9 s @ 50 Hz）
- **体积**：`npz/` 约 2.9 MB；`replay/` 约 65.4 MB（25 fps，768×512，带顶部实时 HUD）
- **目录结构**：
  - `npz/`：全部 50 Hz 参考轨迹（`.npz`）
  - `replay/`：与 `npz/` 逐条同名的 MuJoCo 参考轨迹回放视频（`.mp4`）
  - `manifest.json`：数据集构建来源与分流清单
  - `index.csv`：逐条物理与速度指标明细表

## 来源与构建说明

- **`f1_umr_stage2` 保留集（22 条）**：一阶段清洗时分流出的高动态片段（ACCAD 跑步/起停跑/倒跑/快速侧移 + LAFAN1 跑步与受推恢复，已剔除 `Martial_E7_super_fast_advance`）。
- **`stage2_in` 跑转补充（13 条）**：新增 12 条 ACCAD 45°/90°/135° 左右跑转、变向、倒跑与 1 条 `CMU_106_03`（已剔除 `HDM_dg_07-01_02_120`）。
- **`lafan1_run_long_umr` 长连续跑步（12 条，`s2l_00`–`s2l_11`）**：由 LAFAN1 长跑序列 UMR 重定向得到，单条最长 `11.66 s`（11 条 ≥ 5 s），将 `vx ≥ 1.5 m/s` 总时长由 `57.9 s` 提升至 `138.7 s`。

## 物理与速度统计总览

| 指标 | 统计值 |
|---|---|
| 接地质量（脚底最低点 `sole_z`） | `p50 = +0.0052 m`，`min = -0.0000 m`（无穿地），触地率（≤1 cm）**62.1%** |
| 骨盆高度 `root_z` | `0.455 – 0.722 m`（中位 `0.580 m`，站姿 `0.61 m`） |
| 躯干倾角 `tilt` | `p95 = 23.1°`，`max = 41.3°` |
| 机体系前进速度 `vx` | `p1=-2.24` / `p5=-1.65` / `p50=+1.76` / `p95=+2.80` / `p99=+3.27` / `max=+4.09 m/s` |
| 机体系侧移 `|vy|` / 转向 `|wz|` | `|vy| p95=0.70, max=2.42 m/s`；`|wz| p95=2.65, max=11.82 rad/s` |
| 单关节角速度 `max|jv|` | `p99 = 12.64 rad/s`，`max = 32.93 rad/s`（F1 电机额定 `14.66 rad/s`） |
| `vx` 速度段帧占比 | 后退(<-0.15): **8.0%** ｜ 站立([-0.15,0.15)): **8.4%** ｜ 慢走([0.15,0.6)): **3.2%** ｜ 中快走([0.6,1.2)): **9.8%** ｜ 快走/起跑([1.2,1.8)): **22.8%** ｜ 跑(≥1.8): **47.6%** |

## 全部 47 条参考轨迹与回放清单

| # | 片段名 | 时长 | `z` 范围 (m) | `sole_min` | 触地率 | `max_tilt` | `vx` (min..max) | `|jv|_max` | 轨迹 / 回放 |
|---:|---|---:|---|---:|---:|---:|---|---:|---|
| 000 | `accad_capability_candidates__Female1_C10_back_run_stop_forward` | 5.10s | 0.512–0.625 | -0.0000 | 70.2% | 30.5° | `-2.41..+3.50` | 14.9 | [npz](npz/accad_capability_candidates__Female1_C10_back_run_stop_forward.npz) · [mp4](replay/accad_capability_candidates__Female1_C10_back_run_stop_forward.mp4) |
| 001 | `accad_capability_candidates__Female1_C24_quick_side_left` | 3.98s | 0.495–0.623 | -0.0000 | 71.9% | 24.5° | `-0.15..+2.22` | 11.3 | [npz](npz/accad_capability_candidates__Female1_C24_quick_side_left.npz) · [mp4](replay/accad_capability_candidates__Female1_C24_quick_side_left.mp4) |
| 002 | `accad_capability_candidates__Female1_C25_quick_side_right` | 4.30s | 0.498–0.609 | -0.0000 | 88.4% | 21.2° | `-0.28..+2.01` | 10.8 | [npz](npz/accad_capability_candidates__Female1_C25_quick_side_right.npz) · [mp4](replay/accad_capability_candidates__Female1_C25_quick_side_right.mp4) |
| 003 | `accad_capability_candidates__Female1_C8_back_run_to_stand` | 4.42s | 0.561–0.640 | -0.0000 | 73.3% | 16.6° | `-2.46..+0.03` | 10.8 | [npz](npz/accad_capability_candidates__Female1_C8_back_run_to_stand.npz) · [mp4](replay/accad_capability_candidates__Female1_C8_back_run_to_stand.mp4) |
| 004 | `accad_capability_candidates__Male2_C9_back_run_turn_forward` | 3.60s | 0.530–0.657 | -0.0000 | 51.1% | 22.4° | `-2.21..+2.54` | 27.9 | [npz](npz/accad_capability_candidates__Male2_C9_back_run_turn_forward.npz) · [mp4](replay/accad_capability_candidates__Male2_C9_back_run_turn_forward.mp4) |
| 005 | `accad_running__C2_Run_to_stand_f1` | 5.34s | 0.546–0.633 | -0.0000 | 84.6% | 21.1° | `-0.04..+3.35` | 24.3 | [npz](npz/accad_running__C2_Run_to_stand_f1.npz) · [mp4](replay/accad_running__C2_Run_to_stand_f1.mp4) |
| 006 | `accad_running__C3_Run_f1` | 1.70s | 0.549–0.668 | -0.0000 | 32.9% | 22.4° | `+2.73..+3.88` | 32.9 | [npz](npz/accad_running__C3_Run_f1.npz) · [mp4](replay/accad_running__C3_Run_f1.mp4) |
| 007 | `accad_running__C4_Run_to_walk_f1` | 3.54s | 0.548–0.640 | -0.0000 | 65.5% | 13.0° | `+0.51..+2.95` | 13.1 | [npz](npz/accad_running__C4_Run_to_walk_f1.npz) · [mp4](replay/accad_running__C4_Run_to_walk_f1.mp4) |
| 008 | `accad_running__C5_Walk_to_run_f1` | 5.42s | 0.525–0.622 | -0.0000 | 74.5% | 25.4° | `-0.08..+3.49` | 12.5 | [npz](npz/accad_running__C5_Walk_to_run_f1.npz) · [mp4](replay/accad_running__C5_Walk_to_run_f1.mp4) |
| 009 | `accad_running__C6_stand_to_run_backwards` | 7.50s | 0.550–0.628 | -0.0000 | 89.1% | 17.2° | `-2.26..+0.07` | 9.9 | [npz](npz/accad_running__C6_stand_to_run_backwards.npz) · [mp4](replay/accad_running__C6_stand_to_run_backwards.mp4) |
| 010 | `accad_running__C7_run_backwards` | 3.10s | 0.571–0.630 | -0.0000 | 53.5% | 13.8° | `-2.59..-0.81` | 10.2 | [npz](npz/accad_running__C7_run_backwards.npz) · [mp4](replay/accad_running__C7_run_backwards.mp4) |
| 011 | `accad_running__M2_C1_stand_to_run` | 4.10s | 0.511–0.641 | -0.0000 | 88.8% | 19.5° | `-0.07..+2.93` | 11.3 | [npz](npz/accad_running__M2_C1_stand_to_run.npz) · [mp4](replay/accad_running__M2_C1_stand_to_run.mp4) |
| 012 | `accad_running__M2_C3_run` | 2.72s | 0.565–0.722 | -0.0000 | 25.0% | 18.1° | `+1.77..+3.05` | 15.2 | [npz](npz/accad_running__M2_C3_run.npz) · [mp4](replay/accad_running__M2_C3_run.mp4) |
| 013 | `accad_running__M2_C4_run_to_walk` | 3.86s | 0.546–0.631 | -0.0000 | 79.8% | 11.5° | `+0.92..+2.41` | 10.5 | [npz](npz/accad_running__M2_C4_run_to_walk.npz) · [mp4](replay/accad_running__M2_C4_run_to_walk.mp4) |
| 014 | `accad_running__M2_C5_walk_to_run` | 3.58s | 0.549–0.680 | -0.0000 | 69.8% | 30.2° | `+1.04..+2.85` | 13.3 | [npz](npz/accad_running__M2_C5_walk_to_run.npz) · [mp4](replay/accad_running__M2_C5_walk_to_run.mp4) |
| 015 | `accad_running__S008_Run1` | 1.82s | 0.506–0.587 | -0.0000 | 82.4% | 35.9° | `-0.02..+4.09` | 17.2 | [npz](npz/accad_running__S008_Run1.npz) · [mp4](replay/accad_running__S008_Run1.mp4) |
| 016 | `accad_running__S009_Sprint1` | 2.22s | 0.540–0.637 | -0.0000 | 77.5% | 27.2° | `+0.32..+2.51` | 12.5 | [npz](npz/accad_running__S009_Sprint1.npz) · [mp4](replay/accad_running__S009_Sprint1.mp4) |
| 017 | `accad_walking__S007_QkWalk1` | 2.56s | 0.551–0.603 | -0.0000 | 100.0% | 24.9° | `+0.20..+2.19` | 12.5 | [npz](npz/accad_walking__S007_QkWalk1.npz) · [mp4](replay/accad_walking__S007_QkWalk1.mp4) |
| 018 | `lafan1_locomotion__LAFAN_run_fast_s4` | 2.98s | 0.550–0.644 | -0.0000 | 34.9% | 25.2° | `+1.33..+2.73` | 10.6 | [npz](npz/lafan1_locomotion__LAFAN_run_fast_s4.npz) · [mp4](replay/lafan1_locomotion__LAFAN_run_fast_s4.mp4) |
| 019 | `lafan1_locomotion__LAFAN_run_moderate_s2` | 2.98s | 0.554–0.640 | -0.0000 | 48.3% | 9.0° | `+1.28..+1.87` | 10.7 | [npz](npz/lafan1_locomotion__LAFAN_run_moderate_s2.npz) · [mp4](replay/lafan1_locomotion__LAFAN_run_moderate_s2.mp4) |
| 020 | `lafan1_recovery__LAFAN_recovery_push_s3` | 9.98s | 0.517–0.630 | -0.0000 | 56.9% | 30.2° | `-0.16..+1.96` | 9.1 | [npz](npz/lafan1_recovery__LAFAN_recovery_push_s3.npz) · [mp4](replay/lafan1_recovery__LAFAN_recovery_push_s3.mp4) |
| 021 | `lafan1_recovery__LAFAN_recovery_push_s5` | 9.98s | 0.509–0.671 | -0.0000 | 52.9% | 41.3° | `-0.05..+2.41` | 10.7 | [npz](npz/lafan1_recovery__LAFAN_recovery_push_s5.npz) · [mp4](replay/lafan1_recovery__LAFAN_recovery_push_s5.mp4) |
| 022 | `s2l_00_L_run1_subject2_3303_3568` | 8.82s | 0.541–0.633 | -0.0000 | 46.5% | 15.2° | `+1.08..+2.19` | 10.4 | [npz](npz/s2l_00_L_run1_subject2_3303_3568.npz) · [mp4](replay/s2l_00_L_run1_subject2_3303_3568.mp4) |
| 023 | `s2l_01_L_run1_subject5_904_1057` | 5.08s | 0.465–0.610 | -0.0000 | 65.4% | 24.8° | `+1.13..+3.03` | 9.1 | [npz](npz/s2l_01_L_run1_subject5_904_1057.npz) · [mp4](replay/s2l_01_L_run1_subject5_904_1057.mp4) |
| 024 | `s2l_02_L_run1_subject5_1617_1891` | 9.12s | 0.513–0.606 | -0.0000 | 57.5% | 23.4° | `+1.04..+2.57` | 9.9 | [npz](npz/s2l_02_L_run1_subject5_1617_1891.npz) · [mp4](replay/s2l_02_L_run1_subject5_1617_1891.mp4) |
| 025 | `s2l_03_L_run1_subject5_1960_2168` | 6.92s | 0.491–0.578 | -0.0000 | 75.1% | 27.9° | `+1.20..+2.28` | 9.8 | [npz](npz/s2l_03_L_run1_subject5_1960_2168.npz) · [mp4](replay/s2l_03_L_run1_subject5_1960_2168.mp4) |
| 026 | `s2l_04_L_run2_subject1_1996_2274` | 9.26s | 0.490–0.621 | -0.0000 | 41.5% | 26.4° | `+1.19..+3.44` | 10.4 | [npz](npz/s2l_04_L_run2_subject1_1996_2274.npz) · [mp4](replay/s2l_04_L_run2_subject1_1996_2274.mp4) |
| 027 | `s2l_05_L_run2_subject1_2342_2493` | 5.02s | 0.484–0.593 | -0.0000 | 55.0% | 33.4° | `+0.86..+2.81` | 10.2 | [npz](npz/s2l_05_L_run2_subject1_2342_2493.npz) · [mp4](replay/s2l_05_L_run2_subject1_2342_2493.mp4) |
| 028 | `s2l_06_L_run2_subject4_534_699` | 5.48s | 0.518–0.621 | -0.0000 | 57.3% | 20.9° | `+1.39..+2.63` | 10.7 | [npz](npz/s2l_06_L_run2_subject4_534_699.npz) · [mp4](replay/s2l_06_L_run2_subject4_534_699.mp4) |
| 029 | `s2l_07_L_run2_subject4_1184_1507` | 10.76s | 0.468–0.622 | -0.0000 | 62.5% | 20.5° | `+1.04..+2.64` | 11.0 | [npz](npz/s2l_07_L_run2_subject4_1184_1507.npz) · [mp4](replay/s2l_07_L_run2_subject4_1184_1507.mp4) |
| 030 | `s2l_08_L_run2_subject4_1554_1747` | 6.42s | 0.476–0.626 | -0.0000 | 62.0% | 26.2° | `+1.65..+2.84` | 10.7 | [npz](npz/s2l_08_L_run2_subject4_1554_1747.npz) · [mp4](replay/s2l_08_L_run2_subject4_1554_1747.mp4) |
| 031 | `s2l_09_L_run2_subject4_3494_3761` | 8.88s | 0.455–0.616 | -0.0000 | 59.7% | 27.0° | `+0.65..+3.37` | 10.3 | [npz](npz/s2l_09_L_run2_subject4_3494_3761.npz) · [mp4](replay/s2l_09_L_run2_subject4_3494_3761.mp4) |
| 032 | `s2l_10_L_run2_subject4_6947_7297` | 11.66s | 0.540–0.634 | -0.0000 | 57.1% | 29.2° | `+1.06..+2.74` | 10.7 | [npz](npz/s2l_10_L_run2_subject4_6947_7297.npz) · [mp4](replay/s2l_10_L_run2_subject4_6947_7297.mp4) |
| 033 | `s2l_11_S_run2_subject4_2484_2577` | 3.08s | 0.549–0.630 | -0.0000 | 61.7% | 31.3° | `+1.33..+2.92` | 10.3 | [npz](npz/s2l_11_S_run2_subject4_2484_2577.npz) · [mp4](replay/s2l_11_S_run2_subject4_2484_2577.mp4) |
| 034 | `stage2_in__ACCAD_Female1_C11_-__run_turn_left_(90)` | 2.32s | 0.524–0.631 | -0.0000 | 65.5% | 16.7° | `+1.11..+2.50` | 12.4 | [npz](npz/stage2_in__ACCAD_Female1_C11_-__run_turn_left_(90).npz) · [mp4](replay/stage2_in__ACCAD_Female1_C11_-__run_turn_left_(90).mp4) |
| 035 | `stage2_in__ACCAD_Female1_C13_-__run_turn_left_(135)` | 2.88s | 0.495–0.632 | -0.0000 | 71.5% | 19.9° | `+0.46..+2.68` | 13.4 | [npz](npz/stage2_in__ACCAD_Female1_C13_-__run_turn_left_(135).npz) · [mp4](replay/stage2_in__ACCAD_Female1_C13_-__run_turn_left_(135).mp4) |
| 036 | `stage2_in__ACCAD_Female1_C14_-__run_turn_right__(90)` | 4.26s | 0.538–0.634 | -0.0000 | 59.6% | 18.6° | `-0.00..+2.27` | 12.7 | [npz](npz/stage2_in__ACCAD_Female1_C14_-__run_turn_right__(90).npz) · [mp4](replay/stage2_in__ACCAD_Female1_C14_-__run_turn_right__(90).mp4) |
| 037 | `stage2_in__ACCAD_Female1_C16_-__run_turn_right__(135)` | 2.36s | 0.515–0.605 | -0.0000 | 66.9% | 30.0° | `+1.03..+2.74` | 12.1 | [npz](npz/stage2_in__ACCAD_Female1_C16_-__run_turn_right__(135).npz) · [mp4](replay/stage2_in__ACCAD_Female1_C16_-__run_turn_right__(135).mp4) |
| 038 | `stage2_in__ACCAD_Male2Ru_C11_-_run_turn_left_90` | 2.82s | 0.497–0.630 | -0.0000 | 63.1% | 18.6° | `+0.60..+2.44` | 28.5 | [npz](npz/stage2_in__ACCAD_Male2Ru_C11_-_run_turn_left_90.npz) · [mp4](replay/stage2_in__ACCAD_Male2Ru_C11_-_run_turn_left_90.mp4) |
| 039 | `stage2_in__ACCAD_Male2Ru_C12_-_run_turn_left_45` | 2.22s | 0.508–0.661 | -0.0000 | 68.5% | 15.0° | `+1.26..+2.80` | 13.9 | [npz](npz/stage2_in__ACCAD_Male2Ru_C12_-_run_turn_left_45.npz) · [mp4](replay/stage2_in__ACCAD_Male2Ru_C12_-_run_turn_left_45.mp4) |
| 040 | `stage2_in__ACCAD_Male2Ru_C13_-_run_turn_left_135` | 3.10s | 0.475–0.627 | -0.0000 | 80.6% | 28.3° | `+0.06..+2.64` | 30.0 | [npz](npz/stage2_in__ACCAD_Male2Ru_C13_-_run_turn_left_135.npz) · [mp4](replay/stage2_in__ACCAD_Male2Ru_C13_-_run_turn_left_135.mp4) |
| 041 | `stage2_in__ACCAD_Male2Ru_C14_-_run_turn_right_90` | 3.18s | 0.513–0.651 | -0.0000 | 41.5% | 26.9° | `+0.44..+2.52` | 15.2 | [npz](npz/stage2_in__ACCAD_Male2Ru_C14_-_run_turn_right_90.npz) · [mp4](replay/stage2_in__ACCAD_Male2Ru_C14_-_run_turn_right_90.mp4) |
| 042 | `stage2_in__ACCAD_Male2Ru_C15_-_run_turn_right_45` | 3.14s | 0.528–0.641 | -0.0000 | 35.7% | 25.5° | `+0.65..+2.61` | 25.2 | [npz](npz/stage2_in__ACCAD_Male2Ru_C15_-_run_turn_right_45.npz) · [mp4](replay/stage2_in__ACCAD_Male2Ru_C15_-_run_turn_right_45.mp4) |
| 043 | `stage2_in__ACCAD_Male2Ru_C16_-_run_turn_right_135` | 3.18s | 0.481–0.662 | -0.0000 | 56.6% | 26.3° | `+0.08..+2.64` | 13.9 | [npz](npz/stage2_in__ACCAD_Male2Ru_C16_-_run_turn_right_135.npz) · [mp4](replay/stage2_in__ACCAD_Male2Ru_C16_-_run_turn_right_135.mp4) |
| 044 | `stage2_in__ACCAD_Male2Ru_C17_-_run_change_direction` | 3.06s | 0.540–0.686 | +0.0000 | 36.6% | 26.5° | `+1.22..+2.81` | 13.3 | [npz](npz/stage2_in__ACCAD_Male2Ru_C17_-_run_change_direction.npz) · [mp4](replay/stage2_in__ACCAD_Male2Ru_C17_-_run_change_direction.mp4) |
| 045 | `stage2_in__ACCAD_Male2Ru_C7_-_run_backwards_t2` | 3.22s | 0.561–0.638 | -0.0000 | 37.3% | 16.9° | `-2.48..-1.01` | 13.7 | [npz](npz/stage2_in__ACCAD_Male2Ru_C7_-_run_backwards_t2.npz) · [mp4](replay/stage2_in__ACCAD_Male2Ru_C7_-_run_backwards_t2.mp4) |
| 046 | `stage2_in__CMU_106_03` | 3.84s | 0.559–0.626 | -0.0000 | 83.3% | 27.1° | `-0.03..+2.33` | 11.3 | [npz](npz/stage2_in__CMU_106_03.npz) · [mp4](replay/stage2_in__CMU_106_03.mp4) |
