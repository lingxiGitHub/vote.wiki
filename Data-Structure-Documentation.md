
```markdown
# Data Structure Documentation

## Example Data

### User Table

```json
{
  "userId1": {
    "username": "user1",
    "email": "user1@example.com",
    "password": "password1"
  },
  "userId2": {
    "username": "user2",
    "email": "user2@example.com",
    "password": "password2"
  },
  "userId3": {
    "username": "user3",
    "email": "user3@example.com",
    "password": "password3"
  },
  "userId4": {
    "username": "user4",
    "email": "user4@example.com",
    "password": "password4"
  },
  "userId5": {
    "username": "user5",
    "email": "user5@example.com",
    "password": "password5"
  },
  "userId6": {
    "username": "user6",
    "email": "user6@example.com",
    "password": "password6"
  },
  "userId7": {
    "username": "user7",
    "email": "user7@example.com",
    "password": "password7"
  },
  "userId8": {
    "username": "user8",
    "email": "user8@example.com",
    "password": "password8"
  },
  "userId9": {
    "username": "user9",
    "email": "user9@example.com",
    "password": "password9"
  },
  "userId10": {
    "username": "user10",
    "email": "user10@example.com",
    "password": "password10"
  }
}


```

### Post Table

```json
{
  "postId1": {
    "userId": "UserID_1",
    "title": "Should I adopt a cat or a dog?",
    "content": "I'm torn between adopting a cat or a dog as my new pet.",
    "timestamp": "2023-09-09T12:00:00Z"
    // ...
  },
  "postId2": {
    "userId": "UserID_2",
    "title": "Should I cook steak or vegetables for dinner?",
    "content": "I'm trying to decide what to make for dinner tonight...",
    "timestamp": "2023-09-09T13:00:00Z"
    // ...
  }
  // More post data...
}

```

### Options Table

```json
{
  "optionId1": {
    "questionId": "QuestionID_1",
    "optionText": "cat",
    "votesCount": 3,
    "userVotes": [
      "UserID_3",   // UserID_3 voted for this option
      "UserID_4",   // UserID_4 voted for this option
      "UserID_5"    // UserID_5 voted for this option
    ]
  },
  "optionId2": {
    "questionId": "QuestionID_1",
    "optionText": "dog",
    "votesCount": 2,
    "userVotes": [
      "UserID_9",   // UserID_9 voted for this option
      "UserID_10"   // UserID_10 voted for this option
    ]
  },
  "optionId3": {
    "questionId": "QuestionID_2",
    "optionText": "steak",
    "votesCount": 3,
    "userVotes": [
      "UserID_6",   // UserID_6 voted for this option
      "UserID_7",   // UserID_7 voted for this option
      "UserID_8"    // UserID_8 voted for this option
    ]
  },
  "optionId4": {
    "questionId": "QuestionID_2",
    "optionText": "vegetables",
    "votesCount": 2,
    "userVotes": [
      "UserID_3",   // UserID_3 voted for this option
      "UserID_5"    // UserID_5 voted for this option
    ]
  },
  "optionId5": {
    "questionId": "QuestionID_2",
    "optionText": "pizza",
    "votesCount": 0,
    "userVotes": []
  },
  "optionId6": {
    "questionId": "QuestionID_2",
    "optionText": "sushi",
    "votesCount": 0,
    "userVotes": []
  }
  // Add more options as needed...
}



```

### Comment Table

```json
{
  "commentId1": {
    "postId": "PostID_1",
    "userId": "UserID_5",
    "content": "I think a cat would be a great choice...",
    "timestamp": "2023-09-09T12:45:00Z"
  },
  "commentId2": {
    "postId": "PostID_1",
    "userId": "UserID_6",
    "content": "Dogs are loyal companions...",
    "timestamp": "2023-09-09T13:00:00Z"
  },
  "commentId3": {
    "postId": "PostID_2",
    "userId": "UserID_7",
    "content": "I prefer pizza for dinner!",
    "timestamp": "2023-09-10T14:30:00Z"
  },
  "commentId4": {
    "postId": "PostID_2",
    "userId": "UserID_8",
    "content": "Sushi is a great choice too!",
    "timestamp": "2023-09-10T15:15:00Z"
  }
  // More comment data...
}


```

