# Repo-7

# Self-Moving Fruit Plucking Bot 

# TEAM INFORMATION:

<table>
  <thead>
    <tr>
      <th>Sl.no</th>
      <th>Name</th>
      <th>Roll no</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Shashank Yende</td>
      <td>214</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Pramod Indi</td>
      <td>215</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Chinmay B Sabarad</td>
      <td>242</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Anoosha Hokrani</td>
      <td>249</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Shubharani Kulkarni</td>
      <td>253</td>
    </tr>
  </tbody>
</table>


## Overview
A cost-effective, automated plucking bot designed for small-scale farmers. The bot is built using eco-friendly materials, capable of navigating even surfaces and adapting to various fruit sizes while minimizing damage during plucking.

---

## Key Details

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

# NEED STATEMENT

There is a need for a fruit plucking bot which is automated, easily portable, has moderate movement speed, made from ecofriendly objects & has a facility to store collected items, useful for small scale farmers. The movement of the arm will be approximately 180°, whose dimensions will be 25×30×40 cm, the bot is confined to work on even terrains and the budget for making the prototype will be up to Rs5000. The bot will be able to detect obstacles, it will be able to pluck fruit of different sizes, the arm of the bot will be adjusted according to the size of the fruit, the bot's mechanism will be to hold the fruit using the gripper at the edge and pluck the target.

---
# Activity 1 – Function Mapping


| TEAM5 | Functions from User Perspective     | Functions from Designer Perspective     |
|-------|-------------------------------------|------------------------------------------|
| 1     | Plucking Bot                        | Positioning the Bot                      |
|       |                                     | Detection of the target                  |
|       |                                     | Initiating the Movement                  |
|       |                                     | Navigation Control                       |
|       |                                     | Grip Pressure & Plucking                 |
|       |                                     | Securing the Plucked Item                |

# Plucking Bot - Concept Design

This project documents the conceptual design options for a self-moving plucking bot used to pick fruits or flowers based on mechanical and sensor components.


![Screenshot 2025-05-14 200619](https://github.com/user-attachments/assets/c8e906ba-f343-4b2b-87a9-478153e0ea79)


### Concept Design Table

| Serial No. | Subfunctions             | Concept 1         | Concept 2           | Concept 3         | Concept 4                   | Concept 5         |
|------------|--------------------------|-------------------|---------------------|-------------------|-----------------------------|-------------------|
| 1          | Positioning the Bot      | Wheels            | Conveyer belt       | Wheels            | Omni directional wheels     | Wheels            |
| 2          | Detection of the target  | Colour sensors    | Infrared sensors    | Colour sensors    | Ultrasonic sensors          | Infrared sensor   |
| 3          | Initiating the Movement  | Stepper motor     | DC motor            | Stepper motor     | DC motor                    | Servo Motor       |
| 4          | Navigation Control       | Line following sensors | Line following sensors | LIDAR sensor | GPS module                 | Controller        |
| 5          | Apply Grip Pressure      | Fingered gripper  | 5 Tipped plucker    | Fingered gripper  | Rotating blade              | Fingered gripper  |
| 6          | Securing the Plucked Item | Collection bin   | Conveyer Mechanism  | Trailer/Cart      | Collection bin              | Collection Bin    |

## Function Tree

![Screenshot 2025-05-14 200354](https://github.com/user-attachments/assets/fed964c5-48ee-4aa5-9716-17696f86dff3)


## Task 1 - Assign weights to the objectives

| Objectives       | Weights |
|------------------|---------|
| Safety           | 9       |
| Ease of use      | 7       |
| Portability      | 5       |
| Rate of working  | 6       |
| Cost effective   | 6       |

---

## Task 2 - Pugh Chart for the 4 Alternative Designs

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 |
|-------------------|---------|----------|----------|----------|----------|----------|
| Safety            | 9       | ++       | +        | Datum    | -        | ++       |
| Ease of use       | 7       | ++       | +        | Datum    | -        | +        |
| Portability       | 5       | +        | -        | Datum    | +        | -        |
| Rate of working   | 6       | +        | ++       | Datum    | +        | -        |
| Cost effective    | 6       | +        | +        | Datum    | -        | -        |

![Screenshot 2025-05-14 201931](https://github.com/user-attachments/assets/57ed4a3d-06ca-4a99-ba5f-ed4ca47c223b)

![Screenshot 2025-05-14 201900](https://github.com/user-attachments/assets/4fd2c180-86a6-4a2f-8338-7eb71bb36af1)

![Screenshot 2025-05-14 201832](https://github.com/user-attachments/assets/174b45f9-4b1b-4793-81bf-c0dca1996707)

![Screenshot 2025-05-14 201801](https://github.com/user-attachments/assets/167f7651-4a8e-4192-b8bf-8fcf5f98771c)

![Screenshot 2025-05-14 201738](https://github.com/user-attachments/assets/64c0dd1c-67d9-496a-adc3-93c28e3d3dbb)

### Scores

| Design    | Score (+) | Score (-) | Total |
|-----------|-----------|-----------|--------|
| Design 1  | 54        | 0         | 54     |
| Design 2  | 39        | 0         | 39     |
| Design 3  | 0         | 0         | 0      |
| Design 4  | 17        | 16        | 1      |
| Design 5  | 36        | 6         | 30     |

### Task 3: Justification for the Scores Given

| Design No. | Objective       | Score Allocated | Justification for the Score                                                                 |
|------------|----------------|------------------|---------------------------------------------------------------------------------------------|
| 1          | Safety          | 14               | It is safer to use and no risk of injuries and self processing                             |
|            | Ease of Use     | 14               | No strain while using as self processing                                                   |
|            | Portability     | 8                | Easily movable due to presence of wheels for movement                                      |
|            | Rate of working | 12               | Use of colour sensors and line following sensor                                            |
|            | Cost            | 6                | Moderately cost effective having great features compared to others                         |
| 2          | Safety          | 9                | Ensures safety comparatively less than design1                                             |
|            | Ease of Use     | 7                | Self processing thus easy to use                                                           |
|            | Portability     | 5                | Portability less comparatively than 1 because of more weight of rotating sensors           |
|            | Rate of working | 12               | Use of rotate and cut mechanism to cut the fruits and collect them in the bin              |
|            | Cost            | 6                | Moderate cost effective having good features                                               |
| 3          | Safety          | 0                | Datum                                                                                      |
|            | Ease of Use     | 0                | Datum                                                                                      |
|            | Portability     | 0                | Datum                                                                                      |
|            | Rate of working | 0                | Datum                                                                                      |
|            | Cost            | 0                | Datum                                                                                      |
| 4          | Safety          | -9               | Has trimming blades making less safer                                                      |
|            | Ease of Use     | -7               | Needs maintenance of sharp edges of trimmer regularly                                      |
|            | Portability     | 5                | Portable easily due to presence of wheels                                                  |
|            | Rate of working | 6                | Use of sharp high rpm blade for trimming of the fruit from the stem itself                 |
|            | Cost            | 6                | Moderate cost effective having good features                                               |
| 5          | Safety          | 18               | Safer to use and no risk of injuries and self processing                                   |
|            | Ease of Use     | 7                | Self processing with sensors                                                               |
|            | Portability     | 5                | Portability less comparatively as presence of conveyer belt                                |
|            | Rate of working | -6               | Use of reliable conveyer belt and camera sensor                                            |
|            | Cost            | 6                | Moderate cost effective having good features                                               |

![Screenshot 2025-05-14 202848](https://github.com/user-attachments/assets/d0458cd0-4916-4f18-87e0-eb32c2bb3349)

### Activity 2.2: Subsystem List

| SL. No. | Subsystem                    |
|--------:|------------------------------|
| 1       | Sensing & navigation unit    |
| 2       | Gripping & plucking unit     |
| 3       | Collection & storage unit    |

### Activity 3: Interaction Details

#### Sensing & Navigation Unit

| Interaction Type | Sensing & Navigation Unit | Gripping & Plucking Unit |
|------------------|----------------------------|---------------------------|
| Spatial          | -                          | ✓                         |
| Data             | ✓                          | ✓                         |
| Material         | ✓                          | -                         |

#### Gripping & Plucking Unit

| Interaction Type | Gripping & Plucking Unit | Collection & Storage Unit |
|------------------|--------------------------|----------------------------|
| Spatial          | ✓                        | -                          |
| Data             | ✓                        | -                          |
| Material         | -                        | ✓                          |

#### Collection & Storage Unit

| Interaction Type | Collection & Storage Unit | Sensing & Navigation Unit |
|------------------|---------------------------|----------------------------|
| Spatial          | -                         | ✓                          |
| Data             | -                         | ✓                          |
| Material         | ✓                         | -                          |

