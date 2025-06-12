| #  | Question                                                                        | Answer                     | Objective | Function | Constraint |
|----|----------------------------------------------------------------------------------|----------------------------|-----------|----------|------------|
| 1  | What is the range of arm rotation required for plucking?                        | Approximately 180          |           |          | ✓          |
| 2  | Is the bot be cost effective?                                                   | Yes                        | ✓         |          |            |
| 3  | Will the bot be automated?                                                      | Yes                        | ✓         |          |            |
| 4  | Is portability a key requirement for the bot?                                   | Yes                        | ✓         |          |            |
| 5  | What is the desired speed of bot's movement?                                    | approximately 0.1km/hr     |           |          | ✓          |
| 6  | What is the dimension of prototype?                                             | About 20X25X40 cms         |           |          | ✓          |
| 7  | Will the bot be able to detect obstacles?                                       | Yes                        |           | ✓        |            |
| 8  | Will the bot pluck the target?                                                  | Yes                        |           | ✓        |            |
| 9  | What materials will be used for constructing the prototype?                     | Ecofriendly materials      | ✓         |          |            |
| 10 | Is there any storage facility incorporated in it?                               | Yes                        | ✓         |          |            |
| 11 | Can the bot pluck different fruit sizes?                                        | Yes                        | ✓         |          |            |
| 12 | Who are the intended users of plucking bot?                                     | Small scale farmers        | ✓         |          |            |
| 13 | What type of power source should the battery use?                               | Secondary battery          | ✓         |          |            |
| 14 | Can the bot pluck different fruit sizes? (duplicate)                            | Yes                        | ✓         |          |            |
| 15 | Will the bot operate on different terrains?                                     | Confined to even surface   |           |          | ✓          |
| 16 | What should be the maximum weight of the bot?                                   | Light weighted             | ✓         |          |            |
| 17 | Will the arm be adjustable according to the fruit size?                         | Yes                        | ✓         |          |            |
| 18 | Will the damage of the fruit be minimum?                                        | Yes                        |           | ✓        |            |
| 19 | Will the bot contain a grip to hold and pluck the fruit?                        | Yes                        |           | ✓        |            |
| 20 | What will be the approximate price of the bot?                                  | Upto 5000                  |           |          | ✓          |

## Objective

There is a need for a fruit plucking bot which is automated, easily portable, has moderate movement speed, is made from eco-friendly materials, and has a facility to store collected items. This solution is especially useful for small-scale farmers.

## Objective & Constraints

There is a need for a fruit plucking bot which is automated, easily portable, has moderate movement speed, is made from eco-friendly materials, and has a facility to store collected items, useful for small-scale farmers.

# Fruit Plucking Bot – Problem Definitions

This repository contains the structured problem definitions for an automated, eco-friendly **Fruit Plucking Bot**, useful for small-scale farmers.

---

## PROBLEM DEFINITION 3.1 – Constraints

This project aims to develop an automated, portable, and efficient fruit plucking bot that is eco-friendly and practical for small-scale farmers. The bot must operate with moderate speed, be easy to transport, and should meet the basic agricultural constraints, particularly in even terrains. The bot’s movement and structure must be stable and lightweight while staying within the proposed cost limit of Rs. 5000.

| SL.NO | Constraints |
|-------|-------------|
| 1 | Works only on even terrains. |
| 2 | Budget limited to Rs. 5000. |
| 3 | Moderate movement speed. |
| 4 | Limited to arm movement of approximately 180°. |
| 5 | Built using eco-friendly and sustainable materials. |
| 6 | Compact dimensions: 25×30×40 cm. |

---

## PROBLEM DEFINITION 3.2 – Functions

The project intends to serve small-scale farming needs by automating the fruit plucking process. The bot must perform multiple key functions such as identifying fruits, navigating the field, adjusting its arm based on the fruit size, and safely collecting them. These functions should enhance productivity, reduce manual effort, and increase efficiency in harvest collection.

| SL.NO | Functions |
|-------|-----------|
| 1 | Detects obstacles using IR or ultrasonic sensors. |
| 2 | Identifies and plucks fruits of various sizes. |
| 3 | Adjusts arm length or angle based on fruit size or height. |
| 4 | Holds and plucks fruit using a gripper mechanism. |
| 5 | Stores collected fruits in a designated internal container. |
| 6 | Ensures eco-friendly and energy-efficient operation. |

---

## PROBLEM DEFINITION 3.3 – Working and Mechanism

This bot is designed to operate in a small-scale agricultural field, where it navigates even terrain autonomously or semi-autonomously. It uses onboard sensors to detect obstacles and locates target fruits. The arm, powered by servo motors, rotates up to 180° and adjusts position according to fruit location. A gripper at the edge of the arm securely holds and plucks the fruit. The plucked fruits are stored in an inbuilt collection box. All major components are designed using sustainable materials and compact hardware to meet the budget and environmental goals.

The movement mechanism of the bot is wheel-driven and powered by DC motors, while the arm and gripper work using servo motors. A microcontroller (e.g., ESP32 or Arduino) handles sensor data and coordinates all operations such as movement, arm control, and plucking action.

---

## PROBLEM DEFINITION 3.4 – Summary

This project aims to develop an intelligent, compact, and eco-conscious fruit plucking bot tailored for small-scale agricultural use. With dimensions of 25×30×40 cm and a movement-limited arm of 180°, the bot is optimized for safe operation in flat terrains. Operating under a budget of Rs. 5000, the prototype emphasizes automation, fruit size adaptability, and built-in storage.

The bot will autonomously detect fruits and obstacles, adjust its gripper arm accordingly, and collect fruits of varying sizes without human intervention. The use of sustainable materials and energy-efficient electronics ensures minimal environmental impact and greater affordability. This solution holds promise for increasing productivity and reducing manual labor for farmers.

### Constraints

| SL.NO | Constraints |
|-------|-------------|
| 1 | Works only on even terrains. |
| 2 | Budget limited to Rs. 5000. |
| 3 | Moderate speed of movement. |
| 4 | Fixed arm movement of approximately 180°. |
| 5 | Eco-friendly build materials. |

### Functions

| SL.NO | Functions |
|-------|-----------|
| 1 | Detects and avoids obstacles. |
| 2 | Locates and identifies fruits. |
| 3 | Adjusts plucking arm based on fruit size. |
| 4 | Holds and plucks fruits using a gripper. |
| 5 | Stores collected fruits. |

---

> 📁 Use this documentation as part of your design file or GitHub project README to clearly convey the scope and purpose of your fruit plucking bot prototype.
