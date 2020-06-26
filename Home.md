- 학번으로 만든 Database와 ProductTable

![db](https://user-images.githubusercontent.com/52272332/85846725-38ff4700-b7e1-11ea-9313-a2944787cef5.jpg)


### # 1) Main URL: http://localhost:9090/api/v1/ 

![image](https://user-images.githubusercontent.com/52272332/84887799-40cc3680-b0d1-11ea-925b-f3bf5a200866.png)

- HomeCotroller 를 수정하여 시작 url을 /api/v1로 변경

### 2) API method 
### Create/Add(POST): create new product 
![image](https://user-images.githubusercontent.com/52272332/84887827-4de92580-b0d1-11ea-909e-e1d73875cc9e.png)
![image](https://user-images.githubusercontent.com/52272332/84888149-cfd94e80-b0d1-11ea-9141-e5c7623e08e5.png)

![image](https://user-images.githubusercontent.com/52272332/84887837-504b7f80-b0d1-11ea-9cbf-9d2e348ca894.png)

- 마우스5를 추가하는 post요청을 보냄
- 후 id 11값을 조회하여 값이 들어간지 확인
- mysql workbench를 확인하여 db값이 변경되었는지 확인


### Retrieve/Get (GET): 
###  Get full list of products: http://localhost: 9090/api/v1/products 
![image](https://user-images.githubusercontent.com/52272332/84887840-52154300-b0d1-11ea-8d00-44334e62e019.png)

- 전체 조회

###  Get details of products with id=N: http://localhost:9090/api/v1/products/{id} 
![image](https://user-images.githubusercontent.com/52272332/84887843-53df0680-b0d1-11ea-984c-60b3d5655d93.png)

- id값이 일치한 상품을 조회

###  Fetch all products of a category:
### 		  http://localhost:9090/api/v1/products/category/{category} 
![image](https://user-images.githubusercontent.com/52272332/84887848-55103380-b0d1-11ea-9e4f-9f4f33d4892f.png)

- 카테고리 값이 같은 상품들을 모두 조회 

### - Update (PUT): modify values of product with id=N 
###  PUT http://localhost: 9090/api/v1/products/{id} 
![image](https://user-images.githubusercontent.com/52272332/84887853-56416080-b0d1-11ea-93e5-7b6b25216b7a.png)

- id값의 상품을 새로 입력한 값으로 변경 ( update )

![image](https://user-images.githubusercontent.com/52272332/84887855-57728d80-b0d1-11ea-9afb-0cbe5733dc62.png)

### - Delete (DELETE): delete product with id=N 
###  DELETE http://localhost:9090/api/v1/products/{id}
![image](https://user-images.githubusercontent.com/52272332/84887862-593c5100-b0d1-11ea-898d-11e2bf867a85.png)

![image](https://user-images.githubusercontent.com/52272332/84887865-5a6d7e00-b0d1-11ea-8579-c1b452bdb0af.png)

- delete 연산은 return 되는 값이 없으므로  204 no Content를 호출한다.
- 삭제 후 전체 조회를 하여 삭제되었는지 확인 
### 3) Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡 쳐해서 보여라. 

- pom.xml에 acutuator 사용을 위한 dependency 추가
	<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>

![image](https://user-images.githubusercontent.com/52272332/84887871-5c374180-b0d1-11ea-83fd-413f79da84a4.png)

![image](https://user-images.githubusercontent.com/52272332/84887876-5e010500-b0d1-11ea-95e4-371bfed7f237.png)

- product의 Rest api 목록 조회 가능 