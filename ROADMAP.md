# Autonomous Room Organizer

## Project Roadmap: RDK X5 Robotics Dream Keeper Challenge

**Project:** Autonomous Room Organizer  
**Main Computing Platform:** D-Robotics RDK X5  
**Project Deadline:** December 15, 2026  
**Current Stage:** Stage 2: Build Challenge

### 1. Project Overview

The Autonomous Room Organizer is a mobile robotic system designed to identify, collect, and organize misplaced objects in an indoor environment.

The robot will use computer vision to recognize objects, autonomous navigation to approach them, and a robotic arm with a gripper to pick them up and place them in designated locations.

The main objective is to develop a functional prototype demonstrating how artificial intelligence, robotics, and autonomous decision-making can work together to perform everyday organization tasks.

### 2. Development Milestones

#### Milestone 1: System Design and Planning

**November 26 to 27, 2026**

- [ ] Finalize the robot's operating environment and target objects.
- [ ] Define essential features and optional features.
- [ ] Design the overall mechanical and software architecture.
- [ ] Select the sensors, motors, actuators, and power components.
- [ ] Define the AI perception and decision-making pipeline.
- [ ] Prepare the initial ROS 2 architecture.
- [ ] Complete the Stage 2 documentation and submission.

**Completion criteria:** A documented system design, engineering plan, and component list ready to guide development.

#### Milestone 2: Hardware Assembly and Mechanical Design

**November 28 to 30, 2026**

- [ ] Assemble the mobile robot base.
- [ ] Connect the motor drivers and mobility components.
- [ ] Design and 3D-print the required mounting structures.
- [ ] Assemble a robotic arm and gripper.
- [ ] Mount the RDK X5 and camera.
- [ ] Establish safe power distribution for the system.
- [ ] Test basic motor and gripper movements.

**Completion criteria:** The mobile platform and robotic manipulator can be operated individually under manual control.

#### Milestone 3: Computer Vision and Object Detection

**December 1 to 3, 2026**

- [ ] Configure a camera input pipeline on the RDK X5.
- [ ] Select and test a suitable object detection model.
- [ ] Evaluate inference performance using the RDK X5 BPU.
- [ ] Detect a small set of predefined household objects.
- [ ] Estimate object locations relative to the robot.
- [ ] Test object detection under different lighting conditions.

**Completion criteria:** The robot can consistently detect selected objects and provide usable information about their locations.

#### Milestone 4: Navigation and Robotic Manipulation

**December 4 to 7, 2026**

- [ ] Implement basic movement commands.
- [ ] Develop an object-approach strategy.
- [ ] Establish a method for avoiding obstacles.
- [ ] Implement robotic arm positioning and gripper control.
- [ ] Test grasping and releasing selected objects.
- [ ] Integrate perception outputs with movement and grasping commands.

**Completion criteria:** The robot can approach and pick up at least one supported object in a controlled environment.

#### Milestone 5: Autonomous System Integration

**December 8 to 11, 2026**

- [ ] Integrate perception, navigation, manipulation, and decision-making.
- [ ] Implement a task sequence for identifying and collecting objects.
- [ ] Define a designated collection or organization location.
- [ ] Implement basic error handling and recovery.
- [ ] Test complete autonomous object collection cycles.
- [ ] Record performance and identify reliability issues.

**Completion criteria:** The robot demonstrates an end-to-end autonomous cycle: detect an object, approach it, pick it up, and deposit it at a designated location.

#### Milestone 6: Testing, Optimization, and Final Demonstration

**December 12 to 15, 2026**

- [ ] Conduct repeated end-to-end tests.
- [ ] Measure object detection reliability, task completion rate, and execution time.
- [ ] Identify and fix critical hardware or software issues.
- [ ] Improve system stability and simplify unreliable features.
- [ ] Record a final demonstration video.
- [ ] Finalize GitHub documentation and technical results.
- [ ] Prepare and submit the Stage 3 deliverables.

**Completion criteria:** A documented, working prototype and demonstration showing measurable autonomous room-organization functionality.

### 3. Minimum Viable Prototype (MVP)

The minimum functional version will focus on completing one reliable autonomous object-organization cycle.

The robot should be able to:

1. Detect a supported object using its camera.
2. Determine an appropriate approach position.
3. Move toward the object.
4. Position its robotic arm and gripper.
5. Pick up the object.
6. Transport the object to a designated collection area.
7. Release the object.

Initial testing will take place in a controlled indoor environment using a limited set of lightweight objects.

### 4. Optional Features

If the core system is functioning reliably, additional features may include:

- Recognizing multiple categories of household objects.
- Sorting different objects into separate containers.
- Handling multiple objects in a single cleaning session.
- More advanced autonomous navigation.
- Improved grasp planning based on object size or orientation.
- A simple interface for starting and monitoring cleaning tasks.

These features are secondary to completing a reliable end-to-end demonstration.

### 5. Success Criteria

The prototype will be evaluated using measurable engineering metrics.

| Metric | Initial Target |
|---|---|
| Object detection | At least 80% detection success on selected test objects |
| Grasping | At least 70% successful grasps in controlled trials |
| End-to-end task completion | At least 60% successful autonomous cycles |
| Supported objects | At least 2 lightweight object types |
| Navigation | Reach a predefined object-approach area without collision in controlled tests |
| Safety | Manual emergency-stop capability and safe actuator shutdown |

These are proposed development targets, not achieved results. Actual performance will be measured during testing and reported in the final documentation.

### 6. Development Priorities

The primary priority is a reliable working system rather than a large number of features.

Development will follow this order:

**Hardware functionality → Perception → Navigation → Manipulation → Autonomous integration → Reliability testing**

If development falls behind schedule, optional features will be removed before compromising the core autonomous demonstration.

### 7. Final Deliverables

By December 15, the project aims to provide:

- A working Autonomous Room Organizer prototype.
- RDK X5-based AI perception and control software.
- Documented hardware and software architecture.
- Source code and configuration files.
- Testing results and performance measurements.
- A demonstration video showing autonomous object organization.
- A complete GitHub repository containing project documentation and implementation details.

---

**Project Repository:** https://github.com/bheesha/RDK-X5-Room-Organizer

**Challenge:** D-Robotics Robotics Dream Keeper Challenge, Winter 2026
