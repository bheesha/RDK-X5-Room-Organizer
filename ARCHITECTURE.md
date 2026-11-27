# Autonomous Room Organizer

## AI System Architecture: RDK X5 Robotics Dream Keeper Challenge

### 1. System Overview

The Autonomous Room Organizer is a mobile robotic system designed to autonomously detect, collect, and sort lightweight household objects.

The robot will initially recognize two categories:

- Clothing items, initially focusing on rolled-up socks.
- Small toy balls, initially focusing on lightweight foam balls.

Each category will have a designated destination. Clothing will be delivered to a laundry basket, while toy balls will be delivered to a separate storage basket.

The system will combine camera-based AI perception, object localization, decision-making, mobile navigation, and robotic manipulation.

The D-Robotics RDK X5 will act as the primary computing platform. ROS 2 will provide communication between the robot's software modules.

### 2. High-Level System Architecture

The robot will operate through a perception, decision-making, and actuation pipeline.

```mermaid
flowchart TD
    A["Camera"] --> B["Image Processing"]
    B --> C["AI Object Detection"]
    C --> D["Object Localization"]
    D --> E["Task Decision System"]

    E --> F{"Object Category?"}

    F -->|Clothing| G["Laundry Basket"]
    F -->|Toy Ball| H["Toy Basket"]

    G --> I["Navigation Controller"]
    H --> I

    I --> J["Mobile Robot Base"]
    J --> K["Approach Object"]

    K --> L["Robotic Arm Controller"]
    L --> M["Gripper"]
    M --> N["Pick Up Object"]

    N --> O["Navigate to Selected Basket"]
    O --> P["Release Object"]
    P --> Q["Verify Task Outcome"]

    Q --> R{"More Objects?"}
    R -->|Yes| A
    R -->|No| S["Task Complete"]
```

This diagram represents the intended logical sequence. In implementation, destination selection will be stored by the task manager while navigation and manipulation are executed.

### 3. Core System Modules

| Module | Responsibility | Inputs | Outputs | Potential Failure |
|---|---|---|---|---|
| Camera Interface | Capture images of the environment | Camera sensor | Image frames | Camera disconnected or corrupted images |
| AI Object Detector | Identify clothing and toy balls | Image frames | Class labels, bounding boxes, confidence scores | Incorrect or missed detections |
| Object Localization | Estimate object positions | Detections, camera calibration, optional distance measurements | Estimated target position | Inaccurate depth or coordinate estimates |
| Task Manager | Select objects and determine destinations | Object locations, classifications, system feedback | Navigation and manipulation goals | Incorrect target selection or stalled task |
| Navigation Controller | Move the robot between locations | Target positions, odometry, obstacle information | Velocity commands | Localization error or blocked path |
| Motor Interface | Execute movement commands | Velocity commands | Motor control signals, feedback | Motor stall or communication failure |
| Arm Controller | Position the robotic arm | Target grasp pose | Joint commands and execution status | Unreachable target or joint error |
| Gripper Controller | Grasp and release objects | Open and close commands | Gripper actuation and status | Object slipping or unsuccessful grasp |
| Safety Monitor | Monitor system operation | Stop input, command timeouts, available fault signals | Stop or shutdown commands | Failure to detect a fault without adequate sensing |

### 4. Perception System

#### 4.1 Camera Input

A camera will capture images of the robot's surroundings.

The camera will be positioned to provide visibility of objects on the floor within the robot's working area.

The initial system will use an RGB image stream for object recognition.

The camera type, mounting position, resolution, and interface will be finalized during hardware integration.

#### 4.2 Object Detection

A lightweight object detection model will be selected and evaluated for deployment on the RDK X5.

YOLO-based object detection is a candidate because it produces object classes, confidence scores, and bounding boxes.

The two target categories will be:

1. Clothing
2. Toy ball

Model selection will depend on compatibility with the RDK X5, available training data, inference performance, and detection accuracy.

If a pretrained model does not reliably distinguish the selected objects, a small custom dataset may be collected and used for fine-tuning.

#### 4.3 Object Localization

Object detection provides a position in the camera image, but robotic navigation and grasping require spatial information.

The localization module will estimate where a detected object is located relative to the robot.

The initial approach will investigate camera calibration and floor-plane geometry, assuming supported objects are positioned on a relatively flat floor.

If this method is insufficient, an additional distance sensor or depth camera may be considered.

The resulting target coordinates will be passed to the navigation and manipulation modules.

#### 4.4 Perception Failure Handling

The perception system will reject detections with confidence values below a configurable threshold.

When an object cannot be confidently identified, the robot will avoid attempting a grasp.

If the object location becomes uncertain, the robot will stop its approach and request updated perception data.

### 5. Decision-Making System

The task manager will coordinate the complete organization process using a finite-state machine.

#### Planned States

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Search: Start Task
    Search --> SelectTarget: Object Detected
    SelectTarget --> Approach: Valid Target
    Approach --> Grasp: Within Reach
    Grasp --> Deliver: Grasp Successful
    Deliver --> Release: Basket Reached
    Release --> Verify
    Verify --> Search: Continue Sorting
    Search --> Complete: No More Targets
    Complete --> Idle

    SelectTarget --> Search: Invalid Target
    Approach --> Recovery: Navigation Failure
    Grasp --> Recovery: Grasp Failure
    Deliver --> Recovery: Navigation Failure
    Recovery --> Search: Retry or Skip
    Recovery --> Idle: Stop Requested
```

The task manager will maintain information about the selected object, its category, its estimated position, and its assigned basket.

#### Sorting Rules

| Detected Category | Destination |
|---|---|
| Clothing | Laundry basket |
| Toy ball | Toy storage basket |
| Unknown or unsupported object | Ignore and continue searching |

Initially, both baskets will occupy predefined positions.

This will reduce navigation complexity during development and allow testing to focus on the integration of object detection, movement, and manipulation.

### 6. Navigation and Mobility

The navigation system will move the robot between detected objects and their assigned baskets.

The initial implementation will use controlled indoor navigation with predefined destination locations.

Planned navigation capabilities include:

- Basic forward, backward, and turning movements.
- Approaching estimated object positions.
- Reaching predefined collection locations.
- Stopping when obstacles are detected.
- Providing movement completion or failure feedback.

Wheel encoder odometry and additional obstacle sensing may be used, depending on the finalized hardware.

Advanced SLAM and full-room mapping are not required for the initial minimum viable prototype.

#### Navigation Safety

The robot will operate at limited speeds during initial testing.

Movement commands will have timeouts so that communication failures do not result in indefinite motion.

A manual stop command will be available, with a hardware emergency-stop mechanism planned for the motor and actuator power system.

### 7. Robotic Arm and Gripper System

The manipulation system will consist of a robotic arm and an end-effector gripper.

The initial design will prioritize one arm to reduce mechanical complexity and integration risk.

The arm will be responsible for positioning the gripper near the selected object, while the gripper will secure and release it.

#### Planned Manipulation Sequence

1. Receive the estimated object position.
2. Check whether the target is within the arm's reachable workspace.
3. Move the arm toward a predefined approach pose.
4. Position the gripper near the object.
5. Close the gripper.
6. Lift the object.
7. Move the arm into a safe transport position.
8. Release the object when the destination basket has been reached.

The exact joint configuration and grasping mechanism will depend on the final mechanical design.

Grasp success will be verified using available feedback or an additional observation step where feasible.

### 8. Computing Architecture

The RDK X5 includes an ARM CPU and an AI acceleration unit called the BPU.

The proposed system will divide processing responsibilities between these components.

| Computing Resource | Planned Responsibilities |
|---|---|
| RDK X5 BPU | Object detection neural network inference |
| RDK X5 CPU | Image preparation, detection post-processing, object localization, task planning, ROS 2 communication, navigation decisions and arm coordination |
| Microcontroller, if required | Motor PWM generation, servo control, encoder reading and low-level actuator communication |
| Off-board computer | Optional development, model training, debugging and visualization |

The autonomous demonstration is intended to run its primary perception and decision-making processes on the RDK X5.

An off-board computer may be used during development, but continuous cloud processing is not part of the minimum viable design.

The final compute allocation will be validated after selecting the camera, AI model, motor controllers, and robotic arm.

### 9. ROS 2 Software Architecture

The proposed software will use ROS 2 Humble-compatible interfaces.

D-Robotics TogetheROS.Bot and its available hardware-accelerated packages will be evaluated for integration with the RDK X5.

#### 9.1 Planned ROS 2 Node Graph

```mermaid
flowchart TD
    Camera["camera_node"]
    Detector["object_detector_node"]
    Localizer["object_localizer_node"]
    Manager["task_manager_node"]
    Navigator["navigation_node"]
    Motor["motor_controller_node"]
    Arm["arm_controller_node"]
    Gripper["gripper_controller_node"]
    Safety["safety_monitor_node"]

    Camera -->|"/camera/image_raw"| Detector
    Detector -->|"/detections"| Localizer
    Localizer -->|"/objects"| Manager

    Manager -->|"/navigate_to_pose"| Navigator
    Navigator -->|"/cmd_vel"| Motor

    Manager -->|"/arm/move_to_pose"| Arm
    Manager -->|"/gripper/command"| Gripper

    Motor -->|"/odom"| Navigator
    Navigator -->|"/navigation/status"| Manager
    Arm -->|"/arm/status"| Manager
    Gripper -->|"/gripper/status"| Manager

    Safety -.->|"/safety/stop"| Navigator
    Safety -.->|"/safety/stop"| Motor
    Safety -.->|"/safety/stop"| Arm
    Safety -.->|"/safety/stop"| Gripper
```

This is a proposed application-level ROS 2 graph. Some node names and communication interfaces may change when actual hardware drivers and software packages are selected.

#### 9.2 Proposed ROS 2 Topics

| Topic | Message Type | Purpose | Target Rate |
|---|---|---|---|
| `/camera/image_raw` | `sensor_msgs/msg/Image` | Camera input | 15 Hz |
| `/detections` | `vision_msgs/msg/Detection2DArray` | Object detection results | 5 to 10 Hz |
| `/objects` | Custom object-location message | Classified objects with estimated positions | 5 Hz |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | Mobile base velocity commands | 10 Hz |
| `/odom` | `nav_msgs/msg/Odometry` | Robot motion estimate | 10 to 20 Hz |
| `/arm/status` | `std_msgs/msg/String` | Arm execution status | On state change |
| `/gripper/status` | `std_msgs/msg/String` | Gripper execution status | On state change |
| `/navigation/status` | `std_msgs/msg/String` | Navigation execution status | On state change |
| `/safety/stop` | `std_msgs/msg/Bool` | Software stop request | Event-driven, with a latched stop state |

These rates are initial design targets, not measured performance values.

The final values will depend on camera throughput, BPU inference time, controller responsiveness, and overall system load.

The status topics are simplified planning interfaces. Structured status and error messages may replace them during implementation.

#### 9.3 Proposed ROS 2 Actions and Services

| Interface | Type | Purpose |
|---|---|---|
| `/start_sorting` | `std_srvs/srv/Trigger` | Start an autonomous sorting task |
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` | Navigate to a target position if the selected navigation stack supports it |
| `/arm/move_to_pose` | Custom action | Execute an arm movement and return its result |
| `/gripper/command` | Custom action | Open or close the gripper and report completion |
| `/cancel_sorting` | `std_srvs/srv/Trigger` | Request task cancellation |

The exact navigation action will be adapted if a simpler controller is chosen instead of Nav2.

Hardware-independent modules will communicate through defined ROS 2 interfaces to simplify testing and integration.

### 10. Failure Detection and Recovery

The robot will include basic recovery logic for common failures.

| Failure | Detection Method | Planned Response |
|---|---|---|
| Object not detected | No valid detection above threshold | Continue searching or stop after a timeout |
| Incorrect or uncertain classification | Low confidence or inconsistent predictions | Skip the object |
| Object location uncertainty | Invalid geometry or stale position estimate | Request updated perception |
| Obstacle blocks movement | Obstacle sensor or navigation failure feedback | Stop, retry or skip target |
| Gripper fails to secure object | Gripper feedback or visual verification | Retry a limited number of times |
| Object falls during transport | Grasp feedback or visual verification where available | Stop and attempt recovery |
| Hardware communication failure | Missing controller response or command timeout | Disable affected actuator commands and enter a safe state |

A limit will be placed on repeated attempts to prevent the robot from becoming stuck in an indefinite loop.

Safety-related failures will take priority over normal task execution.

### 11. End-to-End Data Flow

The complete proposed processing sequence is:

1. The camera captures an image.
2. The RDK X5 preprocesses the image.
3. The BPU executes object detection inference.
4. CPU-based post-processing extracts object categories and bounding boxes.
5. The localization module estimates the object's position.
6. The task manager selects a target and assigns the correct basket.
7. The navigation module generates motion commands.
8. The robot approaches the object.
9. The arm and gripper perform the grasping sequence.
10. The robot transports the object to its assigned basket.
11. The gripper releases the object.
12. The task manager checks the result and determines the next action.

### 12. Performance Evaluation

The following performance measurements will be collected during development:

- AI inference latency in milliseconds.
- Camera processing frame rate.
- Object detection success rate.
- Object localization error where measurable.
- Navigation completion rate.
- Grasping success rate.
- Correct basket selection rate.
- End-to-end sorting success rate.
- Average time required to sort one object.

These measurements will help identify the system's main performance limitations.

### 13. Current Implementation Status

The following early development tasks have been performed on the RDK X5:

- Ubuntu system installation and board initialization.
- Remote SSH access.
- GPIO loopback verification.
- Initial exploration of MobileNetV2 image classification.

The camera-based sorting pipeline, object detection model, navigation system, robotic manipulator, and full ROS 2 integration remain planned development tasks.

The architecture presented in this document describes the intended system and will be updated as components are selected, implemented, and validated.

---

**Project Repository:** https://github.com/bheesha/RDK-X5-Room-Organizer

**Challenge:** D-Robotics Robotics Dream Keeper Challenge, Winter 2026
