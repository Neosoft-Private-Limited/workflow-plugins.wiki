## Order Items Workflow

We have **OrderItems** workflow as shown below: 

You can also get the workflow image by clicking <a href="https://github.com/NeoSOFT-Technologies/workflow-plugins/files/7733522/Workflow.pdf" >here</a>.

<img width="80%" height="700" src="https://user-images.githubusercontent.com/80381121/146495318-05c6b9b6-4893-4883-973e-8a15f545078a.PNG" /> 

You can get the source code for this workflow [here](https://github.com/NeoSOFT-Technologies/workflow-plugins/tree/main/src).

![OrderItems5](https://user-images.githubusercontent.com/80381121/147078786-f191871c-5cd8-48d3-983b-89cf425a3cde.png)
![OrderItems6](https://user-images.githubusercontent.com/80381121/147078792-52ee9ea9-f280-4481-bc6e-eedf06ae5126.png)
![OrderItems7](https://user-images.githubusercontent.com/80381121/147078795-dad4d49c-e415-444c-9239-2a586952759d.png)
![OrderItems8](https://user-images.githubusercontent.com/80381121/147078797-04865e03-a646-484d-8049-f8168b8a2427.png)

## Activity Explanation
Explanation for highlighted activities are as follows:

***

### 1. For Each

Models a looping construct that is similar to C#'s **foreach** statement where the loop iterates over a collection of objects.
When providing an expression using **Json** or **JavaScript**, make sure that the expression evaluates to an **array**.

#### Properties

| Property | Description |
| --- | ---|
| Items | A collection of objects to iterate over. |

#### Outcomes

| Outcome | Description |
| --- | --- |
| Iterate | Scheduled for each iteration of the loop. When an iteration ends, the activity will automatically determine if another iteration should be scheduled. |
| Done | Scheduled when the loop has finished. |

![CF_ForEach](https://user-images.githubusercontent.com/80381121/146194312-49143c5a-2817-4af5-82b4-c2ac17131eac.png)

The loop will iterate over **Order Items**. 

![CF_ForEach2](https://user-images.githubusercontent.com/80381121/147079415-50657488-16de-496b-ae89-1cb4c0a060bb.png)