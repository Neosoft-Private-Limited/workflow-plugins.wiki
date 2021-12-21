### Description 

**Workflow persistence** means to save the complete state of a workflow to a durable store. An important capability of workflows is that they can be _persisted (saved and reloaded at a later time)_. 

Since workflows are typically long running processes, they will need to be persisted to storage between steps. There are several **persistence providers** available as separate **Nuget packages** like:

* **SQL Server**
* **MySQL**
* **Sqlite**
* **MongoDB**
* **PostgreSQL**
