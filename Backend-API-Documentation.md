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

Returns all questions that have been posted.

* **Require Authentication**: false  
* **Require Authorization**: false  

#### **Request**  
  - **Method**: `GET`  
  - **Route path**: `/api/questions/`  
  - **Body**: None  

#### **Successful Response**

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

```json
{
  "questions": [
    {
      "id": 1,
      "questionText": "lorem ipsum...",
      "createdBy": 1,
      "createdAt": "2025-02-17T18:00:11.206364Z",
      "updatedAt": "2025-02-17T21:00:12.206364Z",
      "owner": {
        "firstName": "Demo",
        "lastName": "User",
        "email": "demo@aa.io"
      },
      "tags": {
         "id": 1,
         "tagName": "Tag",
         "userId": 1
       }
    },
    {
      "id": 2,
      "questionText": "lorem ipsum...",
      "createdBy": 5,
      "createdAt": "2025-02-17T16:00:11.206364Z",
      "updatedAt": "2025-02-17T21:00:12.206364Z",
      "owner": {
        "firstName": "Hello",
        "lastName": "User",
        "email": "demo@aa.io"
      }
   "tags": {
         "id": 2,
         "tagName": "Tag2",
         "userId": 5
       }
    }
  ]
}
```

* Error Response: Validation Errors
* Status Code: 400


### Create a Question

Create a new question for a logged-in user.

* Require Authentication: true
* Require Authorization: true
* Request:
  * Method: POST
  * Route path: `/api/questions/`
  * Headers: `Content-Type: application/json` 
  * Body: 

   ```json
     {
       "questionText": "Lorem ipsum..."
     }
   ```

----

#### Successful Response
* Status code: 201
* Headers: `Content-Type: application/json` 
* Body:

```json
{
  "id": 1,
  "questionText": "Lorem ipsum...",
  "createdBy": 1,
  "createdAt: "2025-02-17 11:00:11.206364",
  "owner": {
     "firstName": "Demo",
     "lastName": "User",
     "email": "demo@aa.io"
     }
}
```

* Error Response: Validation Error
* Status code: 400

* Headers: `Content-Type: application/json`

* Body:

```json
{
  "message": "No question provided"
}
```

* Error Response: Validation Error
* Status code: 400

* Headers: `Content-Type: application/json`

* Body:

```json
{
  "message": "Please provide a question with at least 25 characters"
}
```

### Delete a Question
* Deletes a specific question created by the current user.

* Require Authentication: true
* Require Authentication: true
* Request:
  * Method: DELETE
  * Route Path: `api/questions/:id`
  * Body: None

#### Successful Response

* Status Code: 200
* Headers: `Content-Type: application/json`
* Body:

```json
{
"message": "Question successfully deleted"
}
```

#### Error Response: Validation Error (Question Not Found)
* Status code: 404
* Body:
```json
{
"message": "Question could not be found"
}
```

---

### Update a Question
* Update a question that has already been posted
* Require Authentication: true
* Require Authentication: true
* Request:
  * Method: UPDATE
  * Route Path: `api/questions/:id`
  * Body:

```json
{
"questionText": "Loremipsum..."
}
```

#### Successful Response

* Status Code: 201
* Headers: content-type: application/json
* Body:

```json
{
  "id": 1,
  "questionText": "Loremipsum...",
  "createdBy": 1,
  "createdAt: "2025-02-17 09:00:11.206364",
  "updatedAt": "2025-02-17 23:00:11.206364",
  "owner": {
     "firstName": "Demo",
     "lastName": "User",
     "email": "demo@aa.io"
     }
}
```

#### Error Response: Validation Error (Question Not Found)
* Status code: 404
* Body:
```json
{
"message": "Question could not be found"
}
```


---

## Comment Routes

### Get All Comments

Returns all comments that have been posted by a specific user.

* **Require Authentication**: true  
* **Require Authorization**: true  

#### Request
  * Method: `GET`  
  * Route path**: `/api/comments/`  
  * Body: None  

#### Successful Response

* Status Code: `200`  
* Headers: `Content-Type: application/json`  
  * Body:  

```json
{
  "comments": [
    {
      "id": 1,
      "commentText": "lorem ipsum...",
      "createdAt": "2025-02-17T08:00:11.206364Z",
      "updatedAt": "2025-02-17T22:00:11.206364Z",
      "commentOwner": {
        "firstName": "Ricky",
        "lastName": "Bobbie",
        "email": "rb@aa.io"
      },
      "questionOwner": {
          "firstName": "Demo",
          "lastName": "User",
          "email": "demo@aa.io"
    },
    {
      "id": 2,
      "questionText": "lorem ipsum...",
      "createdAt": "2025-02-17T06:00:11.206364Z",
      "updatedAt": "2025-02-17T23:00:11.206364Z",
      "commentOwner": {
        "firstName": "Jules",
        "lastName": "Smith",
        "email": "js@aa.io"
      },
     "questionOwner": {
          "firstName": "Demo",
          "lastName": "User",
          "email": "demo@aa.io"
    },
    }
  ]
}
```

#### Error Responses

* Comments Not Found
* Status Code: 404

```json
{
     "message": "User does has not made any comments."
}
```

### Create Comments

Create a new comment.

* Require Authentication: true
* Require Authorization: true
* Request:
  * Method: POST
  * Route path: `/api/comments/:id`
  * Headers: `Content-Type: application/json` 
  * Body: 

   ```json
     {
       "commentText": "Lorem ipsum..."
     }
   ```

----

#### Successful Response
* Status code: 201
* Headers: `Content-Type: application/json` 
* Body:

```json
{
  "comments":
      "id": 1,
      "commentText": "lorem ipsum...",
      "createdAt": "2025-02-17T04:00:11.206364Z",
      "updatedAt": "2025-02-17T23:00:11.206364Z",
      "commentOwner": {
        "firstName": "Ricky",
        "lastName": "Bobbie",
        "email": "rb@aa.io"
      },
      "questionOwner": {
          "firstName": "Demo",
          "lastName": "User",
          "email": "demo@aa.io"
      }
}
```

* Error Response: Validation Error
* Status code: 400

* Headers: `Content-Type: application/json`

* Body:

```json
{
  "message": "No comment provided"
}
```

* Error Response: Validation Error
* Status code: 400

* Headers: `Content-Type: application/json`

* Body:

```json
{
  "message": "Please provide a comment with at least 25 characters"
}
```

### Delete a Comment
* Deletes a specific comment created by the current user.

* Require Authentication: true
* Require Authentication: true
* Request:
  * Method: DELETE
  * Route Path: `api/comments/:id`
  * Body: None

#### Successful Response

* Status Code: 200
* Headers: `Content-Type: application/json`
* Body:

```json
{
"message": "Comment successfully deleted"
}
```

#### Error Response: Validation Error (Question Not Found)
* Status code: 404
* Body:
```json
{
"message": "Question could not be found"
}
```

---

### Update a Comment
* Update a comment that has already been posted
* Require Authentication: true
* Require Authentication: true
* Request:
  * Method: UPDATE
  * Route Path: `api/comments/:id`
  * Body:

```json
{
"commentText": "Lorem ipsum!"
}
```

#### Successful Response

* Status Code: 201
* Headers: content-type: application/json
* Body:

```json
{
  "id": 1,
  "commentText": "Lorem ipsum!",
  "createdBy": 1,
  "createdAt: "2025-02-17 21:00:11.206364",
  "updatedAt": "2025-02-17 23:00:11.206364",
  "commentOwner": {
        "firstName": "Ricky",
        "lastName": "Bobbie",
        "email": "rb@aa.io"
      },
      "questionOwner": {
          "firstName": "Demo",
          "lastName": "User",
          "email": "demo@aa.io"
      }
}
```

#### Error Response: Validation Error (Comment Not Found)
* Status code: 404
* Body:
```json
{
"message": "Comment could not be found"
}
```


## Saved Question Routes

### Get All Saved Questions

Returns all questions that have been posted.

* **Require Authentication**: true  
* **Require Authorization**: true

#### **Request**  
  - **Method**: `GET`  
  - **Route path**: `/api/saved-questions/`  
  - **Body**: None  

#### **Successful Response**

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

```json
{
  "savedQuestions": [
    {
      "id": 1,
      "questionId": 10,
      "userId": 3,
      "createdAt": "2025-02-17T18:00:11.206364Z",
      "updatedAt": "2025-02-17T21:00:12.206364Z",
    }
    }
  ]
}
```

* Error Response: Validation Errors
* Status Code: 400

### Create Saved Question

Add Saved Question.

* Require Authentication: true
* Require Authorization: true
* Request:
  * Method: POST
  * Route path: `/api/saved-questions/:id`
  * Headers: `Content-Type: application/json` 
  * Body: 

   ```json
     {
       "questionId": 12
     }
   ```

----

#### Successful Response
* Status code: 201
* Headers: `Content-Type: application/json` 
* Body:

```json
{
  "savedQuestions":
      "id": 1,
      "questionText": "lorem ipsum...",
      "createdAt": "2025-02-17T04:00:11.206364Z",
      "updatedAt": "2025-02-17T23:00:11.206364Z",
      "questionOwner": {
          "firstName": "Demo",
          "lastName": "User",
          "email": "demo@aa.io"
      }
}
```

* Error Response: Question not found
* Status code: 400

* Headers: `Content-Type: application/json`

* Body:

```json
{
  "message": "Unable to locate question"
}
```

### Delete a Saved Question
* Deletes a saved question added by the current user.

* Require Authentication: true
* Require Authentication: true
* Request:
  * Method: DELETE
  * Route Path: `api/saved-questions/:id`
  * Body: None

#### Successful Response

* Status Code: 200
* Headers: `Content-Type: application/json`
* Body:

```json
{
"message": "Saved question successfully deleted"
}
```

#### Error Response: Validation Error (Question Not Found)
* Status code: 404
* Body:
```json
{
"message": "Saved question could not be found"
}
```

## Tag Routes

### Get Tags for a Question

Returns all tags of a specific question.

* **Require Authentication**: false  
* **Require Authorization**: false

#### **Request**  
  - **Method**: `GET`  
  - **Route path**: `/api/questions/:id/tags`  
  - **Body**: None  

#### **Successful Response**

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

```json
{
  "tags": [
    {
      "id": 1,
      "tagName": "Tag",
      "createdBy": 3
      "createdAt": "2025-02-17T18:00:11.206364Z",
      "updatedAt": "2025-02-17T21:00:12.206364Z",
    }
    }
  ]
}
```

* Error Response: Validation Errors
* Status Code: 400

### Create Tag

Add Saved Question.

* Require Authentication: true
* Require Authorization: true
* Request:
  * Method: POST
  * Route path: `/api/tags/:id`
  * Headers: `Content-Type: application/json` 
  * Body: 

   ```json
     {
       "questionId": 9
     }
   ```

----

#### Successful Response
* Status code: 201
* Headers: `Content-Type: application/json` 
* Body:

```json
{
  "Tags":
      "id": 1,
      "tagName": "lorem ipsum",
      createdBy: 3,
      "createdAt": "2025-02-17T04:00:11.206364Z",
      "updatedAt": "2025-02-17T23:00:11.206364Z",
      "question": {
          "id": 5,
          "questionText": "Lorem ipsum...",
          "createdBy": 3
      }
}
```

* Error Response: Question not found
* Status code: 400

* Headers: `Content-Type: application/json`

* Body:

```json
{
  "message": "Unable to locate question"
}
```

### Delete a Tag Associated with A Question
* Deletes a tag that belongs to current user.

* Require Authentication: true
* Require Authentication: true
* Request:
  * Method: DELETE
  * Route Path: `api/tags/:id`
  * Body: None

#### Successful Response

* Status Code: 200
* Headers: `Content-Type: application/json`
* Body:

```json
{
"message": "Question tag successfully removed"
}
```

#### Error Response: Validation Error (Question Not Found)
* Status code: 404
* Body:
```json
{
"message": "Question could not be found"
}
```