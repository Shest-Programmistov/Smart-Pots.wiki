# Smart Pots - Customer Requirements Analysis Document

## Aplication purpose
Nowadays, there is a rise in popularity for houseplants, especially among millennials. However, it is quite a challenge to continuously monitor the moisture level of home plants. At the same time, lots of discipline is needed in order to nourish plants according to their specific needs. Wouldn’t it be nice to fill up a container once a week and not have to care about watering your plants at all?

This **IoT** project aims at implementing **remote care for a potted plant** through sensors and robotics, which monitor its state.

## Application Objectives
The application objectives are as follows:
- Automatically water the soil when required (automatic irrigation);
- Provide optimal water supply based on environment and plant characteristics;
- Monitor plant by querying climatic conditions (i.e. temperature and humidity);
- Generate visual graphs with the polled values over time;
- Analyze the moisture level.

_Note:_ The following objective was not completed:
- Provide a revival plan for underwatered/ overwatered plants.

## Target Group
### This project targets:

1. **(at home) plant owners**, who either:
are busy and want to spend less time watering and taking care of plants,
are on vacation, thus needing a system to remotely take good care of their plants, or
want to have plants as decor, but not deal with the responsibility of watering them.
2. **Plant-related business** (e.g. plant shop) **owners**, who need their plants to be nourished and want to optimize the caring process, so that a minimum number of employees is needed.

### User Stories
- As a busy individual, I want to water my plants remotely.
- As a plant owner, I want each plant to receive proper care according to its needs.
- As a person who does not pay much attention to my plants, I want to be notified when the water container of my plant is empty or almost empty.
- As a busy mother, I want to be given an estimation about when the water recipient of a plant is going to be empty.
- As a plant shop owner, I want a way to water my plants that implies minimal effort from my employees.
- As a person looking to buy a present, I want to be able to give a self-sufficient plant (so that the receiver does not have responsibilities because of that present).

# Requirements Collection
Based on what the users would ask for, the project requirements include the following:
- remotely water the plants;
- optimally choose water supply;
- analyze data about plant water consumption, plot it and have it available for the user.

_Note:_ The following requirements were not completed:
- notify the user when the water container needs to be filled;
- notify the user when odd behavior has been detected.


## Requirements Interpretation and Prioritization
### 1. Functional/ Non-functional Tasks Labeling
#### Functional Tasks
- compute the water quantity needed for the plant to thrive, taking into  consideration the environment conditions and the plant characteristics;
- store data about each plant in a flower pot.

_Note:_ The following requirements were underestimated and eventually not completed:
- constantly advise the user to refill the water container;
- measure plant metadata in order to detect odd behavior.


#### Non-functional Tasks
- find a way to interact with the user (develop web or mobile app);
- compute the plant metadata by a certain metric;
- find a way to analyze and plot the data.

### 2. Grouping Tasks (value / difficulty)
As a team, we organized several meetings and successfully collaborated on developing the project. Our progress can be tracked on the PR list and Issues board.

#### Front-End
1. choose front-end technology for Web App (5 / 3) - *Ţifui Alexandru*
1. define the conceptual design of the web page (5 / 2) - *Ţifui Alexandru*
1. define UI/UX (3 / 3) - *Ţifui Alexandru*

The following tasks were underestimated and not completed:
* send the user statistics about their plants (13 / 5)
* get plant characteristics from the user (13 / 5)

#### Back-End
1. choose technology for the web API and the DB (13 / 5) - @all
1. define endpoints for the required actions (8 / 8) - @all
1. design the database (8 / 3) - @all
1. define the architecture (13 / 8) - @all
1. choose the suitable network protocols (8 / 5) - *Tudor Raluca*
1. measure plant characteristics (13 / 5) - *Dumitrescu Delia*
1. calculate the amount of water necessary for the plant (13 / 8) - *Blahovici Andrei*
1. generate statistics about the plants (13 / 8) - *Ganea Antonio*
1. thoroughly test the functionalities (5 / 5) - *Dumitrescu Delia*
1. integrate authentication within the app (5 / 5) - *Preda Mihai*
1. populate database with real data (3 / 3) - *Preda Mihai*
1. integrate MQTT (3 / 3) - *Tudor Raluca*

The following tasks were underestimated and not completed:
* estimate the time when the water container will be empty (13 / 5)
* notify the user when the water container is empty (13 / 5)


## Issues value / difficulty diagram
![Issues Plot](https://github.com/Shest-Programmistov/Smart-Pots/blob/main/IssuesPlot.jpeg)