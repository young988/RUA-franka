# 从一次抓空读懂 OpenRUA

> Pick up the red cube and lift it. 把红色方块拿起来。

| 开始 | 第一次抬手 | 第二次抬手 |
| --- | --- | --- |
| ![桌面红方块](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/workspace/agentview_color.png) | ![手已抬起，方块还在桌面](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/workspace/agent_lift.png) | ![方块被夹在指间](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/workspace/final_agent.png) |
| 估计边长约 40 mm | 指间距约 1.0 mm | 指间距约 40.3 mm |

这是本机已有的 [lift-demo-3](runs/capbench/lift-demo-3/SUMMARY.md)，运行环境是 CaP-Bench 的 Panda 仿真。三个画面取自智能体自己截取的图像。也可以看[外部相机录像](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/videos/agentview.mp4)和[腕部相机录像](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/videos/robot0_eye_in_hand.mp4)。录像按实际时间播放，思考和读文档时画面可能会长时间静止。

**先猜猜第二次是谁决定改变抓法的。** 在 [commands.sh](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/commands.sh#L225) 里，第一次抬手是一句 `ik_move.py`，第二次却变成了[现场写的 ROS 2 发布程序](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/commands.sh#L342)。这个文件由运行记录提取，供事后阅读。要看当时每条命令的输出，打开 [transcript.jsonl](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L234)。

## 1. 任务是怎么交给 Codex 的

本例走的是 `openrua bench`。可以把进程间的关系画成下面这样。

```text
宿主机 Runner ── 启动并收集日志 ──▶ 沙箱里的 Codex 和 Python 工具
    │                                      ⇅ ROS 2
    └── RPC 重置、取任务、评分 ──▶ 仿真容器里的 Bridge
                                     ├─ GraphNode  收动作、发传感器数据
                                     ├─ Engine     将动作交给 robosuite
                                     └─ Monitor    记录步数和成功时刻
```

按以下顺序读 [run_trial()](../OpenRUA/openrua/runner/trial.py#L455)，就能把这张图串起来。下列调用省略了参数和异常处理。

```python
config_path, machine, domain = bring_up(...)
task_language = episode_task(...)
conf = run_preflight(...)
if not conf["ok"]:
    raise RuntimeError(...)
op_meta = operate(..., operator, ...)
if scored:
    score(rec, machine)
```

1. [bench.py](../OpenRUA/openrua/cli/commands/bench.py#L8) 将子命令交给 [runner.main.run](../OpenRUA/openrua/runner/main.py#L149)。配置合并后，[循环](../OpenRUA/openrua/runner/main.py#L288)对每个任务编号和 seed 调一次 `run_trial`。本次是 `capbench_lift / 0 / 0`。看[本轮实际配置](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/config.yaml#L45)可知智能体为 Codex。仅看 [YAML 模板](capbench-always.yaml#L48) 会以为是 Claude。
2. [bring_up](../OpenRUA/openrua/runner/bringup.py#L287) 先启动沙箱，再启动仿真。这个顺序让机器人创建 DDS 通信参与者时就能解析沙箱名称。[workspace.seed](../OpenRUA/openrua/sandbox/workspace.py#L32) 将文档和通用工具复制到工作区，并根据本机配置生成 [machine.yaml](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/workspace/machine.yaml#L20)。
3. [Bridge 入口](../OpenRUA/openrua/robot/sim/bridge/main.py#L93) 把任务加载器、引擎、ROS 节点和监视器接起来。[CapBenchLoader.create](../OpenRUA/openrua/robot/sim/bridge/environments/capbench.py#L44) 从套件名取出 `lift`，构造 CaP-X 环境，取出内部的 robosuite 环境。[start_episode](../OpenRUA/openrua/runner/bringup.py#L153) 通过 RPC 发 `reset` 和 `task_info`，取得开头那句话。这里的 seed 不能固定所有物体的初始位置。
4. [预检](../OpenRUA/openrua/runner/preflight.py#L50) 从沙箱内检查相机、TF、关节状态、动作服务器、IK 等。本次 16 项全部通过。此前 [lift-demo-2](runs/capbench/lift-demo-2/SUMMARY.md) 在相机图像检查就停止了。成功这次采用了 [always 渲染](capbench-always.yaml#L65)，仅凭几次记录无法确定此前故障的唯一原因。
5. [agent_operator](../OpenRUA/openrua/runner/session.py#L228) 管理智能体进程和时间预算。[launcher](../OpenRUA/openrua/agents/launcher.py#L90) 把任务填入[提示词](../OpenRUA/openrua/agents/prompts.py#L14)，[Codex 插件](../OpenRUA/openrua/plugins/agents/codex.py#L91) 在沙箱的 `/workspace` 中运行 `codex exec --json`。提示词让它自行调查机器、完成任务并验证。如何识别红色、往哪抓、何时重试，都由这次会话决定。

## 2. 方块的像素怎么变成抓取点

[最初几条命令](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/commands.sh#L4)先读文档、查询 ROS 图，再对六个视角采集深度和彩色图。[cam_snap.py](../OpenRUA/openrua/sandbox/workspace/tools/perception/cam_snap.py#L49) 通过 `machine.yaml` 找到具体话题，订阅一帧并写文件。深度图另存为保留原始数值的 `.npy`。

**选像素是任务策略。** [第 20 号操作](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/commands.sh#L70)临时写了 OpenCV 程序。下面是等价简写，HSV 的红色横跨色相范围的两端。

```python
hsv = cv2.cvtColor(im, cv2.COLOR_BGR2HSV)
mask = (cv2.inRange(hsv, (0, 70, 30), (12, 255, 255)) |
        cv2.inRange(hsv, (170, 70, 30), (179, 255, 255)))
n, labels, stats, centers = cv2.connectedComponentsWithStats(mask)
```

[俯视图红色区域质心](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L76)为 `(318.7, 294.6)`。智能体取整后执行 `python3 tools/perception/px2world.py birdview 319 295`。

**把像素换成米是通用工具的工作。** [px2world.py](../OpenRUA/openrua/sandbox/workspace/tools/perception/px2world.py#L91) 重新订阅当前对齐深度和 CameraInfo，取深度值 z，通过相机内参反投影，再用 TF 从相机光学系变换到世界系。

```python
p_cam = np.array([(u - cx) * z / fx, (v - cy) * z / fy, z, 1.0])
p = T @ p_cam
```

这里的 z 沿相机光轴，变换后的 `p[2]` 才是世界高度。看[方块表面读数](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L89)和[周围桌面读数](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L119)，方块上表面是 `(0.0052, -0.0037, 0.8382)` 米，桌面高 `0.8000` 米。取高度中点得到 `0.8191` 米，结合侧面观测，首次抓取目标定在 `(0.005, -0.004, 0.820)` 米。像素只给出可见表面，中心需要估算。

## 3. 一条位姿命令怎样驱动七个关节

看[第一次闭爪前的最后一次下降](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/commands.sh#L195)。这是该仿真的历史命令，参数依次为位置、四元数 xyzw、时长和目标点类型。

```bash
python3 tools/action/ik_move.py 0.005 -0.004 0.820 -0.027 0.998 0.000 0.059 2 --at tcp
```

- [ik_move.py](../OpenRUA/openrua/sandbox/workspace/tools/action/ik_move.py#L52) 收到指尖间的目标点 TCP。MoveIt 求的是手部坐标系 `panda_hand` 的位姿，所以先执行 `p_hand = p_tcp - off * R[:, 2]`。这里 `off = 0.1034 m`，第三列表示手的局部 Z 轴在规划系中的方向。此次规划系恰好也是 `world`。
- [求解 IK](../OpenRUA/openrua/sandbox/workspace/tools/action/ik_move.py#L76) 时，以当前七个机械臂关节角为初值，调用 `/compute_ik`。失败就退出，成功后按关节名重排解。这里 MoveIt 负责求目标关节角。
- [fjt_send.py](../OpenRUA/openrua/sandbox/workspace/tools/action/fjt_send.py#L79) 只发送一个带到达时间的关节轨迹点。[Bridge 的 _exec_traj](../OpenRUA/openrua/robot/sim/bridge/ros/controllers.py#L280) 补上当前起点，逐步做关节空间线性插值，最后检查最大关节误差。因此目标点在正上方，也不能保证中间的 TCP 路径是一条竖直线。
- [Robosuite.action](../OpenRUA/openrua/robot/sim/bridge/engines/robosuite.py#L184) 在本任务的绝对关节目标模式下，把 `q + dq` 和持续的夹爪状态拼成 8 维动作，再交给 `env.step(action)`。模型无需逐帧输出八个数字。

## 4. 两次都返回成功，为什么只有一次抓到了

[夹爪回调](../OpenRUA/openrua/robot/sim/bridge/ros/controllers.py#L250) 解释了这个现象。它设置开合状态、推进若干控制步，然后写入以下结果。

```python
goal_handle.succeed()
result = GripperCommand.Result()
result.reached_goal = True
result.stalled = False
```

这里没有测量物体是否在手里，也没有把实测指位填入 `result.position`。从 [第一次回执](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L213) 和 [第二次回执](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L361) 都能看到 `position=0.0000 m`。要判断有没有夹住，可以用两根手指关节位置之差的绝对值，再对照图像。

| 观测时刻 | 第一次 | 第二次 |
| --- | ---: | ---: |
| 刚闭爪 | [34.78 mm](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L223) | [43.92 mm](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L371) |
| 完成抬升 | [1.00 mm](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L248) | [40.27 mm](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L412) |

第一次抬升的[关节轨迹执行成功](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L234)，但方块仍在桌上。看 [bridge.log](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/bridge.log#L24)，第 1 关节从约 +0.212 rad 变到 −2.833 rad，第 7 关节从 +0.214 rad 变到 −2.812 rad。目标只提高了 10 cm，关节姿态却变化很大。记录能证实姿态变化和抓空，无法单独确定掉落原因。

第二次，智能体[重新定位并调整姿态](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/commands.sh#L273)，手竖直朝下，调整偏航，抓取点改为 `(-0.006, -0.002, 0.825)` 米。对齐过程中第 7 关节误差一度达到 [0.4756 rad](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L301)，超过 0.05 rad 容差。它将同一目标位姿的时长从 3 秒延至 4 秒，重新求解并执行，误差降到 [0.0008 rad](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/transcript.jsonl#L312)。

这次闭爪后，为了避免带着方块大幅改变关节姿态，智能体[写了两段局部上移程序](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/commands.sh#L342)。先发 20 条、观察，再发 100 条 `TwistStamped`，每段末尾另发零速度。消息中 `linear.z = 0.05` 是速度，单位 m/s。仿真桥的 [_on_twist](../OpenRUA/openrua/robot/sim/bridge/ros/controllers.py#L147) 对每条消息执行以下计算。

```python
jac = self._jacobian(arm)
dq, *_ = np.linalg.lstsq(jac, v6 * self._control_dt, rcond=1e-3)
self._tick(arm, dq)
```

[雅可比矩阵](../OpenRUA/openrua/robot/sim/bridge/ros/controllers.py#L211) 通过给每个关节施加微小扰动、观察正运动学变化算出。它把 7 个关节的微小变化映射到末端的 6 维运动。这里反过来用最小二乘求当前一步的关节增量。最终位移应读 TF 和图像来确认。该仿真采用[暂停时钟](../OpenRUA/openrua/robot/sim/bridge/ros/node.py#L23)，观察和等待不会让物理世界自行推进。

## 5. 谁给这次任务打分

[Monitor](../OpenRUA/openrua/robot/sim/bridge/rpc.py#L143) 保存原始 `env.step`，用 `_latching_step` 包裹它。每步执行后，在首次达标之前调用 [CapBenchLoader.success](../OpenRUA/openrua/robot/sim/bridge/environments/capbench.py#L99)，最终执行环境原生的 `env._check_success()`。第一次成立时记下步数、仿真时间和墙钟时间。智能体自行结束后，[score](../OpenRUA/openrua/runner/trial.py#L227) 通过 RPC 取回结果。

| [result.json](runs/capbench/lift-demo-3/trials/capbench_lift-0/seed0/result.json#L126) | 这次的值 | 含义 |
| --- | --- | --- |
| `termination` | `self_finished` | 智能体自行结束 |
| `success_at.step` | 889 | 首次满足环境条件，对应仿真时间 44.55 秒 |
| `steps_total` | 964 | 本轮仿真总步数 |
| `success` | `true` | 过程中曾经达标或结束时达标 |
| `success_end_state` | `true` | 结束时仍然达标 |
| `end_state.objects.cube_pos[2]` | 0.86943 m | 评分端读取的方块中心高度 |

相机看到的是方块表面，环境给出的是中心。用终态中心高度减去桌面高度和半个方块边长，可估算底面离桌约 49 mm。这个结果与智能体通过传感器得出的约 5 cm 一致。

## 6. 对照本地 FR3 工程

可以复用“观察、计算、执行、验证”的工作方式。具体接口要按 [FR3 工作区文档](../fr3-real/AGENTS.md) 重新核对。这里仅对照文档，未连接或操作硬件。

| 本次 Panda 仿真 | 本地 FR3 文档 |
| --- | --- |
| 规划系 `world`，目标 `panda_hand` 加 TCP 偏移 | 基座 `fr3_link0`，TCP `fr3_hand_tcp` |
| 夹爪走 `GripperCommand`，从 `/joint_states` 读双指 | 夹爪走 `/franka_gripper/move` 或 `grasp`，读 `/fr3_gripper/joint_states` |
| `/servo_node/delta_twist_cmds` 接收速度 | `cartesian_delta` 模式的 `/policy/cartesian_delta` 接收增量，语义不同 |
| 评分端可读取物体真值 | 需要观测或人工确认，见 [trial.py](../OpenRUA/openrua/runner/trial.py#L519) |

源码链接指向本地 OpenRUA 检出版本 `be7eb6b`。本次记录标注 0.33.3，未记录提交号。本地安装包与检出源码的夹爪状态赋值时机略有差异，两者的回执逻辑一致。本文链接依赖本机的源码和运行记录目录。
