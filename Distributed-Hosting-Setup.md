### Distributed Hosting setup for **OrderItems** workflow

Here is the **Distributed Hosting Setup** using **NGINX** server: 

![Blank board](https://user-images.githubusercontent.com/80381121/182845904-bd80e06c-2542-42c1-a5b8-3a3aa605d6a0.png)
![MultiNode2](https://user-images.githubusercontent.com/80381121/147354120-cac392f6-e795-46c8-81cc-f8b744a5d16e.png)

### Specifications
Each Server : 2 Core Process / 4 GB RAM

* NGINX :
* API 
   * Hosting Kestrel
   * Number of server : 1
* ELSA  
   * Hosting Kestrel
   * Number of server : 2
* RabbitMQ
* MONGO DB Server
* Redis Server

## Scenario 1
* 10 concurrent users and No of repetition 30000 
* Total Request 300000
* User submit Order summary 
* Work flow Initiated 
  1. Quantity service trigger 
  1. Inventory service trigger 
  1. Submit order service trigger 
  1. Collate order status 
* Work flow concluded 

### Testing results:
**Start: 14-12-2021, 15:20**

**End:  14-12-2021, 20:10** 


The result of Distributed hosting testing is as shown below:

**Requests:**

![MN_NGIXResult4](https://user-images.githubusercontent.com/80381121/146744882-b7590c3a-c668-494b-9a95-df69b047b305.png)

**Statistics on requests:**

![MN_NGIXResult5](https://user-images.githubusercontent.com/80381121/146744886-6c7e4114-a85f-424c-b5df-1bbca227edca.png)

**Response time:**

![MN_NGIXResult6](https://user-images.githubusercontent.com/80381121/146744875-0f563a75-afc2-44a2-9e0e-95b36524206c.png)

### Conclusions for Scenario 1
**The time for processing requests exceeds the expected results.**