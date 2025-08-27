# CPU Scheduling Visualizer

An interactive web application to visualize and understand various CPU scheduling algorithms. This project aims to help students and developers learn about how scheduling works in operating systems through dynamic, graphical representations of different algorithms.


## Features

- **Algorithms Supported**:

  - First-Come, First-Served (FCFS)
  - Shortest Job First (SJF)
  - Shortest Remaining Time First (SRTF)
  - Priority Scheduling
  - Round Robin Scheduling (RR)

- **Visualization Tools**:

  - Gantt Chart to depict scheduling processes.
  - Progress bars to visualise the process execution and waiting with a simulated clock.
  - CPU utilization and average waiting/turnaround time calculations.

- **User Interaction**:
  - Input processes with custom arrival time, burst time, priority, and time quantum.
  - Modify scheduling parameters and observe the effects on scheduling behavior.

## Tech Stack

- **Frontend**:
  - ReactJS
  - CSS/Bootstrap for styling
- **Backend**:
  - Javascript
  - C for scheduling logic integration


## Usage

- Choose a scheduling algorithm from the home page.
- Input the number of processes and their parameters (e.g., arrival time, burst time, priority, etc.).
- View the Gantt chart and other statistics generated for the selected algorithm.
- Experiment with different scheduling strategies and parameters to compare results.

## Screenshots

<img src="./screenshots/Home.png" alt="CPU Scheduling Visualization" width="400px" >
<img src="./screenshots/Progress.png" alt="CPU Scheduling Visualization" width="400px" >
<img src="./screenshots/Output.png" alt="CPU Scheduling Visualization" width="800px" >
<img src="./screenshots/GanttChart.png" alt="CPU Scheduling Visualization" width="800px" >




