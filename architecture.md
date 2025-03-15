auto-drone/
├── WORKSPACE                    # Bazel workspace file
├── README.md                     # Project documentation
├── docs/                         # Design docs, architecture, and notes
│   ├── architecture.md
│   ├── sensors.md
│   ├── control.md
│   ├── gui.md
│   └── roadmap.md
├── simulation/                   # Gazebo simulation environment
│   ├── models/
│   │   ├── drone/
│   │   │   ├── model.sdf
│   │   │   ├── model.config
│   │   │   ├── imu_plugin.so      # C++ Plugin for IMU
│   │   │   ├── gps_plugin.so      # C++ Plugin for GPS
│   │   │   ├── lidar_plugin.so    # C++ Plugin for LiDAR
│   │   │   ├── motor_plugin.so    # C++ Plugin for motor control
│   │   └── ground_plane/
│   │       ├── model.sdf
│   │       ├── model.config
│   ├── worlds/
│   │   ├── test_world.sdf
│   │   ├── real_world.sdf
│   ├── plugins/                   # C++ plugins for realistic simulation
│   │   ├── imu_plugin.cc
│   │   ├── gps_plugin.cc
│   │   ├── lidar_plugin.cc
│   │   ├── motor_plugin.cc
├── controller/                    # The autonomous flight control system
│   ├── src/
│   │   ├── main.cc                # Main control loop
│   │   ├── motor_controller.cc     # Low-level PWM-based motor control
│   │   ├── pid_controller.cc       # PID control for altitude/position
│   │   ├── sensor_fusion.cc        # Combining GPS, IMU, LiDAR data
│   │   ├── obstacle_avoidance.cc   # LiDAR-based obstacle avoidance
│   │   ├── waypoint_navigation.cc  # GPS-based waypoint following
│   │   ├── telemetry.cc            # Data streaming to GUI/backend
│   ├── include/
│   │   ├── motor_controller.h
│   │   ├── pid_controller.h
│   │   ├── sensor_fusion.h
│   │   ├── obstacle_avoidance.h
│   │   ├── waypoint_navigation.h
│   ├── BUILD.bazel                 # Bazel build configuration
├── backend/                        # Backend system (Golang)
│   ├── cmd/
│   │   ├── server.go               # gRPC server handling requests
│   ├── pkg/
│   │   ├── control/                 # Handles control commands
│   │   ├── telemetry/               # Handles streaming data
│   ├── proto/                       # gRPC protocol definitions
│   │   ├── control.proto
│   │   ├── telemetry.proto
│   ├── BUILD.bazel
├── frontend/                        # React-based web interface
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── api/                     # gRPC-Web API handlers
│   │   ├── App.js
│   │   ├── index.js
│   ├── public/
│   ├── package.json
│   ├── vite.config.js               # For Webpack/Vite build
├── BUILD.bazel                      # Bazel root build configuration
