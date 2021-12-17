We have [OrderItems]([Workflow.pdf](https://github.com/NeoSOFT-Technologies/workflow-plugins/files/7733522/Workflow.pdf)) workflow as shown below: 

[Workflow.pdf](https://github.com/NeoSOFT-Technologies/workflow-plugins/files/7733522/Workflow.pdf)

<a href="https://github.com/NeoSOFT-Technologies/workflow-plugins/files/7733522/Workflow.pdf" >Hello</a>

<img width="80%" height="700" src="https://user-images.githubusercontent.com/80381121/146495318-05c6b9b6-4893-4883-973e-8a15f545078a.PNG" /> 

We have a **Multi-Node** setup and hosted the workflow in that using **NGINX** as shown below: 

![MultiNode](https://user-images.githubusercontent.com/80381121/146492262-0f72108f-5261-4119-af8b-cb094997b962.png)

We have tested with 3000 requests.

**The result of Multi-node testing using NGINX server is as shown:** 

![MN_NGIXResult1](https://user-images.githubusercontent.com/80381121/146497541-58b34855-4ca4-4c5f-9e7a-cfe435f845ab.png)
![MN_NGIXResult2](https://user-images.githubusercontent.com/80381121/146497543-1e6cd8fa-2c5a-4cc3-a231-938c3410f0d8.png)
![MN_NGIXResult3](https://user-images.githubusercontent.com/80381121/146497531-1959865a-3c17-4365-af98-0595e293c862.png)

**The result of single node testing using IIS server is as shown below:** 

![MN_IISResult1](https://user-images.githubusercontent.com/80381121/146497536-37325751-b1b0-4ba0-aaf1-13204306457f.png)
![MN_IISResult2](https://user-images.githubusercontent.com/80381121/146497538-5ede5fc9-da6d-4b40-86bc-53a1c3829ca2.png)
![MN_IISResult3](https://user-images.githubusercontent.com/80381121/146497540-6f55fe40-7fee-4101-bc5d-f4cc5cb2dd1f.png)

**As it can be clearly seen that response time of NGINX is very less than the response time of IIS server.**