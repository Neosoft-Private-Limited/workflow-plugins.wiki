### Description

An **activity** is an atomic building block that represents a single executable step on the workflow. At a bare minimum, an activity implements the **OnExecute** method, which contains the code to execute.

### Starting Activity
An activity which is the starting point of the workflow and does not have any inbound connections. They are the entry points to the workflow.

### Blocking Activity
When an activity executes, it returns an **activity execution result**, which is somewhat analogous to an MVC/API ActionResult. There are various possible results that can be returned, but the most commonly used ones are Done, Outcomes and Suspend.

When Suspend is returned (as is typically the case with blocking activities), the workflow will enter the **Suspended** state and the activity will be registered as a **blocking activity**.

### Suspended Workflow
Suspended workflows are blocked by one or more blocking activities. The only way to resume such a workflow is to trigger it with the name of one of the blocking activities.