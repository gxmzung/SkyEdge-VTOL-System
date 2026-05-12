# HW / SW Interface Table

| 기능 | 입력 | 처리 담당 | 출력 | 통신 |
|---|---|---|---|---|
| VTOL 자세제어 | IMU | PX4 | PWM | 내부 |
| 경로 생성 | GPS | ROS2 | Trajectory Setpoint | DDS |
| 객체 인식 | Camera | RDK X5 | Target Position | UART |
| 집게 제어 | Target Command | ESP32 | Servo PWM | UART |
| 윈치 제어 | Mission State | ESP32 | BLDC PWM | PWM |
| 텔레메트리 | PX4 Status | Jetson | LTE 송신 | LTE |
| 정밀 착륙 | ArUco | Vision Node | Landing Pose | DDS |
