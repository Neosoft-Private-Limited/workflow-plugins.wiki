Using Email activity we can send email from workflow.

### NuGet Packages
We need to install **Elsa.Activities.Email** package from NuGet Package Manager to use Email Activity. This package provides the **SendEmail** activity.

We need to add **AddEmailActivities** in _Startup.cs_ file as shown below,

```bash
services
                .AddElsa(elsa => elsa
                    .AddEmailActivities(elsaSection.GetSection("Smtp").Bind)
                );
```