# Autonomous Room Organizer

## Project Proposal: RDK X5 Robotics Dream Keeper Challenge

### 1. Project Concept

The Autonomous Room Organizer is an intelligent mobile robot designed to identify, collect, and sort misplaced household objects into designated storage locations.

The initial prototype will focus on two categories of objects: clothing items and small toy balls. The robot will recognize these objects using computer vision, navigate toward them, pick them up using a robotic arm and gripper, and place them into their corresponding baskets.

Clothing items will be deposited into a laundry basket, while toy balls will be placed into a separate storage basket.

The project aims to integrate artificial intelligence, autonomous navigation, robotic manipulation, and decision-making into a functional robotic system capable of performing a practical household organization task.

The D-Robotics RDK X5 will serve as the primary computing platform for AI perception and high-level robotic control.

### 2. Problem Statement

Keeping indoor spaces organized requires repetitive activities such as collecting clothes from the floor, picking up scattered toys, and placing objects in their designated locations.

Existing household cleaning robots primarily focus on tasks such as vacuuming and floor cleaning. However, collecting and sorting physical objects requires additional capabilities, including object recognition, robotic grasping, navigation, and task planning.

For example, a robot must be able to distinguish between a piece of clothing and a toy ball, determine how to approach and grasp each object, and select the correct destination.

This project explores how a mobile robot equipped with edge AI and a robotic manipulator can autonomously perform these tasks in a controlled indoor environment.

### 3. Intended Users and Applications

The Autonomous Room Organizer is intended to explore robotic assistance for individuals who regularly perform household organization tasks.

Potential users include:

- People seeking assistance with repetitive household tidying.
- Families managing scattered clothing and children's toys.
- Individuals with limited mobility who may benefit from assistive robotic technologies.
- Robotics researchers and students interested in autonomous mobile manipulation.

The initial prototype will serve as a proof of concept rather than a consumer-ready household robot.

### 4. Operating Scenario and Constraints

#### 4.1 Operating Environment

The robot will operate in a controlled indoor environment with a flat floor, adequate lighting, and two designated collection baskets.

The environment will contain lightweight clothing items and small toy balls positioned within an accessible working area.

The robot will be expected to:

1. Observe the surrounding environment using its camera.
2. Identify clothing items and toy balls.
3. Determine the location of a selected object.
4. Navigate toward the object.
5. Position its robotic arm and gripper.
6. Pick up the object.
7. Determine which basket corresponds to the detected object category.
8. Transport the object to the appropriate basket.
9. Release the object into the basket.
10. Continue searching for additional objects when appropriate.

The laundry basket and toy storage basket will initially remain at fixed, predefined locations to simplify navigation and task planning.

#### 4.2 Operating Constraints

The initial prototype will operate under the following constraints:

- Only two object categories will be supported: clothing and toy balls.
- Initial clothing tests will prioritize small, lightweight items such as rolled-up socks.
- Toy ball testing will prioritize lightweight foam or similarly graspable balls.
- Objects must fall within the robotic arm's payload and reach limitations.
- The robot will operate on relatively flat indoor surfaces.
- Object recognition may be affected by lighting, occlusion, and object orientation.
- Navigation and manipulation will depend on the capabilities of the available motors, sensors, and actuators.
- The robot will not attempt to manipulate sharp, heavy, fragile, or hazardous objects.
- Initial testing will use controlled object placements and predefined basket locations.

These constraints will allow development to focus on reliable autonomous sorting before attempting more complex household environments.

### 5. User Interaction Model

The robot will initially use a simple task-based interaction model.

A user will initiate the organization task through a software command or basic control interface.

Once the task begins, the robot will attempt to complete the sorting process autonomously without requiring the user to control individual movements.

#### Proposed Interaction Sequence

**Step 1: Task Initialization**

The user starts the organization task.

**Step 2: Object Detection**

The robot uses its camera and object detection model to locate supported objects.

**Step 3: Object Classification**

The perception system classifies each detected object as clothing or a toy ball.

**Step 4: Target Selection**

The decision-making system selects an accessible object and determines the next action.

**Step 5: Navigation**

The robot moves toward the selected object and positions itself for manipulation.

**Step 6: Object Manipulation**

The robotic arm and gripper attempt to grasp and lift the object.

**Step 7: Destination Selection**

The robot assigns a destination based on the detected category:

- Clothing: Laundry basket
- Toy ball: Toy storage basket

**Step 8: Object Delivery**

The robot moves toward the designated basket and releases the object.

**Step 9: Task Continuation**

The robot searches for additional supported objects or ends the task when no further targets are detected.

A manual stop mechanism will be included to allow the user to interrupt robot operation when necessary.

### 6. Core Intelligent Capabilities

#### 6.1 Perception and Object Recognition

The robot will use camera-based computer vision to detect and classify clothing items and toy balls.

The perception system will process camera frames and produce information such as:

- Detected object category.
- Object location within the camera image.
- Detection confidence score.
- Bounding-box coordinates.

Additional localization methods will be investigated to estimate the position of detected objects relative to the robot.

AI inference will be designed to use the RDK X5's available BPU acceleration capabilities.

The initial perception system will focus on reliable detection of a limited set of supported objects rather than general-purpose recognition of all household items.

#### 6.2 Autonomous Decision-Making

The decision-making system will coordinate the robot's perception, mobility, and manipulation components.

Its responsibilities will include:

- Selecting objects for collection.
- Determining whether an object is accessible.
- Choosing the appropriate collection basket.
- Coordinating navigation and grasping.
- Monitoring task execution.
- Responding to unsuccessful grasp attempts.
- Determining when to continue or end an organization task.

A task-state approach will be used to manage the robot's sequence of operations.

For example, if the robot detects a toy ball, the system will select the toy basket as its destination. If it detects a supported clothing item, the system will select the laundry basket.

#### 6.3 Autonomous Navigation

The mobile platform will allow the robot to travel between detected objects and designated collection baskets.

Initial development will focus on:

- Basic movement control.
- Approaching detected objects.
- Navigating toward predefined basket locations.
- Avoiding obstacles within the supported operating environment.
- Positioning the robot for successful grasping and object delivery.

Advanced mapping and navigation features may be explored after the initial sorting system becomes reliable.

#### 6.4 Robotic Manipulation

The robot will use a robotic arm and gripper to collect and release supported objects.

The manipulation system will perform several operations:

1. Position the arm near the target object.
2. Adjust the gripper to approach the object.
3. Close the gripper to secure the object.
4. Lift the object from the floor.
5. Maintain the grasp during transportation.
6. Release the object at its destination.

The initial manipulation system will prioritize objects with manageable shapes and weights.

Rolled-up socks and small foam balls will serve as initial test objects. Handling loose or irregularly shaped clothing will be considered an additional development goal.

### 7. Innovation and Technical Contribution

The project's primary contribution is the integration of edge AI, autonomous navigation, robotic manipulation, and object-based sorting into a single mobile robotic platform.

Unlike a standard object detection demonstration, the robot will not stop after recognizing an object. It will use the classification result to determine a physical action and select an appropriate destination.

The proposed system will demonstrate:

**1. AI-Driven Object Sorting**

The robot will distinguish between clothing and toy balls and use their categories to determine where each object belongs.

**2. Integration of Perception and Physical Manipulation**

Computer vision outputs will influence the robot's navigation, arm positioning, and grasping operations.

**3. Autonomous Task Execution**

The robot will coordinate multiple actions, from object identification to final placement, using a structured decision-making system.

**4. Edge AI Processing**

The RDK X5 will be used for AI inference and high-level robotic control, supporting experimentation with intelligent robotics on an embedded computing platform.

**5. Modular Robotic Architecture**

The system will be designed with separate perception, decision-making, navigation, and manipulation modules to support testing, troubleshooting, and future improvements.

The project does not claim that household object sorting is a new robotics concept. Instead, it focuses on designing, implementing, and evaluating a practical autonomous sorting prototype using the RDK X5 platform.

### 8. Measurable Success Targets

The prototype will be evaluated using measurable engineering metrics.

| Metric | Proposed Target |
|---|---|
| Object detection success | At least 80% on supported test objects |
| Grasping success | At least 70% of controlled grasp attempts |
| End-to-end sorting success | At least 60% of autonomous sorting cycles |
| Object categories | 2 categories: clothing and toy balls |
| Sorting accuracy | At least 90% correct basket selection for successfully classified objects |
| Navigation | Approach designated object and basket locations without collision in controlled tests |
| Safety | Manual emergency stop and safe actuator shutdown |

#### Evaluation Method

Object detection performance will be evaluated through repeated trials using supported clothing items and toy balls.

Grasping performance will be measured by the proportion of attempts in which the robot successfully lifts an object.

Sorting accuracy will be evaluated by whether the robot selects the correct basket for the detected category.

End-to-end sorting success will require the robot to detect, approach, grasp, transport, and release an object into the correct basket without manual intervention.

AI inference latency and frame-processing rate will also be recorded during development.

These values represent proposed development targets rather than previously achieved results.

### 9. Minimum Viable Prototype

The minimum viable prototype will focus on demonstrating a reliable autonomous sorting process involving two object categories and two designated baskets.

The robot should be able to:

1. Detect a supported clothing item or toy ball.
2. Classify the object.
3. Estimate its position.
4. Move toward the object.
5. Pick it up using the robotic arm and gripper.
6. Select the correct basket based on the object category.
7. Transport the object to that basket.
8. Release the object.

The minimum demonstration goal is to successfully sort at least one supported clothing item and one toy ball into their respective baskets.

The robot will initially operate with fixed basket locations and controlled object placements to reduce unnecessary complexity.

### 10. Future Improvements

Once the minimum viable prototype is functioning reliably, possible improvements include:

- Recognizing additional household object categories.
- Handling loose T-shirts and other irregularly shaped clothing.
- Sorting multiple objects during a single cleaning session.
- Recognizing baskets dynamically instead of relying on fixed locations.
- Improving grasp planning for different object shapes.
- Developing more advanced obstacle avoidance and navigation.
- Implementing automatic recovery from unsuccessful grasps.
- Adding a user interface for monitoring and controlling tasks.
- Extending the system to larger and less controlled indoor environments.

These features will remain optional until the core autonomous sorting system has been successfully demonstrated.

### 11. Expected Outcome

By December 15, 2026, the project aims to demonstrate an autonomous mobile robot capable of recognizing, collecting, and sorting lightweight household objects into two designated baskets.

The demonstration will focus on two categories: clothing and toy balls.

The robot will use the RDK X5 for AI-based perception and high-level coordination, integrating navigation and robotic manipulation to complete a meaningful physical task.

The final project will include source code, hardware and software documentation, experimental testing results, and a demonstration video.

The primary measure of success will be the robot's ability to complete an autonomous sorting cycle, from object detection to placement in the correct basket, without manual intervention.

---

**Project Repository:** https://github.com/bheesha/RDK-X5-Room-Organizer

**Challenge:** D-Robotics Robotics Dream Keeper Challenge, Winter 2026
