### Description

**ELSA Workflow** is a set of workflows libraries that enable workflow execution in any .NET Standard application. Workflows can be defined using C# code or using JSON. We have used [ELSA 2](https://elsa-workflows.github.io/elsa-core/docs/next/quickstarts/quickstarts-console-hello-world) design workflow for our applications.

### NuGet Packages
We need to install some packages from NuGet Package Manager to use ELSA workflow.

* Elsa
* Elsa.Activities.Http
* Elsa.Server.Api
* Elsa.Designer.Components.Web
* Elsa.Activities.Temporal.Quartz
* Elsa.Persistence.EntityFramework.SqlServer
* Elsa.Activities.Email : This package provides the **SendEmail** Email activities

We need to also specify the _BaseUrl_ on which ELSA workflow will be running.
```bash
"Elsa": {
    "Server": {
      "BaseUrl": "https://localhost:5001"
    },
}
```

