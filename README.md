# RUA-franka

OpenRUA 复现与 Franka FR3 + RealSense D435i (ROS 2 Humble) 真机迁移仓库。

## 目录结构

- `OpenRUA/`：官方上游仓库（已写入 `.gitignore`，本地克隆自 [terminalworld/OpenRUA](https://github.com/terminalworld/OpenRUA)）
- `openrua-demo/`：阶段 1 官方仿真 demo 工作目录

## 环境

- Conda 环境：`openrua`（Python 3.10，`openrua 0.33.3`）
- Docker：`28.5.1`（`DockerRootDir`: `/home/docker`）
- GPU：`RTX 4060 Laptop GPU (8GB)`
- 真机环境：Franka FR3 + RealSense D435i，ROS 2 Humble（`/home/young/ros2_ws`）

## 复现路线

1. **阶段 1：官方仿真 Demo**
   ```bash
   conda activate openrua
   cd ~/rua/openrua-demo
   openrua
   ```
2. **阶段 2：论文 Benchmark 复现**
   - 参考 `OpenRUA/docs/running-experiments.md`
   - 建议优先从 `capbench` 或 `libero_pro` 跑小规模 smoke test，再扩展完整 suite
3. **阶段 3：Franka FR3 真机迁移**
   - 将 OpenRUA 零抽象 ROS 2 工作方式迁移至 `ros2_ws`（可结合 `openrua connect` 或现有 `AGENTS.md` / `CLAUDE.md` 接口文档）
