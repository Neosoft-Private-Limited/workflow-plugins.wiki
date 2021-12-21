### Description 

**Workflow persistence** means to save the complete state of a workflow to a durable store. An important capability of workflows is that they can be _persisted (saved and reloaded at a later time)_. 

Since workflows are typically long running processes, they will need to be persisted to storage between steps. There are several **persistence providers** available as separate **Nuget packages** like:

* **SQL Server : (Elsa.Persistence.EntityFramework.SqlServer)** 
* **MySQL**
* **Sqlite**
* **MongoDB**
* **PostgreSQL**

### SQL Server

To use SQL Server as the EF Core provider, add the **Elsa.Persistence.EntityFramework.SqlServer** package.

Then update your Startup class as follows:

```bash
using Elsa.Persistence.EntityFramework.SqlServer

public void ConfigureServices(IServiceCollection services)
{
    services.AddElsa(options => options.UseEntityFrameworkPersistence(ef => ef.UseSqlServer("Server=local;Database=Elsa")));
}
```