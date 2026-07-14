# manual_ws 실행 가이드 (수동 주행 전용, can0)

이 워크스페이스는 **조이스틱 수동 주행에 필요한 패키지만** 모아둔 순수 manual 전용
워크스페이스입니다. 플리퍼(MD400T)와 Nav2 자율주행 스택(controller_server, EKF,
robot_state_publisher 등)은 코드/설정/의존성까지 전부 빠져 있습니다.

## 구성 패키지 (3개)

- `rmd_x8_driver` — RMD-X8-120 구동모터 CAN 드라이버
- `myahrs_driver` — IMU 드라이버
- `robot_bringup` — `joy_mux_node`, `current_ramp_node`, `stability_monitor_node`
  + `manual_drive.launch.py`

## 구성 노드 (6개)

`joy_node` → `joy_mux_node` → `current_ramp_node` → `rmd_x8_driver` +
`myahrs_driver`(IMU) → `stability_monitor_node`

---

## 1. 빌드

```bash
source /opt/ros/humble/setup.bash
cd ~/manual_ws
rm -rf build install log
colcon build --symlink-install
source install/setup.bash
```

## 2. can0 연결 (USB-CAN 어댑터)

```bash
ip link show can0                                   # 어댑터 인식 확인
sudo ip link set can0 up type can bitrate 1000000   # 1Mbps로 업
ip link show can0                                   # state UP 확인
```

## 3. 실행 전 정리 (중복 노드 방지)

```bash
pkill -f "ros2 launch robot_bringup"
pkill -f "joy_node"; pkill -f "joy_mux_node"
pkill -f "current_ramp_node"; pkill -f "stability_monitor_node"
pkill -f "rmd_x8_driver_node"; pkill -f "myahrs_driver_node"
sleep 1
ros2 node list   # 아무것도 안 나와야 정상
```

## 4. 실행

```bash
ros2 launch robot_bringup manual_drive.launch.py
```

(`can_interface` 기본값이 이미 `can0`라 별도 인자 없이 그대로 실행하면 됩니다.)

## 5. 확인

```bash
ros2 node list     # 6개 노드 정상 기동 확인
ros2 topic list    # /flipper_*, /cmd_vel_auto 등 자율주행/플리퍼 토픽 없어야 정상
```

## 6. 구동 속도 프리셋 (조이스틱 L1/R1)

- **R1**: 한 단계 가속 (40% → 70% → 100%, 정격 700dps 기준)
- **L1**: 한 단계 감속
- 기본값은 시작 시 자동으로 40%(280dps)로 설정됨
- 확인/수동 조정:
  ```bash
  ros2 param get /rmd_x8_driver max_wheel_speed_dps
  ros2 param set /rmd_x8_driver max_wheel_speed_dps 700.0   # 100% 강제 지정 시
  ```

## 7. 종료

```bash
pkill -f "ros2 launch robot_bringup"
ros2 daemon stop   # 노드 목록이 stale하게 남을 때만
```

---

## 안전 주의사항

- **100% 프리셋(정격 700dps)은 안전장치 없이 즉시 전환됩니다.** 처음 가동 시
  반드시 리프트 위에서 40%/70%부터 단계적으로 확인 후 100%를 시도하세요.
- `/cmd_vel_safety` 경로(자세 임계각·과전류 비상 개입)는 `joy_mux_node`와
  무관하게 항상 활성 상태입니다.
- 조이스틱 SHARE 버튼(자율/수동 전환)은 **누르지 마세요.** 이 워크스페이스엔
  자율주행 명령 소스가 아예 없어서, AUTONOMOUS로 전환되면 조이스틱 입력이
  무시됩니다 (0.3초 후 안전상 속도 0 고정). 다시 SHARE를 누르면 복구됩니다.
- can0 해제: `sudo ip link set can0 down`
