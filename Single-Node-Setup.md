We have both **Single** and **Multi Node** Setup for this _OrderItems_ workflow.

This is **Single Node** setup in which workflow is hosted using **IIS** server as shown below: 

![SingleNode](https://user-images.githubusercontent.com/80381121/146537129-79a0723f-061f-45f7-9212-4b12e7703c97.png)

We have **OrderItems** workflow as shown below: 

You can also get the workflow image by clicking <a href="https://github.com/NeoSOFT-Technologies/workflow-plugins/files/7733522/Workflow.pdf" >here</a>.

<img width="80%" height="700" src="https://user-images.githubusercontent.com/80381121/146495318-05c6b9b6-4893-4883-973e-8a15f545078a.PNG" /> 


### Specifications

Each Server : 2 Core Process / 4 GB RAM
* API 
   * Hosting Server IIS
* ELSA  
   * Hosting Server IIS 
* MONGO DB Server
* Redis Server

## Scenario 1 

* 10 concurrent users and No of repetition 1000 
* Total Request 10000 
* User submit Order summary 
* Work flow Initiated 
  1. Quantity service trigger 
  1. Inventory service trigger 
  1. Submit order service trigger 
  1. Collate order status 
* Work flow concluded   

### Testing results:
**Start: 14-12-2021, 17:53**

**End:  14-12-2021, 18:02** 

The result of Single-node testing is as shown below:

**Requests:**
![MN_NGIXResult1](https://user-images.githubusercontent.com/80381121/146497541-58b34855-4ca4-4c5f-9e7a-cfe435f845ab.png)

**Statistics on requests:**
![MN_NGIXResult2](https://user-images.githubusercontent.com/80381121/146497543-1e6cd8fa-2c5a-4cc3-a231-938c3410f0d8.png)

**Response time:**
![MN_NGIXResult3](https://user-images.githubusercontent.com/80381121/146497531-1959865a-3c17-4365-af98-0595e293c862.png)

### Conclusions for Scenario 1
**The time for processing requests does not exceed the expected results.** 


## Scenario 1 

* 10 concurrent users and No of repetition 10000 
* Total Request 100000
* User submit Order summary 
* Work flow Initiated 
  1. Quantity service trigger 
  1. Inventory service trigger 
  1. Submit order service trigger 
  1. Collate order status 
* Work flow concluded  


### Testing results:
**Start: 14-12-2021, 17:53**

**End:  14-12-2021, 18:02** 


**Requests:**
![MN_IISResult1](https://user-images.githubusercontent.com/80381121/146497536-37325751-b1b0-4ba0-aaf1-13204306457f.png)

**Statistics on requests:**
![MN_IISResult2](https://user-images.githubusercontent.com/80381121/146497538-5ede5fc9-da6d-4b40-86bc-53a1c3829ca2.png)

**Response time:**
![MN_IISResult3](https://user-images.githubusercontent.com/80381121/146497540-6f55fe40-7fee-4101-bc5d-f4cc5cb2dd1f.png)

### Conclusions for Scenario 2
**The time for processing requests does not exceed the expected results. **

 

 

 

