
```markdown
# Data Structure Documentation

## Example Data

### User Table

```json
{
  "UserID_1": {
    "Username": "user1",
    "Email": "user1@example.com",
    "Password": "hashed_password_1",

    // ...
  },
  "UserID_2": {
    "Username": "user2",
    "Email": "user2@example.com",
    "Password": "hashed_password_2",
    // ...
  }
  // More user data...
}
```

### Post Table

```json
{
  "PostID_1": {
    "UserID": "UserID_1",
    "Title": "Should I adopt a cat or a dog?",
    "Content": "I'm torn between adopting a cat or a dog as my new pet.",
    "Timestamp": "2023-09-09T12:00:00Z",
    // ...
  },
  "PostID_2": {
    "UserID": "UserID_2",
    "Title": "Should I cook steak or vegetables for dinner?",
    "Content": "I'm trying to decide what to make for dinner tonight...",
    "Timestamp": "2023-09-09T13:00:00Z",
    // ...
  }
  // More post data...
}
```

### Vote Table

```json
{
  "VoteID_1": {
    "PostID": "PostID_1",
    "UserID": "UserID_3",
    "VoteType": "True",
    "Timestamp": "2023-09-09T12:15:00Z",
    // ...
  },
  "VoteID_2": {
    "PostID": "PostID_1",
    "UserID": "UserID_4",
    "VoteType": "False",
    "Timestamp": "2023-09-09T12:30:00Z",
    // ...
  }
  // More vote data...
}
```

### Comment Table

```json
{
  "CommentID_1": {
    "PostID": "PostID_1",
    "UserID": "UserID_5",
    "Content": "I think a cat would be a great choice...",
    "Timestamp": "2023-09-09T12:45:00Z",
    // ...
  },
  "CommentID_2": {
    "PostID": "PostID_1",
    "UserID": "UserID_6",
    "Content": "Dogs are loyal companions...",
    "Timestamp": "2023-09-09T13:00:00Z",
    // ...
  }
  // More comment data...
}
```

