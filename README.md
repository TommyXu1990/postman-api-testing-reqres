
# 🧪 API Testing with Postman – ReqRes API

This project uses [Postman](https://www.postman.com/) to test [ReqRes](https://reqres.in/), a public REST API for testing.

---

## ✅ Tested Endpoints

### 1. GET Single User
- **Endpoint:** `/api/users/{{id}}`
- **Asserts:**
  - Status Code: `200 OK`
  - Response body matches expected structure
  - Schema validation checks: `id`, `email`, `first_name`, etc.

### 2. POST New User
- **Endpoint:** `/api/users`
- **Request Body:**
  ```json
  {
    "name": "{{$randomFirstName}}",
    "job": "{{job_title}}"
  }
  ```
- **Asserts:**
  - Status Code: `201 Created`
  - Response contains `name`, `job`, `id`, and `createdAt`

### 3. DELETE User
- **Endpoint:** `/api/users/2`
- **Asserts:**
  - Status Code: `204 No Content`

---

## 📦 How to Use This Project

1. **Download the Collection File:**  
   - `ReqRes.postman_collection.json`

2. **Import into Postman:**  
   - Open Postman
   - Click **Import**
   - Upload the `.json` file

3. **Run the Tests:**  
   - Use the **Collection Runner** or send requests individually
   - Check test assertions in the **Test Results** tab

---

## 📸 Screenshots

Include screenshots of:
- Test assertions passing in the Postman runner
- Example request/response panels

---

## 🧠 Why This Project?

This project demonstrates:
- Mastery of Postman for API automation
- Dynamic data usage (`{{$randomFirstName}}`, `{{job_title}}`)
- Realistic test assertions
- RESTful API understanding and test case design

---

## 📬 Contact

**Tommy Xu**  
📧 tommy.xu90@gmail.com  
🔗 [GitHub](https://github.com/TommyXu1990)
