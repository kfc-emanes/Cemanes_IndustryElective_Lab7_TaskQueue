# Cemanes_IndustryElective_Lab7_TaskQueue
A task queue using React's built-in state tools.

## Setup & Running
1. Clone the repository and enter the project directory.
```bash
    git clone https://github.com/kfc-emanes/Cemanes_IndustryElective_Lab7_TaskQueue
    cd Cemanes_IndustryElective_Lab7_TaskQueue/task-queue-sim
```

2. inside task-queue-sim, install the dependencies.
```bash
    npm install
```

3. Start the development server
```bash
    npm run dev
```
## Guide Questions

1. What makes waitingTasks application state?
waitingTasks changes dynamically during runtime whenever the user clicks ADD RANDOM TASK or ADMIT TASK, and every change must immediately trigger a React re-render across the queue.

2. Why should the service queues and waiting queue share a common state owner?
Admitting a task is an atomic transition that simultaneously removes an item from waitingTasks and appends it to either highPriorityQueue or one of the regularQueues; keeping them in App allows a single handler to handle both updates without issues.

3. What is the difference between FIFO behavior and priority-based admission?
Strict FIFO always admits the oldest item at index 0 regardless of its urgency. On the other hand, priority-based admission scans the queue to admit HIGH tasks ahead of older REGULAR tasks.

4. Why must FIFO still be preserved among tasks having the same priority?
Preserving the order of arrival within each priority level guarantees fairness, ensuring an earlier HIGH (or REGULAR) task is never skipped by a newer task of the exact same priority. Pretty much first come, first serve.

5. Why is queue duration better treated as derived state?
Queue duration is always determined by the tasks currently inside that queue. When storing it in a separate useState, it risks getting desynchronized when tasks are added, checked out, or cleared from the queue.

6. What could go wrong if you call waitingTasks.splice(...) directly?
splice() mutates the existing array reference in place. Basically, React compares state references with Object.is(), so mutating without creating a new array reference can fail to trigger a re-render or cause double-mutation bugs under StrictMode.

7. How do callback props allow a child component to cause a parent state change?
App passes handler functions (such as onAddRandomTask and onAdmitTask) down via props to TaskControls; when a button fires onClick, it invokes the parent's function, which calls App's state setters and re-renders the component tree with the updated props.