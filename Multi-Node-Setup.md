We have **OrderItems** workflow as shown below: 

You can also get the workflow image by clicking <a href="https://github.com/NeoSOFT-Technologies/workflow-plugins/files/7733522/Workflow.pdf" >here</a>.

<img width="80%" height="700" src="https://user-images.githubusercontent.com/80381121/146495318-05c6b9b6-4893-4883-973e-8a15f545078a.PNG" /> 

We have a **Single Node** setup and hosted the workflow in that using **IIS** server as shown below: 

![SingleNode](https://user-images.githubusercontent.com/80381121/146537129-79a0723f-061f-45f7-9212-4b12e7703c97.png)

Here is the **Multi-Node Setup** using **NGINX** server: 

![MultiNode](https://user-images.githubusercontent.com/80381121/146492262-0f72108f-5261-4119-af8b-cb094997b962.png)

### Specifications
#### Single-Node

* API 
   * Hosting IIS
   * Server  2 Core Process / 4 GB RAM
* ELSA  
   * Hosting IIS 
   * Server  2 Core Process / 4 GB RAM
* MONGO DB 
   * Server  2 Core Process / 4 GB RAM
* Redis 
   * Server  2 Core Process / 4 GB RAM

#### Multi-Node

* NGINX :
   * Server  2 Core Process / 4 GB RAM

* API 
   * Hosting IIS
   * Number of server : 1
   * Server  2 Core Process / 4 GB RAM
* ELSA  
   * Hosting IIS 
   * Number of server : 2
   * Server  2 Core Process / 4 GB RAM
* MONGO DB 
   * Server  2 Core Process / 4 GB RAM
* Redis 
   * Server  2 Core Process / 4 GB RAM


We have tested with 10000 numbers of requests.

**The result of Single-node testing is as shown below:** 

![MN_NGIXResult1](https://user-images.githubusercontent.com/80381121/146497541-58b34855-4ca4-4c5f-9e7a-cfe435f845ab.png)
![MN_NGIXResult2](https://user-images.githubusercontent.com/80381121/146497543-1e6cd8fa-2c5a-4cc3-a231-938c3410f0d8.png)
![MN_NGIXResult3](https://user-images.githubusercontent.com/80381121/146497531-1959865a-3c17-4365-af98-0595e293c862.png)



![MN_IISResult1](https://user-images.githubusercontent.com/80381121/146497536-37325751-b1b0-4ba0-aaf1-13204306457f.png)
![MN_IISResult2](https://user-images.githubusercontent.com/80381121/146497538-5ede5fc9-da6d-4b40-86bc-53a1c3829ca2.png)
![MN_IISResult3](https://user-images.githubusercontent.com/80381121/146497540-6f55fe40-7fee-4101-bc5d-f4cc5cb2dd1f.png)

**The result of Multi-node testing is as shown below:**

![MN_NGIXResult4](https://user-images.githubusercontent.com/80381121/146549533-fa2e95f7-ca6e-4bc9-9739-80e4dfae400c.png)
![MN_NGIXResult5](https://user-images.githubusercontent.com/80381121/146549546-53877367-1659-4f69-9999-71e3da783712.png)