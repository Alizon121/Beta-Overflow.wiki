# Beta Overflow Backend API Documentation

## USER AUTHENTICATION/AUTHORIZATION
### All endpoints that require authentication
All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401

  * Headers: Content-Type: application/json

  * Body:
```json
{
  "message": "Authentication required"
}
```

### All endpoints that require proper authorization
All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403

  * Headers: Content-Type: application/json
  * Body:

```json
{
  "message": "Forbidden"
}
```

---

## USER ROUTES

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: `/api/session/current`
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: `/api/session/login`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.doe@example.com",
      "password": "securepassword"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: `/api/session/signup`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "username": "johndoe",
      "password": "securepassword"
      "confirmPassword": "securepassword"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```

* Error Response: User already exists with the specified email or username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists"
      }
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
        "password": "Password greater than four characters is required"
        "confirmPassword": "Passwords must match"
      }
    }
    ```
---


## Question Routes

### Get All Questions

Returns all questions that have been posted

* **Require Authentication**: false
* **Require Authorization**: false

* **Request**  
  - **Method**: GET  
  - **Route path**: `/api/questions/`
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**: 

```json

{
"Questions: [
     {
       id: 1,
       questionText: "lorem ipsum...",
       createdBy: 1,
       createdAt: 2025-02-17 21:00:11.206364
       updatedAt: 2025-02-17 21:00:11.206364
       owner: {
           firstName: "Demo",
           lastName:  "User",
           email: "demo@aa.io"
     },
     {
       id: 2,
       questionText: "lorem ipsum...",
       created_by: 5,
       createdAt: 2025-02-17 21:00:11.206364,
       updatedAt: 2025-02-17 21:00:11.206364,
       owner: {
           firstName: "Hello",
           lastName:  "User",
           email: "demo@aa.io"
     },
     }
    ]
}
```

### Create a Question

Creates a new question

**Require Authentication**: true  
**Require Proper Authorization**: Only logged-in users can create expenses.  
**Request**  
**Method**: `POST`  
  **Route path**: `/api/expenses`  
  **Headers**: `Content-Type: application/json`  
  **Body**: 

```json
    {
      "question_text": "Lorem ipsum..."
    }
    ```

#### Successful Response

**Status Code**: `201`  
**Headers**:`Content-Type: application/json`  
**Body**:

```json

  {
    id: 1,
    commentText: "Lorem ipsum..."
    createdBy: 1,
    createdAt: 2025-02-17 21:00:11.206364
    owner: {
      firstName: "Demo",
       lastName: "User",
        email: "demo@aa.io
       }
  }
```


### Error Response: Question text not provided
***Status Code***: 400

*** Headers:Content-Type: application/json
*** Body:

```json

{
    message: "No question provided"
}
```

*** Error Response: Validation Errors
*** Status Code: 400

