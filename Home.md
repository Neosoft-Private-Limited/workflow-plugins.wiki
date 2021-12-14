### Description
Work-flow is the modern way to develop applications. It resorts to visual development that abstracts 
and automates every step of the application development lifecycle, to reduce the complexity and time 
needed to deliver custom applications.

**ELSA Workflow** is a set of workflows libraries that enable workflow execution in any .NET Standard application. Workflows can be defined using C# code or using JSON. We have used [ELSA 2](https://elsa-workflows.github.io/elsa-core/docs/next/quickstarts/quickstarts-console-hello-world) design workflow for our applications.

### Why ELSA Workflow?
One of the main goals of ELSA is to **enable workflows in any .NET application** with **minimum effort** and **maximum extensibility**. This means that it should be easy to integrate workflow capabilities into your own application.

### NuGet Packages
We need to install some packages from NuGet Package Manager to use ELSA workflow.

* Elsa
* Elsa.Activities.Http
* Elsa.Server.Api
* Elsa.Designer.Components.Web
* Elsa.Activities.Temporal.Quartz
* Elsa.Persistence.EntityFramework.SqlServer


We need to modify _Startup.cs_ file as shown below,

```bash
public void ConfigureServices(IServiceCollection services)
        {
            var elsaSection = Configuration.GetSection("Elsa");

            // Elsa services.
            services
                .AddElsa(elsa => elsa
                    .AddConsoleActivities()
                    .AddHttpActivities(elsaSection.GetSection("Server").Bind)
                    .AddQuartzTemporalActivities()
                    .AddWorkflowsFrom<Startup>()
                );

            // Elsa API endpoints.
            services.AddElsaApiEndpoints();

            // For Dashboard.
            services.AddRazorPages();
        }
```

Now, create a Razor Page named **_Host**. Add the following content to **_Host.cshtml**;

```bash
@page "/"
@{
    var serverUrl = $"{Request.Scheme}://{Request.Host}";
}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Elsa Workflows</title>
    <link rel="icon" type="image/png" sizes="32x32" href="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/assets/images/favicon-32x32.png">
    <link rel="icon" type="image/png" sizes="16x16" href="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/assets/images/favicon-16x16.png">
    <link rel="stylesheet" href="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/assets/fonts/inter/inter.css">
    <link rel="stylesheet" href="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/elsa-workflows-studio.css">
    <script src="/_content/Elsa.Designer.Components.Web/monaco-editor/min/vs/loader.js"></script>
    <script type="module" src="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/elsa-workflows-studio.esm.js"></script>
</head>
<body>
    <elsa-studio-root server-url="@serverUrl" monaco-lib-path="_content/Elsa.Designer.Components.Web/monaco-editor/min">
        <elsa-studio-dashboard></elsa-studio-dashboard>
    </elsa-studio-root>
</body>
</html>
```

**NOTE** : The application will always serve the _Host.cshtml page.

Add following line of code in Configure method of Startup.cs file.

```bash
app.UseEndpoints(endpoints =>
            {
                // Elsa API Endpoints are implemented as regular ASP.NET Core API controllers.
                endpoints.MapControllers();

                // For Dashboard.
                endpoints.MapFallbackToPage("/_Host");
            });
```


We need to also specify the _BaseUrl_ on which ELSA workflow will be running.
```bash
"Elsa": {
    "Server": {
      "BaseUrl": "https://localhost:5001"
    },
}
```

Now run the program and open a web browser to the home page.

<img width="761" alt="ElsaHomePage" src="https://user-images.githubusercontent.com/80381121/142635032-30b0e399-1fd5-43cb-acf4-b5358478f7cc.png">

### Getting Started With Workflow Concepts

Click on _Workflow Definitions_ on dashboard and then click on _Create Workflow_,

![Start1](https://user-images.githubusercontent.com/80381121/145993625-462e6df0-a833-4fc0-9030-6f2f646661f3.png)

Then on Design page, we have to click on _Start_ button to start a new workflow,

![Start2](https://user-images.githubusercontent.com/80381121/145993637-fe7ca70d-5baa-4aae-aff7-71683ad6e52a.png)

After clicking Start button, it will show the lists of activities, 

![Start3](https://user-images.githubusercontent.com/80381121/145993647-e1185072-f98d-4da6-8a18-0623d1dc1387.png)
