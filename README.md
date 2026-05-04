# 🧪 API Test Automation with Postman

## 💡 About this project

This project was developed as part of my studies in API testing, focusing on automation using Postman.

The goal is to validate REST API responses, ensuring that endpoints behave correctly in terms of status codes, data structure, headers, and response time.

---

## 🎯 Objective

Practice:

* REST API testing
* HTTP response validation
* Writing automated tests
* Using variables to chain requests

---

## 🧰 Technologies Used

* Postman
* JavaScript (Chai.js assertions)
* JSONPlaceholder

---

## 🌐 API Used

**JSONPlaceholder**
https://jsonplaceholder.typicode.com

A free public REST API used to simulate CRUD operations. Ideal for testing since it does not require authentication.

---

## 🚀 Highlights

* Use of collection variables for request chaining
* JSON structure validation
* Positive and negative test scenarios (e.g., 404)
* Automated tests executable via Runner
* Response time validation

---

## ⚙️ How to Use the Collection

### 1. Import into Postman

1. Open Postman
2. Click **Import**
3. Select the file `postman-api-tests.json`
4. The collection will appear in the sidebar

---

### 2. Run individual requests

* Select a request
* Click **Send**
* Check results in the **Test Results** tab

---

### 3. Run all tests (Runner)

1. Right-click the collection
2. Select **Run collection**
3. Execute the collection
4. Analyze the test report

---

## 📌 Tested Endpoints

### 👤 Users

| Endpoint    | Method | Description       | Tests                                    |
| ----------- | ------ | ----------------- | ---------------------------------------- |
| /users      | GET    | List all users    | Status 200, array, size, structure, time |
| /users/{id} | GET    | Get user by ID    | Status 200, field validation             |
| /users/9999 | GET    | Non-existent user | Status 404, empty response               |

---

### 📝 Posts

| Endpoint    | Method | Description    | Tests                           |
| ----------- | ------ | -------------- | ------------------------------- |
| /posts      | GET    | List all posts | Status 200, quantity, structure |
| /posts      | POST   | Create post    | Status 201, data validation     |
| /posts/{id} | PUT    | Update post    | Status 200, update validation   |
| /posts/{id} | DELETE | Delete post    | Status 200, empty body          |

---

## 🧪 Test Examples

### Status Code

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

### Response Body Validation

```javascript
pm.test("Response contains 10 users", function () {
    const body = pm.response.json();
    pm.expect(body.length).to.equal(10);
});
```

### Response Body Not Empty

```javascript
pm.test("Response body is not empty", function () {
    pm.expect(pm.response.text()).to.not.be.empty;
});
```

### Response Time

```javascript
pm.test("Response time is less than 3000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(3000);
});
```

### Header Validation

```javascript
pm.test("Content-Type is application/json", function () {
    pm.expect(pm.response.headers.get("Content-Type"))
        .to.include("application/json");
});
```

---

## 🖼️ Test Evidence

### Collection Runner Results

![Collection Runner - Part 1](screenshots/collection-runner-results.png)
![Collection Runner - Part 2](screenshots/collection-runner-results2.png)

---

## 📁 Project Structure

```
.
├── README.md
├── postman-api-tests.json
└── screenshots/
    ├── collection-runner-results.png
    └── collection-runner-results2.png
```

---

## 📚 References

* JSONPlaceholder Documentation
* Postman Documentation
* Chai.js Assertion Library

---

## 👨‍💻 Author

Luiz Phillipe de Souza Santos  
API Testing | Software Engineering Student  

This project was developed for study and hands-on practice in API testing.