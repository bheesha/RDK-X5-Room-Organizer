# Autonomous Room Organizer

## Engineering Plan: RDK X5 Robotics Dream Keeper Challenge

### 1. Engineering Overview

The Autonomous Room Organizer will be developed as a mobile robotic platform capable of identifying, collecting, and sorting lightweight household objects.

The initial prototype will recognize two object categories:

- Clothing items, beginning with rolled-up socks.
- Small, lightweight toy balls.

The robot will use a camera for object detection, a mobile base for navigation, and a robotic arm with a gripper for manipulation.

Clothing will be deposited into a laundry basket, while toy balls will be placed into a separate storage basket.

The D-Robotics RDK X5 will handle AI inference, perception processing, decision-making, and high-level control.

The engineering strategy will prioritize a functioning minimum viable prototype before implementing additional features.

### 2. Hardware Bill of Materials (BOM)

The following bill of materials identifies the main components required for the proposed system.

Exact manufacturers, suppliers, and part numbers for components that have not yet been selected will be finalized after confirming availability, compatibility, cost, and mechanical requirements.

#### 2.1 Computing and Perception

| Component | Quantity | Supplier or Model | Voltage / Interface | Status |
|---|---:|---|---|---|
| RDK X5 development board | 1 | D-Robotics RDK X5 | 5V/5A, USB-C power | Available |
| MicroSD card | 1 | Existing 64GB-class card | MicroSD | Available |
| RDK X5 power adapter | 1 | Existing 5V/5A USB-C adapter | USB-C | Available |
| RGB camera | 1 | Compatible USB camera, model TBD | USB | To confirm |
| Camera mounting bracket | 1 | Custom 3D-printed part | Mechanical | To fabricate |
| Distance or obstacle sensor | 1 to 2 | Compatible ToF or ultrasonic sensor, TBD | GPIO/I2C/UART, depending on model | To select |

#### 2.2 Mobility System

| Component | Quantity | Supplier or Model | Voltage / Interface | Status |
|---|---:|---|---|---|
| Mobile robot chassis | 1 | Custom 3D-printed or modular chassis | Mechanical | To design |
| Geared DC motors | 2 | Encoder-equipped motors, model TBD | Motor supply TBD | To select |
| Wheels | 2 | Matched to motor shafts | Mechanical | To select |
| Support caster | 1 | Low-friction caster | Mechanical | To select |
| Motor driver | 1 | Dual-channel driver matched to motors | PWM/direction or serial control | To select |
| Wheel encoders | 2 | Integrated with selected motors | Digital feedback | To confirm |
| Battery pack | 1 | Protected rechargeable battery pack, TBD | Voltage matched to power system | To select |
| Power regulation and distribution | 1 set | Appropriate DC-DC converters, switches and protection | Regulated board and motor supplies | To design |

#### 2.3 Robotic Manipulation

| Component | Quantity | Supplier or Model | Voltage / Interface | Status |
|---|---:|---|---|---|
| Robotic arm | 1 | Custom or modular servo-driven arm | Mechanical and servo interface TBD | To design |
| Arm actuators | 3 to 4 | Servos matched to required torque | Rated supply and PWM control | To select |
| Robotic gripper | 1 | Custom two-finger gripper | Servo-driven | To design |
| Gripper actuator | 1 | Servo matched to grasping force | Rated supply and PWM control | To select |
| Arm and gripper brackets | 1 set | Custom 3D-printed components | Mechanical | To fabricate |
| Servo controller | 1 | PWM controller or compatible microcontroller | I2C/UART/USB, depending on model | To select |

#### 2.4 Supporting Components

| Component | Quantity | Supplier or Model | Interface / Notes | Status |
|---|---:|---|---|---|
| Microcontroller | 1 | Arduino-compatible or similar board, TBD | USB/UART to RDK X5 | Optional |
| Emergency-stop switch | 1 | Rated latching switch | Actuator power shutdown circuit | To select |
| Wiring and connectors | 1 set | Compatible connectors and wire | Sized for expected current | To select |
| Fasteners and mounting hardware | 1 set | Standard metric hardware | Mechanical | To select |
| Laundry basket | 1 | Small lightweight basket | Fixed destination | To obtain or confirm |
| Toy storage basket | 1 | Small lightweight basket | Fixed destination | To obtain or confirm |
| Test objects | Several | Rolled-up socks and foam balls | Lightweight objects | To obtain or confirm |

#### 2.5 Component Selection Notes

The hardware design will be finalized based on the following criteria:

- Compatibility with the RDK X5.
- Sufficient torque and payload capacity for the arm.
- Reliable low-speed movement for indoor navigation.
- Available motor and actuator feedback.
- Mechanical stability during grasping.
- Electrical safety and power distribution.
- Availability before the final demonstration.

The RDK X5 will use its specified 5V/5A power input.

Motors and servos will use appropriately regulated power supplies. They will not be powered directly from the RDK X5 GPIO pins.

A common electrical ground and compatible signal-voltage levels will be established where required.

The final BOM will be updated with exact SKUs, suppliers, quantities, and costs once the hardware choices are confirmed.

### 3. Mechanical Design

#### 3.1 Mobile Platform

The robot will use a compact wheeled platform.

The initial mobility design will use differential drive, with two independently driven wheels and a support caster.

This arrangement allows forward movement, backward movement, and turning by adjusting the relative speeds of the motors.

The chassis will be designed to support:

- The RDK X5 and camera.
- Motor drivers and electrical components.
- Battery and power distribution.
- Robotic arm and gripper.
- Mechanical mounting structures.

The center of mass will be kept as low as practical to reduce the likelihood of tipping during arm movement.

#### 3.2 Robotic Arm

The initial manipulator will consist of one robotic arm equipped with a gripper.

The design will prioritize reaching objects placed on the floor and lifting them into a stable transport position.

Arm geometry will be determined based on:

- Required reach.
- Object dimensions and mass.
- Servo torque.
- Gripper dimensions.
- Stability of the mobile platform.
- Height and accessibility of the collection baskets.

The arm will initially use predefined movement sequences for controlled grasping tests.

More advanced motion planning may be introduced after basic manipulation is reliable.

#### 3.3 Gripper

A two-finger gripper will be investigated for handling the selected objects.

The gripper should be capable of grasping small foam balls and compact clothing items without damaging them.

Grip surface materials, finger geometry, and closing force will be evaluated during testing.

The initial design will prioritize simple, repeatable grasps rather than general-purpose manipulation of arbitrary objects.

### 4. Electrical and Control Architecture

The RDK X5 will provide high-level processing and communicate with the motor and actuator control systems.

A dedicated controller may be used for low-level motor and servo operations.

The proposed electrical architecture is:

```mermaid
flowchart TD
    A["Protected Battery Pack"] --> B["Power Distribution and Protection"]
    B --> C["Regulated 5V/5A Supply"]
    B --> D["Motor Supply"]
    B --> E["Servo Supply"]

    C --> F["RDK X5"]
    D --> G["Motor Driver"]
    E --> H["Servo Controller and Actuators"]

    F --> I["Low-Level Controller"]
    I --> G
    I --> H

    G --> J["Drive Motors"]
    H --> K["Robotic Arm and Gripper"]

    L["Camera"] --> F
    M["Distance Sensor"] --> F

    N["Emergency Stop Circuit"] -.-> B
```

This diagram describes the intended electrical design. The final wiring will depend on the selected motors, controllers, and power components.

A correctly rated power system and emergency-stop circuit will be designed before the robot operates autonomously.

During bench testing, the RDK X5 may continue to use its existing external USB-C power adapter.

### 5. Software Development Plan

The software will be divided into independent modules that can be developed and tested individually.

#### Phase 1: Hardware Communication

- Establish communication between the RDK X5 and the selected motor controllers.
- Implement basic wheel movement commands.
- Implement robotic arm and gripper commands.
- Verify actuator behavior through manual testing.
- Implement command timeouts and stop functionality.

#### Phase 2: AI Perception

- Configure the camera.
- Test camera frame acquisition.
- Select an RDK X5-compatible object detection model.
- Evaluate recognition of clothing and toy balls.
- Estimate target positions.
- Measure inference latency and detection reliability.

#### Phase 3: Navigation

- Implement differential-drive control.
- Establish basic odometry if encoders are available.
- Develop object-approach behavior.
- Configure predefined basket destinations.
- Implement obstacle detection and safe stopping.

#### Phase 4: Manipulation

- Calibrate arm joint movements.
- Develop grasping sequences for supported objects.
- Test lifting and releasing objects.
- Test stable transport of grasped objects.
- Investigate grasp verification and recovery.

#### Phase 5: Autonomous Integration

- Connect perception outputs to the task manager.
- Integrate target selection with navigation.
- Integrate navigation with manipulation.
- Implement object category to basket mapping.
- Test autonomous sorting cycles.
- Add task failure handling and retry limits.

### 6. Development Schedule

The project will follow the roadmap established in `ROADMAP.md`.

| Dates | Development Focus | Expected Outcome |
|---|---|---|
| November 26 to 27 | Finalize architecture, BOM and mechanical design | Complete system design and Stage 2 submission |
| November 28 to 30 | Assemble chassis, mobility hardware and arm | Manually controlled robot platform |
| December 1 to 3 | Camera integration and object detection | Recognition of clothing and toy balls |
| December 4 to 7 | Navigation, object localization and grasping | Object approach and controlled grasp |
| December 8 to 11 | Complete autonomous sorting integration | Detect, collect and deliver to correct basket |
| December 12 to 14 | Reliability testing and optimization | Repeatable sorting demonstrations |
| December 15 | Final documentation, demonstration and submission | Stage 3 submission |

### 7. Top Five Engineering Risks

#### Risk 1: Robotic Arm Cannot Reliably Grasp Objects

**Description:** The arm or gripper may struggle to grasp lightweight clothing or spherical objects due to limited reach, insufficient torque, poor alignment, or unsuitable finger geometry.

**Trigger:** Repeated failed grasp attempts or inability to lift the selected test objects.

**Mitigation:**
- Begin with rolled-up socks and lightweight foam balls.
- Calculate approximate payload and torque requirements before finalizing the arm.
- Test grasping separately from navigation.
- Adjust gripper shape and contact surfaces.
- Use controlled object orientations during initial testing.

**Fallback:** Reduce the supported object size and weight, and demonstrate reliable grasping with a single supported object type before expanding to both categories.

#### Risk 2: Inaccurate Object Localization

**Description:** The camera may correctly identify an object but provide insufficient spatial information for accurate approach and grasping.

**Trigger:** The robot repeatedly stops at incorrect distances or the gripper misses the detected object.

**Mitigation:**
- Calibrate the camera.
- Use a fixed camera mounting position.
- Investigate floor-plane geometric estimation.
- Test object distance estimation independently.
- Use a compatible distance sensor if necessary.

**Fallback:** Restrict object placement to a calibrated working area with predefined approach positions.

#### Risk 3: Navigation and Positioning Errors

**Description:** Wheel slip, inaccurate odometry, motor differences, or limited obstacle sensing may prevent the robot from reaching objects and baskets accurately.

**Trigger:** Repeated missed navigation goals, unexpected drift, or unsafe movement near obstacles.

**Mitigation:**
- Test movement in a controlled indoor area.
- Calibrate wheel movement and turning.
- Use encoder feedback where available.
- Limit robot speed.
- Keep basket positions fixed during the initial prototype.
- Include obstacle-triggered stopping.

**Fallback:** Use a smaller operating area with calibrated positions and simplified movement paths.

#### Risk 4: Hardware and Power Integration Problems

**Description:** Motors and servos may draw more current than expected, causing voltage drops, controller resets, overheating, or unstable behavior.

**Trigger:** Unexpected system restarts, stalled actuators, excessive heating, or unreliable motor operation.

**Mitigation:**
- Separate regulated computing and actuator power.
- Verify voltage and current requirements.
- Select appropriate drivers and protection components.
- Test individual electrical subsystems before combining them.
- Use appropriate wiring, fusing, and emergency-stop circuitry.

**Fallback:** Reduce simultaneous actuator operation, lower mechanical load, or use stable external power during controlled testing.

#### Risk 5: Insufficient Time for Full System Integration

**Description:** Combining AI perception, navigation, and manipulation may take longer than planned, especially if hardware changes or debugging are required.

**Trigger:** Major subsystems remain untested or incompatible by December 8.

**Mitigation:**
- Prioritize minimum viable functionality.
- Test each subsystem independently.
- Use modular software interfaces.
- Begin integration as soon as the first subsystem versions are functional.
- Reserve the final development days for testing rather than major redesign.

**Fallback:** Reduce the demonstration to a smaller controlled workspace, use fixed basket locations, limit the number of objects, and prioritize one reliable autonomous sorting cycle.

### 8. Planned GitHub Repository Structure

The repository will be organized to separate source code, hardware files, documentation, AI models, configuration,
