# PAST-CI-PMBM-Provenance-Aware-Spatiotemporal-Confidence-and-Correlation-Safe-Fusion
PAST-CI-PMBM, a provenance-aware spatiotemporal confidence framework for correlation-safe asynchronous Poisson multi-Bernoulli mixture (PMBM) fusion. Each sensing node maintains a local PMBM posterior and communicates a compact Poisson multi-Bernoulli (PMB) representation enriched with temporal, reliability, and provenance information.
# PAST-CI-PMBM Integrated Validation Package v6

本版本在 v5 的点目标 PMBM、PAST-CI 融合、SACW reference baseline、exact Murty、标准有限集合 GOSPA 和固定滞后 trajectory 状态基础上，进一步整合了用户补充的：

- `Trajectory errors.zip`；
- `Trajectory metric.zip`。

最终形成一套可跨平台运行的、与论文 **Section 6. Experimental Validation** 对齐的 simulation-only 实验系统。

> 研究范围：受控 Monte Carlo 与复杂交通仿真。当前版本不依赖 CARLA/SUMO、V2X-Seq 或 TUMTraf-V2X，也不声称完成真实道路数据泛化验证。

## 1. 补充轨迹代码的筛选结论

### 1.1 `Trajectory metric.zip`

其中 `LPTrajMetric_cluster.m` 对应已发表的有限轨迹集合 LP metric，能够将总误差分解为：

- localization；
- missed trajectories；
- false trajectories；
- trajectory switches。

v6 新增 `trajectory/lp_metric.py`：

- 使用 SciPy `linprog(method="highs")` 求解 LP；
- 复现 MATLAB 代码中的 dummy row/column assignment polytope；
- 复现时间相邻 assignment 权重变化的 switching penalty；
- 使用可行关联图对独立 trajectory clusters 分解求解；
- 输出原始 LP metric、按序列长度归一化的 LP metric 及四类 powered-cost 分解；
- 不依赖 MATLAB Optimization Toolbox。

### 1.2 `Trajectory errors.zip`

该包包含：

- LP metric 的 alive/all-trajectory 包装函数；
- 每个时刻重建 alive object sets 后计算标准 GOSPA 的包装函数；
- 轨迹结果绘图工具。

其中 `ComputeGOSPAerror_*trajectory.m` 并不是具有 switching penalty 的 TGOSPA 定义，而是**逐时刻有限集合 GOSPA 的时间平均**。因此 v6 将其准确命名为：

> `average_alive_set_gospa`

它作为辅助诊断，不替代 published LP trajectory metric。

## 2. 当前端到端运行链路

```text
多目标真值与异构传感器量测
    ↓
每个车辆/路侧节点运行本地 Gaussian point-target PMBM
    ↓
PPP + MBM/PMBM 后验与固定滞后 alive-trajectory state
    ↓
PMBM-to-PMB 通信投影
    ↓
异构采样率、处理/通信时延、抖动、独立/突发丢包和动态拓扑
    ↓
跨节点 Bernoulli 匹配（Hungarian + exact top-K Murty）
    ↓
PAST-CI-PMBM / SACW / CI / WAA / component-level GCI 融合
    ↓
support-preserving PPP fusion 与统一轨迹身份维护
    ↓
finite-set GOSPA + published LP trajectory metric + consistency/calibration/resource evaluation
```

## 3. 关键目录

```text
assignment/                     矩形 Hungarian 与 exact Murty
metrics/gospa.py                标准有限集合 GOSPA
pmbm/                           Gaussian point-target PMBM/PMB
trajectory/filter.py            固定滞后 alive-trajectory state
trajectory/lp_metric.py         published LP trajectory metric Python port
trajectory/per_scan_gospa.py    average alive-set GOSPA diagnostic
trajectory/metrics.py           旧版 time-averaged trajectory-set diagnostic（仅兼容）
fusion/                         posterior adapter、PAST-CI、SACW reference port
experiments/                     主实验、压力实验、消融、关联与轨迹实验
tests/                          单元测试与端到端集成测试
docs/                           代码评估、Section 6 对应、验证报告
third_party/                    用户提供的 MATLAB 参考文件（仅完整包）
manuscript/                     与 v6 代码对齐的论文初稿
outputs_v6_full_smoke/          软件链路验证输出（仅完整包）
```

## 4. 安装

建议 Python 3.10 及以上。

```bash
python -m venv .venv
```

Windows：

```bash
.venv\Scripts\activate
```

Linux/macOS：

```bash
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

## 5. 自动测试

```bash
python -m pytest -q
```

v6 已实际通过 **19 项测试**，包括：

- Hungarian 与 exhaustive reference；
- exact Murty top-K 与穷举排序；
- 标准有限集合 GOSPA；
- LP trajectory metric 参考样例；
- LP metric decomposition identity；
- clustered 与 unclustered LP solution 一致性；
- average alive-set GOSPA；
- 本地 PMBM 递推；
- trajectory PMBM fixed-lag state；
- PMBM-to-PMB-to-PAST-CI 完整链路。

## 6. 运行方式

### 6.1 最小完整检查

```bash
python run_experiments.py \
  --backend pmbm \
  --profile smoke \
  --suite full \
  --output-dir outputs_v6_full_smoke
```

### 6.2 论文九幅图一键生成（推荐）

默认 `--suite paper_figures` 会连续运行主实验和压力实验，并生成 9 幅论文图：

- 3 幅主实验图：`figure_pmbm_gospa_over_time.*`、`figure_pmbm_accuracy_consistency.*`、`figure_pmbm_ppp_expected_count.*`；
- 6 幅压力实验图：`stress_explicit_overlap.*`、`stress_latent_correlation.*`、`stress_mean_latency_ms.*`、`stress_packet_loss.*`、`stress_occlusion_factor.*`、`stress_n_sensors.*`。

```bash
python run_experiments.py \
  --backend pmbm \
  --profile quick \
  --suite paper_figures \
  --output-dir outputs_quick_paper_figures
```

如果不填写 `--suite`，程序也会默认执行 `paper_figures`。运行结束后可查看：

```text
outputs_quick_paper_figures/figures/
outputs_quick_paper_figures/tables/table_figure_manifest.csv
```

### 6.3 仅主实验（三幅图）

```bash
python run_experiments.py \
  --backend pmbm \
  --profile quick \
  --suite main \
  --output-dir outputs_quick_main_only
```

### 6.4 仅压力实验（六幅图）

```bash
python run_experiments.py \
  --backend pmbm \
  --profile quick \
  --suite stress \
  --output-dir outputs_stress
```

### 6.5 消融实验

```bash
python run_experiments.py \
  --backend pmbm \
  --profile quick \
  --suite ablation \
  --output-dir outputs_ablation
```

### 6.6 Assignment 对比

```bash
python run_experiments.py \
  --backend pmbm \
  --profile quick \
  --suite assignment \
  --output-dir outputs_assignment
```

### 6.7 轨迹窗口与 LP metric 实验

```bash
python run_experiments.py \
  --backend pmbm \
  --profile quick \
  --suite trajectory \
  --output-dir outputs_trajectory
```

轨迹实验输出：

- global normalized LP trajectory metric；
- localization/missed/false/switch powered costs；
- local-filter normalized LP metric；
- local trajectory length；
- LP solver runtime；
- ID switches 与 fragmentation。

### 6.8 仅用于快速调试时跳过 LP metric

```bash
python run_experiments.py \
  --backend pmbm \
  --profile smoke \
  --suite main \
  --skip-lp-trajectory
```

正式论文实验不得使用该选项。

### 6.9 论文规模

```bash
python run_experiments.py \
  --backend pmbm \
  --profile publication \
  --suite paper_figures \
  --output-dir outputs_publication_figures
```

推荐顺序：

```text
smoke → quick → standard pilot → 参数冻结 → publication
```

## 7. 轨迹指标输出定义

主表中的关键列包括：

- `lp_trajectory_metric`：未经序列长度归一化的 published LP metric；
- `lp_trajectory_normalized`：将各 p-th-power cost 除以 horizon 后再开 p 次方；
- `lp_trajectory_localization_power`；
- `lp_trajectory_missed_power`；
- `lp_trajectory_false_power`；
- `lp_trajectory_switch_power`；
- `average_alive_set_gospa`：逐时刻有限集合 GOSPA 的时间平均诊断；
- `trajectory_set_gospa_legacy`：v5 旧指标，仅为向后兼容，不建议放入主文。

LP metric 的四个 powered-cost 分量满足：

```text
LP_metric^p = localization_power + missed_power + false_power + switch_power
```

## 8. 方法命名边界

- `SACW-PMBM`：依据用户补充代码中的 spatial confidence proxy 重构，不等同于重新训练的 VAE confidence model。
- `TA-SACW-PMBM`：SACW 加时间对齐。
- `GCI-Reference-Code`：依据补充 SACW 代码重构的参考版本。
- `GCI-PMBM`：匹配 Bernoulli component 的几何融合近似。
- 以上 GCI 基线均不是完整 `powered PMB → cross-product PMBM → PMB projection` 官方密度级复现。
- 本地滤波器保留 fixed-lag alive-trajectory joint Gaussian，但跨节点通信与融合仍是 current-state PMB components。
- published LP metric 用于评价**提取出的轨迹集合**；它并不意味着代码已经实现 distributed trajectory-PMBM density fusion。

## 9. 主要输出

主实验：

- `data/pmbm_frame_metrics.csv`
- `data/pmbm_run_metrics.csv`
- `data/pmbm_local_filter_metrics.csv`
- `data/pmbm_experiment_metadata.json`
- `tables/table_pmbm_main_results.csv`
- `tables/table_pmbm_paired_comparisons.csv`
- `figures/figure_pmbm_*.png`

论文九图 suite（`paper_figures`）：

- `tables/table_pmbm_main_results.csv`
- `tables/table_pmbm_paired_comparisons.csv`
- `tables/table_pmbm_stress.csv`
- `tables/table_figure_manifest.csv`
- `figures/figure_pmbm_*.png`
- `figures/stress_*.png`

完整 suite（`full`，额外生成消融、assignment 和 trajectory 表格）：

- `tables/table_pmbm_ablations.csv`
- `tables/table_assignment_solver.csv`
- `tables/table_trajectory_lag.csv`

附带 smoke 输出仅验证软件链路，不得作为论文最终结果。

## 10. 当前能够与不能够支持的论文声明

### 可以支持

1. 受控 PMBM 仿真中的 unknown-common-information 机制比较；
2. observable ancestry 与 unobserved latent correlation 的独立注入；
3. accuracy-consistency trade-off；
4. 时延、丢包、遮挡、动态拓扑和节点规模压力实验；
5. exact Murty 与 beam-search 对比；
6. published LP trajectory metric 及 switching decomposition；
7. runtime、communication、hypothesis 和 component complexity。

### 不能支持

- 真实道路 V2X 泛化已经验证；
- 完整 distributed trajectory-PMBM density fusion；
- 最新官方 powered-PMB GCI 方法的精确复现；
- 原始摄像头/LiDAR 到检测器与跟踪器的端到端性能。

## 11. 是否仍需补充其他代码

对于当前 simulation-only 方法论文，**不再有必须补充的代码**。

可选增强仅包括：

- 官方 distributed powered-PMB GCI/PMBM 实现；
- 真实 V2X 数据与检测/标定接口；
- 若拟公开第三方 MATLAB 文件，补充明确的再分发授权。

## 12. 许可证与第三方文件

- 新 Python 源码见根目录 `LICENSE`。
- Assignment 原始代码包含 BSD 类许可证。
- GOSPA、LP trajectory metric、trajectory error wrappers 未发现独立的统一再分发许可证；完整包仅供用户本人研究核对。
- 对外公开代码时，建议发布精简源码包，或在获得授权后再加入第三方原文件。

详细说明见 `docs/`。

## Dense GOSPA-over-time figure

The PMBM backend now draws `figure_pmbm_gospa_over_time.*` in a denser manuscript style. By default, when the selected suite includes the main figures and `--steps` is not supplied, the code uses at least 200 fusion epochs through `--main-figure-min-steps 200`. The `smoke` profile is not expanded automatically, and an explicit `--steps` value always takes priority.

Useful commands:

```bash
python run_experiments.py --backend pmbm --profile quick --suite main --output-dir outputs_dense_main
```

```bash
python run_experiments.py --backend pmbm --profile publication --suite paper_figures --output-dir outputs_publication_figures
```

The optional `--plot-dense-factor` only changes the plotted display trace by interpolating between actual fusion epochs; it does not change the raw CSV metrics or statistical analysis. The display trace is saved as `data/pmbm_gospa_over_time_display_trace.csv`.
