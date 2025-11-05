Cricket Tournament Scheduling

This project uses Mixed Integer Linear Programming (MILP) to create an optimized schedule for a round-robin cricket tournament.

The main file is Cricket_Tournament_Scheduling.ipynb. This Jupyter Notebook is divided into three main parts:

Schedule Builder (MILP Model)

Uses the pulp library to define and solve an optimization problem.

Objective: Minimize the total travel distance for all teams.

Constraints: Includes rules for team rest days, venue rest days, match fairness, and more.

It prints the final optimized schedule to the console.

Details Finder / Distance Calculator (GUI 1)

Launches a desktop application built with tkinter.

Displays the optimized schedule in a searchable and filterable table.

You can double-click a match to see details about the teams and venue.

It includes a feature to calculate the total travel distance for any selected team.

Points Table Simulator (GUI 2)

Launches a second tkinter application.

This app lets you simulate the entire tournament based on the schedule.

You can enter the winner for each match (A, B, or T for Tie) and it will automatically generate the final points table, semifinals, and determine the champion.

🚀 How to Run

Install Libraries:
You will need Python and the following libraries. You can install them using pip:

pip install pulp pandas tabulate


(Note: tkinter is included in most standard Python installations.)

Run the Notebook:

Open and run the Cricket_Tournament_Scheduling.ipynb file in a Jupyter environment (like Jupyter Notebook, JupyterLab, or VS Code).

Run the cells in order from top to bottom.

The cell for "Schedule Builder" will solve the optimization problem.

The cell for "Details Finder/Distance Calculator" will launch the first GUI.

The cell for "Points Table" will launch the second GUI.
