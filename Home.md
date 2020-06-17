### # 1) Main URL: http://localhost:9090/api/v1/ 

![image](https://user-images.githubusercontent.com/52272332/84887799-40cc3680-b0d1-11ea-925b-f3bf5a200866.png)

### 2) API method 
### Create/Add(POST): create new product 
![image](https://user-images.githubusercontent.com/52272332/84887827-4de92580-b0d1-11ea-909e-e1d73875cc9e.png)
![image](https://user-images.githubusercontent.com/52272332/84888149-cfd94e80-b0d1-11ea-9141-e5c7623e08e5.png)

![image](https://user-images.githubusercontent.com/52272332/84887837-504b7f80-b0d1-11ea-9cbf-9d2e348ca894.png)

### Retrieve/Get (GET): 
###  Get full list of products: http://localhost: 9090/api/v1/products 
![image](https://user-images.githubusercontent.com/52272332/84887840-52154300-b0d1-11ea-8d00-44334e62e019.png)

###  Get details of products with id=N: http://localhost:9090/api/v1/products/{id} 
![image](https://user-images.githubusercontent.com/52272332/84887843-53df0680-b0d1-11ea-984c-60b3d5655d93.png)

###  Fetch all products of a category:
### 		  http://localhost:9090/api/v1/products/category/{category} 
![image](https://user-images.githubusercontent.com/52272332/84887848-55103380-b0d1-11ea-9e4f-9f4f33d4892f.png)

### - Update (PUT): modify values of product with id=N 
###  PUT http://localhost: 9090/api/v1/products/{id} 
![image](https://user-images.githubusercontent.com/52272332/84887853-56416080-b0d1-11ea-93e5-7b6b25216b7a.png)

![image](https://user-images.githubusercontent.com/52272332/84887855-57728d80-b0d1-11ea-9afb-0cbe5733dc62.png)

### - Delete (DELETE): delete product with id=N 
###  DELETE http://localhost:9090/api/v1/products/{id}
![image](https://user-images.githubusercontent.com/52272332/84887862-593c5100-b0d1-11ea-898d-11e2bf867a85.png)

![image](https://user-images.githubusercontent.com/52272332/84887865-5a6d7e00-b0d1-11ea-8579-c1b452bdb0af.png)

### 3) Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡 쳐해서 보여라. 

![image](https://user-images.githubusercontent.com/52272332/84887871-5c374180-b0d1-11ea-83fd-413f79da84a4.png)

![image](https://user-images.githubusercontent.com/52272332/84887876-5e010500-b0d1-11ea-95e4-371bfed7f237.png)