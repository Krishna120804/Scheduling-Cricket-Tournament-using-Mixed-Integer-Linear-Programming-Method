# Cricket Tournament Scheduling using MILP

[cite_start]This project uses Mixed Integer Linear Programming (MILP) to create an optimized, fair, and travel-efficient schedule for a 10-team, 9-venue round-robin cricket tournament, such as the ODI World Cup[cite: 2581, 2589, 2600].

[cite_start]The primary objective is to **minimize the total travel distance** for all teams while adhering to a complex set of real-world constraints, including player rest days, venue availability, and fair match distribution[cite: 2588, 2592, 2599].

The project was developed by **Dhruv Dangi** and **Krishna Nakrani** under the mentorship of **Dr. Ankush Suthar** and **Prof. [cite_start]Gautam Chauhan** at the Gujarat University School of Emerging Science and Technology (SESTECH)[cite: 2575, 2582, 2584, 2586].

## 🚀 Core Features

This repository contains not just the optimization model but also two interactive GUI applications built with Tkinter for exploring the generated schedule and simulating tournament results.

1.  [cite_start]**Optimal Schedule Generation:** The core script (`Cricket_Tournament_Scheduling.ipynb`) uses PuLP to solve an MILP model[cite: 2593]. It generates a complete 45-match round-robin schedule that minimizes total travel distance and respects all constraints.
2.  [cite_start]**Schedule Finder GUI:** An interactive Tkinter application that displays the final schedule in a sortable, filterable table[cite: 2673, 2675]. Users can:
    * [cite_start]Filter matches by team, venue, or date[cite: 2758, 2759, 2816, 2874].
    * [cite_start]Double-click any match to view detailed information about the teams (captain, coach, world ranking) and the venue (location, capacity, pitch type, weather)[cite: 2920, 2921].
3.  [cite_start]**Travel Distance Calculator:** A feature within the GUI that calculates and displays the total travel distance (in Kms) for any selected team based on the optimized schedule[cite: 2997, 2998, 3036].
4.  **Points Table Simulator:** A separate GUI that allows you to simulate the entire tournament. You can:
    * [cite_start]Enter the winner for each match sequentially (Team A, Team B, or Tie)[cite: 3068].
    * [cite_start]The application automatically calculates and displays the final points table, identifies the top 4 teams for semifinals, and allows you to simulate the knockout stage to determine the champion[cite: 3081, 3115, 3137, 3142].

## Screenshots

### Main Schedule Finder & Filtering

[cite_start] [cite: 2675, 2677]
[cite_start] [cite: 2761, 2762]
[cite_start] [cite: 2876, 2877]

### Match Details & Travel Distance

[cite_start] [cite: 2922, 2926]
[cite_start] [cite: 2999, 3017, 3036]

### Points Table Simulator

[cite_start] [cite: 3057, 3061]
[cite_start] [cite: 3083, 3084]
[cite_start] [cite: 3144, 3145]

## Methodology & Constraints

[cite_start]The problem is formulated as a Mixed Integer Linear Programming (MILP) model[cite: 2589].

### Objective Function

[cite_start]**Minimize Total Travel Distance:** The model's primary goal is to minimize the sum of the distances traveled by all teams between their matches[cite: 2638, 2639, 2641].

$$\min \left( \sum_{t1,t2,v1,v2,d} \text{distance}(v1,v2) \cdot x_{t1,t2,v2,d} \right)$$

### Key Constraints

[cite_start]The model adheres to the following critical constraints to ensure a fair and practical schedule[cite: 2643]:

1.  [cite_start]**Match Uniqueness:** Each match between any two teams occurs exactly once[cite: 2644, 2645].
2.  [cite_start]**Venue Fairness:** Each of the 9 venues hosts exactly 5 matches[cite: 2646, 2647].
3.  [cite_start]**Team Match Load:** Each of the 10 teams plays exactly 9 matches (a full round-robin)[cite: 2648, 2649].
4.  [cite_start]**Team Rest:** A minimum **4-day gap** is enforced between consecutive matches for every team[cite: 2650, 2651].
5.  [cite_start]**Venue Rest:** A minimum **3-day gap** is enforced between matches at the same venue to allow for pitch preparation and team travel[cite: 2652, 2653].
6.  [cite_start]**One Match Per Day:** At most one match can be scheduled on any given day across all venues[cite: 2654, 2655].
7.  [cite_start]**Venue Variety:** Each team plays at most once per venue[cite: 2656, 2657].
8.  [cite_start]**No Back-to-Back Matches:** Teams cannot play on consecutive days[cite: 2658, 2659].

## 🛠️ Technologies Used

* **Python 3.x**
* [cite_start]**PuLP:** Used to formulate and solve the MILP optimization problem[cite: 2593, 2605].
* [cite_start]**Tkinter:** Used to build the interactive GUI applications for the Schedule Finder and Points Table Simulator[cite: 2673].
* [cite_start]**Pandas:** Used for data handling (imported in the notebook)[cite: 2603].
* [cite_start]**Tabulate:** Used to print the final schedule to the console[cite: 2593].

## 🏃 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [repository-url]
    cd [repository-name]
    ```

2.  **Install dependencies:**
    ```bash
    pip install pulp pandas tabulate
    ```
    *(Tkinter is included in most standard Python installations.)*

3.  **Run the Jupyter Notebook:**
    ```bash
    jupyter notebook Cricket_Tournament_Scheduling.ipynb
    ```

4.  **Execute the cells sequentially:**
    * **Cell 1-3 (Libraries, Data):** Run these cells to import libraries and load the team, venue, and distance data.
    * **Cell 4 (Schedule Builder):** This is the main optimization cell. It runs the PuLP model to generate the `scheduled_matches` list. This may take a few moments to solve.
    * **Cell 5 (Details Finder/Distance Calculator):** Run this cell to launch the **Match Schedule Finder GUI**.
    * **Cell 6 (Points Table):** Run this cell to launch the separate **Points Table Simulator GUI**.

## 📁 Project Structure
. ├── Cricket_Tournament_Scheduling.ipynb # The main Jupyter Notebook with all code ├── scheduling_sports_tournaments.pdf # The project presentation/report ├── references/ # Background literature review │ ├── Round Robin Reference.pdf │ ├── Sports Timetabling Reference.pdf │ └── The Traveling Salesman Problem Reference.pdf └── README.md # This file