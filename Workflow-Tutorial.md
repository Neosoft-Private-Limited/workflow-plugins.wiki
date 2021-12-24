## Expense Claim Workflow

### Description
Employees need to submit expense forms for their managers to approve, but if they all send them by e-mail, managers will find it difficult to keep track. Hence in this workflow, we have used the email format application that would be submitted by the employees. The process consists of an approval decision task, followed by an administrative task to pay the expense claim.

The manager may choose to only reject some items on the claim, in which case the process includes an additional task to list the rejected items, so that the person who pays the expense claim can recalculate the total.

### Workflow Diagram
![ExpenseClaimWorkflow](https://user-images.githubusercontent.com/80381121/143547596-c6222785-6454-4aee-8ed1-c7e5bbe208d9.png)

You can get all the details of this workflow [here](https://github.com/NeoSOFT-Technologies/workflow-plugins/wiki/Expense-Claim).

![ExpenseClaim4](https://user-images.githubusercontent.com/80381121/147062793-86be93d3-e39c-4bde-8560-5a5b265df7da.png)
![ExpenseClaim5](https://user-images.githubusercontent.com/80381121/147062800-1271d309-9c03-4c5a-bba1-045537d57795.png)
![ExpenseClaim6](https://user-images.githubusercontent.com/80381121/147062805-18045863-5515-46c9-9f09-c40bba93aa04.png)

## Activity Explanation
Explanation for highlighted activities are as follows:

***

### 1. HTTP Endpoint

HTTP Endpoint activity handles an **incoming HTTP request**. It allows to specify a relative path on your workflow server's domain.

![HttpEndpoint1](https://user-images.githubusercontent.com/80381121/147066216-51d3b834-fe5b-4400-9ceb-58385532a445.png)

You need to specify **Path** for the incoming HTTP request as follows:

![HttpEndpoint2](https://user-images.githubusercontent.com/80381121/147066232-85b31a1b-1371-4592-88bd-22db5023ba3f.png)

***

### 2. Fork

The Fork activity simply forks workflow execution into multiple branches. 

![CF_Fork](https://user-images.githubusercontent.com/80381121/147066288-6e9ae881-2bf3-4898-a7ee-b5d071e12942.png)

While adding this activity, you have to specify a list of one or more **branch names**. These branch names will be scheduled as activity **outcomes**.

![CF_Fork2](https://user-images.githubusercontent.com/80381121/147066306-ce7b62e6-636e-4c1b-b6da-a7389a77b7cb.png)

***

### 3. Signal Received

Signal Received activity** suspends** workflow execution until the specified signal is received.

![SignalReceived](https://user-images.githubusercontent.com/80381121/147066345-41ce7a88-b9cf-4a81-893b-3ec7449e901a.png)

You need to specify the name of the signal to wait for.

![SignalReceived2](https://user-images.githubusercontent.com/80381121/147066356-f595813a-0a5b-403a-8f8a-1c02f26762ea.png)

***

### 4. HTTP Redirect

HTTP Redirect activity writes an HTTP redirect response.

![HttpRedirect1](https://user-images.githubusercontent.com/80381121/147066407-4daa2db8-567c-4c22-9fa8-c8a2421dd203.png)

You need to specify the **redirect URL**.

![HttpRedirect2](https://user-images.githubusercontent.com/80381121/147066416-361750a9-77c4-483d-be1a-0b99da3702dc.png)

***

### 5. Send Email

The Send Email Activity enables you to send email from a Workflow.

![Email1](https://user-images.githubusercontent.com/80381121/147066480-8903585f-f7b1-4e3d-92db-1c17524e7146.png)

Email activity has the following settings:
* From
* To
* Subject
* Body
* Attachments

![Email3](https://user-images.githubusercontent.com/80381121/147066490-102422ad-3bdb-4905-a31a-90fbb2c436c5.png)
