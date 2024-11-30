
# **API Collection**

## **Base URL**
All API requests will be made to the following base URL:
```
http://your-domain.com/..
```
---

## **Endpoints**

### 1. **Public Routes**

#### **Test Page**
- **Endpoint**: `GET /api/test`
- **Description**: Unprotected route for testing purposes.
- **Request Headers**: None
- **Response**:
    ```json
    {
        "message": "Un-Protected Route ((Test page))"
    }
    ```

---



### 2. **Authentication Routes**

---
#### **Register**
- **Endpoint**: `POST /api/auth/register`
- **Description**: Registers a new user. Returns a token if the registration is successful. Registration is not allowed for `role_id: 1` (Admin).
- **Request Headers**: None
- **Request Body**:
    ```json
    {
        "first_name": "John",
        "last_name": "Doe",
        "email": "johndoe@example.com",
        "password": "password123",
        "role_id": 2,
        "company_name": "Tech Co"  // Required only for role_id: 2 (Company)
    }
    ```

- **Validation Rules**:
  - `first_name`, `last_name`, `email`, `password`, and `role_id` are required.
  - `role_id` must be either `2` (Company) or `3` (Student).
  - `company_name` is required if `role_id` is `2`.
- **Response**:
    ```json
    {
        "user": {
            "id": 1,
            "name": "John Doe",
            "email": "johndoe@example.com",
            "role_id": 2
        },
        "role": "company",
        "token": "your_access_token_here"
    }
    ```
- **Notes**:
  - Use `role_id: 2` to register as a Company.
  - Use `role_id: 3` to register as a Student.
  - Admins (`role_id: 1`) cannot register.

---

#### **Login**
- **Endpoint**: `POST /api/auth/login`
- **Description**: Authenticates a user and returns a token. Login is restricted for `role_id: 1` (Admin).
- **Request Headers**: None
- **Request Body**:
    ```json
    {
        "email": "johndoe@example.com",
        "password": "password123"
    }
    ```
- **Validation Rules**:
  - `email` and `password` are required.
  - `email` must exist in the database.
- **Response**:
    ```json
    {
        "user": {
            "id": 1,
            "name": "John Doe",
            "email": "johndoe@example.com",
            "role_id": 2
        },
        "role": "company",
        "token": "your_access_token_here"
    }
    ```
- **Error Scenarios**:
  - **401 Unauthorized**: Returned if the credentials are invalid or the user is an Admin (`role_id: 1`).
    ```json
    {
        "message": "Invalid credentials"
    }
    ```

---

#### **Logout**
- **Endpoint**: `POST /api/logout`
- **Description**: Logs out the authenticated user by revoking their tokens.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "message": "Logged out successfully"
    }
    ```
- **Error Handling**:
  - **500 Internal Server Error**: Returned if token deletion fails.
    ```json
    {
        "message": "Failed to log out",
        "error": "Detailed error message here"
    }
    ```

---

### **Notes for Developers**
- **Role-based Restrictions**:
  - Registration and login are disabled for Admins (`role_id: 1`).
  - Company users (`role_id: 2`) must provide `company_name` during registration.

- **Token Management**:
  - After login or registration, the returned token must be included in the `Authorization` header for all subsequent protected API requests.
    Example:
    ```
    Authorization: Bearer your_access_token_here
    ```

- **Validation**:
  - Detailed validation errors are returned with status `422` for invalid inputs during registration and login.

---

### 3. **Protected Routes**



---

#### **Company Routes**
- **Endpoint**: `GET /api/company`
- **Description**: Access for companys only.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "message": "Hello company"
    }
    ```

---

#### **Student Routes**
- **Endpoint**: `GET /api/student`
- **Description**: Access for students only.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "message": "Hello student"
    }
    ```

---

## **Authorization**

### **Token-Based Authentication**
After successful login or registration, include the token in the `Authorization` header for all protected routes.
Example:
```
Authorization: Bearer your_access_token_here
```

---

## **Error Responses**

### **Validation Error**
- **Status Code**: `422`
- **Response**:
    ```json
    {
        "status": "error",
        "message": "Validation failed",
        "errors": {
            "email": ["The email field is required."],
            "password": ["The password field is required."]
        }
    }
    ```

### **Unauthorized**
- **Status Code**: `401`
- **Response**:
    ```json
    {
        "status": "error",
        "message": "Unauthorized"
    }
    ```

---

## **Roles**

- **Admin**: Can access `/admin` and other admin-specific routes.
- **Company**: Can access `/company` and other company-specific routes.
- **Student**: Can access `/student` and other student-specific routes.

---

This collection provides developers with a structured guide to interact with your API endpoints effectively.
