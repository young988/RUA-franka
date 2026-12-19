# FR3 Real-Robot OpenRUA Workspace

面向 **Franka FR3 + RealSense D435i（ROS 2 Humble）** 的 OpenRUA 工作区指南。
核心范式：**感知即文件 I/O，操作即写短脚本 + 闭环验证**。

## 1. 启动底座（宿主机 ROS 2 Humble）

```bash
cd /home/young/ros2_ws
source install/setup.bash

# 推荐轨迹 + MoveIt 模式（与 OpenRUA 仿真 Panda 接口最接近）:
ros2 launch franka_policy_runtime robot_base.launch.py \
  robot_ip:=172.16.0.2 load_gripper:=true controller_mode:=trajectory

# 或笛卡尔增量模式（TwistIKController，内置限速 0.30 rad/s / 单步 3 cm）:
ros2 launch franka_policy_runtime robot_base.launch.py \
  robot_ip:=172.16.0.2 load_gripper:=true controller_mode:=cartesian_delta
```

> 使用 conda 环境时，先激活 conda，再 `source /home/young/ros2_ws/install/setup.bash`。

## 2. 精确 ROS 2 接口（来源：`franka_policy_runtime/config/`）

### 坐标系与关节
- Base frame: `fr3_link0`
- TCP frame: `fr3_hand_tcp`
- 关节名（顺序）：`fr3_joint1` .. `fr3_joint7`
- Home 位姿（J4 机械调整为 `-2.95 rad`）：
  ```python
  FR3_READY_JOINTS = [-0.0059, -1.4723, 0.0059, -2.95, -0.0028, 1.6555, 0.8048]
  ```

### 状态与相机话题
- 关节状态：`/joint_states`（聚合）、`/franka/joint_states`（机械臂）
- **夹爪状态**：`/fr3_gripper/joint_states`（不要依赖合并后的 `/joint_states`）
- 外部相机 RGB：`/eye_to_hand_camera/eye_to_hand_camera/color/image_raw`
- 外部相机 Aligned Depth：`/eye_to_hand_camera/eye_to_hand_camera/aligned_depth_to_color/image_raw`
- 外部相机内参：`/eye_to_hand_camera/eye_to_hand_camera/color/camera_info`
- 外部相机光学系：`eye_to_hand_camera_color_optical_frame`
- 腕部相机 RGB：`/eye_in_hand_camera/eye_in_hand_camera/color/image_raw`

### 控制入口
- 轨迹控制 Action：`/fr3_arm_controller/follow_joint_trajectory`（`trajectory` 模式）
- MoveIt IK / 规划：`/compute_ik`，group: `fr3_arm`（`trajectory` 模式）
- 笛卡尔增量：`/policy/cartesian_delta`（`cartesian_delta` 模式，`max_translation_step: 0.03 m`，`max_rotation_step: 0.20 rad`）
- 关节目标：`/policy/joint_target`（`joint_position` 模式，`max_joint_delta: 0.30 rad`）
- 夹爪 Action：`/franka_gripper/move`、`/franka_gripper/grasp`（宽度范围 `0.0 ~ 0.08 m`，默认速度 `0.05 m/s`）

## 3. 安全红线（必须遵守）

1. **先只读感知，再空载悬停，最后接触操作**；首次验证坐标变换时只打印/画图，不发运动指令。
2. **速度与步长限制**：
   - `TwistIKController` 已限制 `max_desired_joint_velocity: 0.30 rad/s`、`max_translation_step: 0.03 m`；
   - `trajectory` 模式下单步关节变化不超过 `0.25 rad`，大角度移动给足时长（≥ 2~4 s），确保端点速度为 0；
   - 任何未知/新脚本默认关节速度 `<= 0.50 rad/s`。
3. **异常退出与回收**：
   - 脚本中使用 `try / except / finally` 与 `SIGINT`/`SIGTERM` 处理；
   - 持物或靠近障碍物中断时先垂直抬升退出碰撞区，不要在悬空状态下直接断开控制或切零力矩。
4. **避免长时间死夹**：夹爪硬顶限位等待不得超过数十秒，防止过热故障。
5. **物理急停**：真机运动前确认急停按钮在手边且刹车已正常释放。

## 4. 推荐 OpenRUA 执行闭环

1. **观察**：运行只读脚本抓取最新 RGB / Depth / CameraInfo / `/fr3_gripper/joint_states` / `tf` 落盘到 `./obs/`。
2. **计算**：写短 Python 脚本做检测、深度反投影与 `fr3_link0` 坐标转换，并在原图上叠加标点保存核验。
3. **执行**：生成限幅的短运动脚本，执行后等待稳定。
4. **验证**：再次拍图落盘确认目标位姿与夹爪状态；未达成则修正重试。
