cat << 'EOF' > ~/ros2_ws/README.md
# ROS 2 Humble Autonomous Navigation Portfolio (TurtleBot3 & Nav2)

Windows 11 WSL2(Ubuntu 22.04) 환경에서 ROS 2 Humble의 핵심 통신 개념(Node, Topic)을 학습하고, 커스텀 파이썬(rclpy) 제어 노드 구현부터 Gazebo 3D 시뮬레이션, Cartographer SLAM 지도 작성, Nav2 자율주행까지 진행한 프로젝트입니다.

## 개발 환경 (Environment)
- OS: Windows 11 (WSL2 - Ubuntu 22.04 LTS)
- Middleware: ROS 2 Humble Hawksbill
- Simulator & Visualization: Gazebo, RViz2
- Robot Model: TurtleBot3 (burger)
- Language: Python 3 (rclpy)

## 주요 구현 내용

### 1. ROS 2 커스텀 파이썬 노드 (my_turtle_pkg)
- rclpy의 Node, Publisher, Timer를 활용해 0.1초(10Hz) 주기로 `/turtle1/cmd_vel` 토픽에 `geometry_msgs/Twist` 속도 명령을 발행
- 직진 속도(linear.x = 2.0)와 각속도(angular.z = 1.0)를 조합해 turtlesim 자동 원 운동 구현

### 2. Gazebo 기반 TurtleBot3 3D 시뮬레이션 & SLAM
- 가상 공간(turtlebot3_world)에서 360도 LiDAR(`/scan`) 및 오도메트리(`/odom`) 데이터 수집
- Google Cartographer SLAM 알고리즘으로 실시간 2D 지도 작성 후 `nav2_map_server`로 저장 (`maps/my_map.pgm`, `maps/my_map.yaml`)

### 3. Nav2 자율주행 (Navigation2)
- 저장한 `my_map.yaml`을 기반으로 AMCL 초기 위치 추정(2D Pose Estimate) 및 경로 계획 수행
- RViz2에서 목표 지점(Nav2 Goal) 지정 시 장애물을 회피해 목표 지점까지 자율주행 완료

## 트러블슈팅 (Troubleshooting)
1. Gazebo spawn_entity 30초 타임아웃 에러
   - 원인: gzserver 초기화 지연 및 이전 프로세스 잔존
   - 해결: `killall -9 gzserver gzclient` 실행 후 `source /usr/share/gazebo/setup.sh` 적용
2. map_saver_cli의 Failed to spin map subscription 에러
   - 원인: 기본 2초 대기 시간 내에 `/map` 토픽 수신 실패 및 시뮬레이션 시간 불일치
   - 해결: `use_sim_time:=True`와 `save_map_timeout:=10.0` 파라미터 추가
EOF
