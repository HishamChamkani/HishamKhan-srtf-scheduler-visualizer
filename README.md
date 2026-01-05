SRTF CPU Scheduling Visualizer

An interactive, responsive single-page web application designed to simulate and visualize the Shortest Remaining Time First (SRTF) CPU scheduling algorithm. Built with a focus on educational clarity and modern UI/UX principles.

. Live Demo

Click here to view the live application

(Note: Replace this with your actual GitHub Pages link after deployment)

 . Features

Real-time Visualization: Watch the CPU execution flow with a dynamic Gantt chart.

Preemption Highlighting: Clearly see when a running process is interrupted by a new, shorter task.

Interactive Playback:

Step-through Mode: Navigate unit-by-unit using Next/Previous controls.

Speed Control: Adjust simulation speed from 0.2x to 5.0x.

Pause/Play: Full control over the simulation timeline.

Automatic Metrics Calculation: Instant results for:

Completion Time (CT)

Turnaround Time (TAT)

Waiting Time (WT)

Response Time (RT)

Data Management:

Add custom processes with Arrival and Burst times.

Load pre-defined sample data for testing.

Export results as a JSON file.

Responsive Design: Fully optimized for mobile, tablet, and desktop viewing.

Theme Support: Toggle between professional Light and Dark modes.

. Algorithm Overview

Shortest Remaining Time First (SRTF) is the preemptive version of the Shortest Job First (SJF) algorithm.

Strategy: At any time unit, the CPU selects the process with the smallest remaining burst time among those currently in the ready queue.

Preemption: If a new process arrives with a remaining burst time strictly less than the remaining time of the process currently executing, the current process is preempted (paused), and the new process is given the CPU.

Efficiency: This algorithm minimizes the average waiting time and turnaround time compared to FCFS or non-preemptive SJF, though it may lead to starvation for longer processes.

🛠️ Technical Stack

Frontend: HTML5, Tailwind CSS

Visualization: D3.js (Data-Driven Documents)

Icons: Lucide Icons

Logic: Vanilla JavaScript (ES6+)

📥 Installation & Usage

Since this is a client-side web application, no server setup or installation is required.

Clone the repository:

git clone [https://github.com/YOUR_USERNAME/SRTF-CPU-Scheduler-Web.git](https://github.com/YOUR_USERNAME/SRTF-CPU-Scheduler-Web.git)


Open the application:
Open index.html in any modern web browser (Chrome, Edge, Firefox, Safari).

Start Simulating:

Enter process details in the sidebar.

Click RUN to start the animation.

Use the playback controls to analyze specific time intervals.
