Timers provide following activities,
* **Timer** : Triggers at a specified interval.
* **Start At** : Triggers at a specified moment in time.
* **Cron** : Triggers periodically based on a specified CRON expression.
* **Clear Timer** : Cancel a timer so that it is not executed.

### Use Case
* **A Timer is used to create a delay in the workflow to prevent the immediate triggering of a subsequent event/activity.**
* **In a workflow whenever a timer node is encountered, then the workflow execution will be paused for the configured amount of minutes/hours and resume from it when the delay time elapses.**


![Timer1](https://user-images.githubusercontent.com/80381121/146183510-3975d7a5-9a29-4d31-b65e-5133e6be4db2.png)