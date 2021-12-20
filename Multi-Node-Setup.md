### Multi-Node setup for **OrderItems** workflow

Here is the **Multi-Node Setup** using **NGINX** server: 

![MultiNode](https://user-images.githubusercontent.com/80381121/146492262-0f72108f-5261-4119-af8b-cb094997b962.png)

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
* MONGO DB 
* Redis 



**The result of Multi-node testing is as shown below:**

![MN_NGIXResult4](https://user-images.githubusercontent.com/80381121/146549533-fa2e95f7-ca6e-4bc9-9739-80e4dfae400c.png)
![MN_NGIXResult5](https://user-images.githubusercontent.com/80381121/146549546-53877367-1659-4f69-9999-71e3da783712.png)