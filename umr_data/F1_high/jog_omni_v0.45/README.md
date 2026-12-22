# jog_omni_v0.45 · F1-29 全向慢跑参考轨迹

2026-12-22 · Weichai F1-29 · 50 Hz · 1,890 条 · 1,540,220 帧 · 约 8 小时 33 分钟

## 文件和划分

- npz/ 包含原版全部逐条 mjlab 轨迹，保留文件名和原始内容。训练 1,512 条，验证 378 条，945 对严格镜像。使用 index.csv 中的 split 划分，避免验证数据混入训练。
- index.csv 和 manifest.json 按训练、验证顺序排列。速度档为标称值，vx_mean 和 vy_mean 为全片骨盆坐标系均速。dyaw_deg 为解缠后的航向跨度，net_dyaw_deg 为首尾差。时长按 (帧数−1)/50 秒计。足底高度按双脚碰撞网格最低点计算，air_pct 为跑段无支撑百分比。
- 原始动作取自 UMR 重定向步态片段，再合成路径并优化起落轨迹。35 个档位覆盖八向平移、原地转向、前后弧线和侧移转向。无独立零指令原地跑。
- 本包按 slowly_walk_v0 目录结构导出。逐帧控制标签、训练打包数组和验收报告保留在 E:/F1/F1_supermimic/datasets/jog_omni_v0.45/，请勿以标称速度替代动态指令。

## MuJoCo 回放

仅选 8 条，50 FPS 原速，含起步与停步。其余条目的 replay 留空。视频展示参考姿态，不含闭环控制。

- [前进 · fwd90](replay/006_fwd_v09__jog_29_0_fwd90.mp4)
- [后退 · bwd60](replay/010_bwd_v06__jog_29_0_bwd60.mp4)
- [左移 · left50](replay/016_left_v05__jog_29_0_left50.mp4)
- [右前斜跑 · fr60](replay/021_fr_v06__jog_29_0_fr60m.mp4)
- [原地右转 · spin70R](replay/939_spin_v00__jog_29_0_spin70Rm.mp4)
- [前进左转 · arcF80L](replay/942_arcF_v08__jog_29_0_arcF80L.mp4)
- [后退右转 · arcB60R](replay/947_arcB_v06__jog_29_0_arcB60Rm.mp4)
- [左移左转 · sideIn30L](replay/948_sideIn_v03__jog_29_0_sideIn30L.mp4)
