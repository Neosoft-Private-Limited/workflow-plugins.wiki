### Description

A **custom workflow activity** is a step created and used within the workflow engine. It allows you to add **complex processing steps** to your configurable workflows. If you want to achieve a business task within a workflow or dialog then custom workflow is an option.

One of the great features of a custom workflow activity is that it can **take input parameters** and **generate output parameters**.

***

### Hello World Activity

We will take a look at a simple activity called **_Hello World Activity_** that writes the text Hello World to standard out.

Creating a custom activity typically involves the following steps:

Create a new **Activities** folder in the Workflow project. Then create a new class called HelloWorld.

```bash
using Elsa.Services;
using Elsa.Attributes;

namespace ElsaWorkflowServer.Activities
{
    public class HelloWorld : Activity
    {
        protected override IActivityExecutionResult OnExecute()
        {
            Console.WriteLine("Hello World!");

            return Done();
        }
    }
}
```
The above code has the absolute minimum requirement to implement an activity by implementing the **IActivity** interface which is inherited from the **Activity** base class.

The activity does two things:
1. Perform some work (writing some text to the console).
1. Return an **IActivityExecutionResult** - an **OutcomeResult** in this example.

In order for this activity to be easier to understand by users of the workflow designer, it is recommended to provide a _**Category**_, _**DisplayName**_ and a _**Description**_ as metadata by applying the _**ActivityAttribute**_ on the class:

```bash
[Activity(
    Category = "Custom",
    DisplayName = "Hello World Message",
    Description = "Write Hello World text to standard out."
    )]
```

The **HelloWorld** activity class will look like:

```bash
using Elsa.Services;
using Elsa.Attributes;
using System;
using Elsa.ActivityResults;

namespace ElsaWorkflowServer.Activities
{
    [Activity(
    Category = "Custom",
    DisplayName = "Hello World Message",
    Description = "Write Hello World text to standard out."
    )]
    public class HelloWorld : Activity
    {
        protected override IActivityExecutionResult OnExecute()
        {
            Console.WriteLine("Hello World!");

            return Done();
        }
    }
}
```

**Register Activity**:
Before we can actually use the activity on a workflow, we need to register it with Elsa. To do that, update the **ConfigureServices** class of _Startup.cs_ file and add the following code right after the _.AddHttpActivities()_ invocation:

```bash
.AddActivity<HelloWorld>()
```

Now, start the web application and create a new workflow by adding _HTTP Endpoint activity_ with path **_/custom-activity_**. Then add a new activity named **Hello World Message**:

![CustomActivity1](https://user-images.githubusercontent.com/80381121/146346229-4300ca93-646c-4fcd-926e-6b991744e785.png)

Publish the workflow. The workflow will look like this:

![CustomActivity2](https://user-images.githubusercontent.com/80381121/146346248-29799a51-d38f-4837-957b-1fc51c7d3841.png)

Open Postman and execute the following request to invoke the workflow using the Elsa API:
```bash
https://localhost:5001/custom-activity
```
The response should look like this in Terminal:

![CustomActivity3](https://user-images.githubusercontent.com/80381121/146346279-467a42b0-bbf5-4d87-9c83-fbb82af59c2a.png)

### PAN Verification Activity

**PAN Verification Activity** verifies the PAN Number.

The **PanVerification** class under Activities folder will look like:

```bash
using Elsa.ActivityResults;
using Elsa.Attributes;
using Elsa.Expressions;
using Elsa.Server.IServices;
using Elsa.Server.Models.Sandbox;
using Elsa.Services;
using Elsa.Services.Models;
using System;
using System.Threading.Tasks;

namespace Elsa.Server.Activities
{
    [Action(
        Category = "Custom",
        DisplayName = "PAN Verification",
        Description = "Verify PAN Number",
        Outcomes = new[] { "Success", "Failed" }
    )]
    public class PanVerification : Activity
    {
        private readonly ISandboxService _sandboxService;
        public PanVerification(ISandboxService sandboxService)
        {
            _sandboxService = sandboxService;
        }

        [ActivityInput(
            Label = "PAN Number",
            Hint = "PAN Number to verify",
            SupportedSyntaxes = new [] { SyntaxNames.Literal, SyntaxNames.Liquid, SyntaxNames.JavaScript }
        )]
        public string PanNumber { get; set; }

        [ActivityInput(
            Label = "Consent",
            Hint = "Y if you have consent from PAN Card Holder",
            SupportedSyntaxes = new[] { SyntaxNames.Literal, SyntaxNames.Liquid, SyntaxNames.JavaScript }
        )]
        public string Consent { get; set; }

        [ActivityInput(
            Label = "Reason",
            Hint = "Reason for PAN Card Verification",
            SupportedSyntaxes = new[] { SyntaxNames.Literal, SyntaxNames.Liquid, SyntaxNames.JavaScript }
        )]
        public string Reason { get; set; }

        [ActivityOutput(
            Hint = "PAN Verification Response"
        )]
        public PanBasicData Output { get; set; } = default!;

        protected override async ValueTask<IActivityExecutionResult> OnExecuteAsync(ActivityExecutionContext context)
        {
            AuthenticateResponse authenticateResponse = await _sandboxService.AuthenticateAsync();
            VerifyPanRequest request = new VerifyPanRequest()
            {
                PanNumber = PanNumber,
                Consent = Consent,
                Reason = Reason
            };
            BaseResponse<PanBasicData> response = await _sandboxService.VerifyPanAsync(request, authenticateResponse.Access_token);
            Output = response.Data;
            if (Output is not null && Output.Status.ToLower().Equals("valid"))
            {
                return Outcome("Success");
            }
            else
            {
                return Outcome("Failed");
            }
        }
    }
}
```

Activities can have properties. These properties can be made available to visual workflow composers by annotating them with **ActivityInputAttribute** and **ActivityOutputAttribute**.

These attributes have more properties:

* **Name**: Controls the technical name of the property.
* **Label**: Controls the display text when rendering this property on a form in the activity editor.
* **Hint**: Controls the hint text displayed underneath the field editor in the activity editor.
* **SupportedSyntaxes**: Controls what syntaxes are available to use when specifying a value for this property through the activity editor.

The results of this activity after executing the request are as shown below:

#### PAN Success Response
![PAN Success Response](https://user-images.githubusercontent.com/80381121/146379669-969b9f5d-e490-4fc0-ad98-cf4c504a19e2.PNG)

#### PAN Failure Response
![PAN Failure Response](https://user-images.githubusercontent.com/80381121/146379677-9a54b7f8-0695-43ab-9fb5-dc6783426824.PNG)
