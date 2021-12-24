## Ticket Processing Workflow

### Description
Short-running Workflows can be useful to implement a business rules engine, while long-running workflows greatly simplify the implementation of complex processes that involve coordinating between multiple agents (users & machines).

Ticketing feature is basically used to track issues related to agents, or events. A ticket is a work request created in response to a situation that requires further investigation.

Below is a simplified process flow for an Ticket processing.

![ticket-proccessing-workflow](https://user-images.githubusercontent.com/88362571/141998294-120dee36-1cbb-4f5d-beb0-59f9dda1bd16.png)

You can get all the details of this workflow [here](https://github.com/NeoSOFT-Technologies/workflow-plugins/wiki/Ticket-Processing).

![TicketProcessing1](https://user-images.githubusercontent.com/80381121/147090911-8a1fae51-2357-4e40-8fc6-b8fdcf8f8ac6.png)
![TicketProcessing2](https://user-images.githubusercontent.com/80381121/147090912-db8a8a13-72f1-477e-bcce-7bff8a308dd9.png)
![TicketProcessing3](https://user-images.githubusercontent.com/80381121/147090913-935b90f6-7985-46e5-ad46-2cda9cc50b65.png)
![TicketProcessing4](https://user-images.githubusercontent.com/80381121/147090914-7f3f5cf7-30ad-4ab7-82a0-f05f7bbfe59f.png)
![TicketProcessing5](https://user-images.githubusercontent.com/80381121/147090916-d7968373-4ff7-4bb3-9a7a-b04172151dae.png)
![TicketProcessing6](https://user-images.githubusercontent.com/80381121/147090919-ab29b90a-f7ce-46da-b5cf-4af80b1c5334.png)


## Activity Explanation
Explanation for highlighted activities are as follows:

***

### 1. If/Else

The **If/Else activity** evaluates a **Boolean expression** and continue execution depending on the result.

The If/Else has three branches : **True**, **False** and **Done**.
If you have a **True outcome**, it executes immediately and then the Done branch is executed.
But if you have a **False outcome**, it's waiting on the Done branch before execution.

![CF_IfElse](https://user-images.githubusercontent.com/80381121/147090902-7bab114f-e9d9-4691-8571-1cc190277f92.png)

This activity will check if the **Priority** is high or not.

![CF_IfElse2](https://user-images.githubusercontent.com/80381121/147090904-36fe06a4-1fd9-4926-9160-3326b1fe4477.png)

***

### 2. Correlate 

Correlate activity sets the **CorrelationId** of the workflow to a given value. Elsa enables you to **_correlate_** workflows with a application-specific values. These values can be anything, but typically represent an _identifier of an entity in your domain_.

![Correlate1](https://user-images.githubusercontent.com/80381121/147090907-fdeb6f7b-a345-4948-8c36-23b763b0f7ce.png)

This will set **TicketId** as **CorrelationId**.

![Correlate2](https://user-images.githubusercontent.com/80381121/147090909-00049ef3-f299-497a-9e0b-1fef0ac9abaf.png)

***

### 3. Timer

Timer triggers at a **specified interval**. It is used to create a **delay** in the workflow to prevent the immediate triggering of a subsequent event/activity.
In a workflow whenever a timer node is encountered, then the workflow execution will be **paused for the configured amount of minutes/hours** and resume from it when the delay time elapses.

![Timer2](https://user-images.githubusercontent.com/80381121/147090920-64635042-6a56-4f2f-9c33-28eaca649bbe.png)

Here we have **One minute** time interval.

![Timer3](https://user-images.githubusercontent.com/80381121/147090922-8f9e257a-da5e-4744-b6e3-148e76794cb8.png)