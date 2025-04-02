```json
{
   "users": {
      "1": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe",
        "created_at": "2025-01-23T12:00:00",
        "updated_at": "2025-01-23T12:00:00",
        "friends" : [ "username1", "username2" ]
      },
      "2": {
        "id": 2,
        "first_name": "Jane",
        "last_name": "Smith",
        "email": "jane.smith@example.com",
        "username": "janesmith",
        "created_at": "2025-01-23T12:10:00",
        "updated_at": "2025-01-23T12:00:00",
        "friends" : [ "username1", "username2" ]
        },
      },
   "questions": {
      "1": {
          "id": 1,
          "questionText": "Lorem ipsum...",
          "createdBy": 1,
          "created_at": "2025-02-23T12:10:00",
          "updated_at": "2025-02-24T12:00:00"
          },
      "2": {
          "id": 2,
          "questionText": "Lorem ipsum...",
          "createdBy": 4,
          "created_at": "2025-01-23T12:10:00",
          "updated_at": "2025-01-24T12:00:00"
          }
       }
     "comments": {
        "1": {
             "id": 1,
             "questionId": 1,
             "commentText": "Answer to question",
             "created_at": "2022-01-23T12:10:00",
             "updated_at": "2022-01-24T12:00:00"
            }
       }
    "savedQuestions": {
        "1": {
             "id": 1,
             "questionId": 11,
             "userId": 2,
             "created_at": "2022-01-23T12:10:00",
             "updated_at": "2022-01-24T12:00:00"
         },
         "2": {
             "id": 2,
             "questionId": 4,
             "userId": 1,
             "created_at": "2022-01-23T12:10:00",
             "updated_at": "2022-01-24T12:00:00"
         }
    "tags": {
         "1": {
             "id": 1,
             "tagName": "Tag",
             "created_at": "2022-01-23T12:10:00",
             "updated_at": "2022-01-24T12:00:00"
          }
       }
    }
}
```