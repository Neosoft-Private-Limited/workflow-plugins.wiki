# Instructions to run OrderItems workflow
Step 1: Open the terminal in the root folder and run the following command:

`docker-compose up -d`

Step 2: Open OrderItems API, Elsa and Smtp4dev on the following URLs

OrderItems API - http://localhost:5001/swagger/index.html

Elsa - http://localhost:8054/

Smtp4dev - http://localhost:3000/

Step 3: Execute the PlaceOrder endpoint with the following payload


`{"orderCreatedON":"2022-04-27T13:37:18.661Z","items":[{"itemId":1,"itemName":"","quantity":0,"isAvailable":false,"itemOrderId":"","discount":0},{"itemId":3,"itemName":"","quantity":0,"isAvailable":false,"itemOrderId":"","discount":0},{"itemId":5,"itemName":"","quantity":0,"isAvailable":false,"itemOrderId":"","discount":0}]}`

![OderItems.API Swagger UI](https://user-images.githubusercontent.com/80379995/165701798-d5749a48-3845-44bd-800b-ca4a2292bd32.png)

Step 4: Wait for its response

![PlaceOrder endpoint executed](https://user-images.githubusercontent.com/80379995/165701946-1e9bc4f1-cb58-4ae0-ae4f-4659809a010d.png)

Step 5: Switch to the Elsa tab and click on workflow instances

![Workflow Instances](https://user-images.githubusercontent.com/80379995/165701953-9ea212f8-c474-45cf-90c9-484144eb8f56.png)

Step 6: Click on the recently finished instance and then click on any activity or arrow in the top right corner

![Executed instance details](https://user-images.githubusercontent.com/80379995/165701960-ce1fc56f-7ef2-4f8b-8803-6ac0ddf67ac6.png)

Step 7:  Switch to the smtp4dev tab and open the recently received email

![Mail received in Smtp4Dev](https://user-images.githubusercontent.com/80379995/165701965-ed83788b-b807-49be-bb31-1b2c23ba5bea.png)


