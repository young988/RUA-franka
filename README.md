# RUA-franka

Franka FR3 + RealSense D435i（ROS 2 Humble）的多框架 Robot-Use Agent（RUA）评测与复现仓库。

## 目录结构

每个 RUA 框架独立一个子目录，根目录保持干净：

```text
rua/
├── README.md
├── .gitignore
└── openrua/                # OpenRUA (terminalworld/OpenRUA)
    ├── upstream/           # 官方上游仓库（已 gitignore）
    ├── sim-demo/           # 阶段 1：capbench + codex 仿真 demo（runs/ 已 gitignore）
    └── fr3-real/           # 阶段 3：Franka FR3 真机接入（openrua connect）
```

后续测试其他 RUA 框架时，直接新建同级子目录（如 `~/rua/<other-rua>/`）。

## 当前进度

- **OpenRUA 阶段 1（仿真 Demo）**：已用 `openrua/sim-demo/capbench-always.yaml` + `codex` 跑通 `capbench_lift:0 seed0`（`success=True`，`term=self_finished`）。
- **OpenRUA 阶段 3（FR3 真机）**：准备中，走 `openrua connect` 容器接入：
  ```bash
  conda activate openrua
  cd ~/rua/openrua/fr3-real
  openrua connect --agent codex --distro humble
  ```

## 本机环境

- Conda 环境：`openrua`（Python 3.10，`openrua 0.33.3`）
- Docker：`28.5.1`（`DockerRootDir`: `/home/docker`）
- GPU：`RTX 4060 Laptop GPU (8GB)`
- 真机工作区：`/home/young/ros2_ws`（ROS 2 Humble，Franka FR3 `172.16.0.2` + RealSense D435i）
