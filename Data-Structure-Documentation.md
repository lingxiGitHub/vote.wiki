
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

### Options Table

```json
{
  "OptionID_1": {
    "QuestionID": "QuestionID_1",
    "OptionText": "cat",
    "VotesCount": 6,
    "UserVotes": [
      "UserID_3",   // UserID_3 voted for this option
      "UserID_4",   // UserID_4 voted for this option
      "UserID_5",   // UserID_5 voted for this option
      "UserID_6",   // UserID_6 voted for this option
      "UserID_7",   // UserID_7 voted for this option
      "UserID_8"    // UserID_8 voted for this option
    ],
    // Other option fields...
  },
  "OptionID_2": {
    "QuestionID": "QuestionID_1",
    "OptionText": "dog",
    "VotesCount": 5,
    "UserVotes": [
      "UserID_9",   // UserID_9 voted for this option
      "UserID_10",  // UserID_10 voted for this option
      "UserID_11",  // UserID_11 voted for this option
      "UserID_12",  // UserID_12 voted for this option
      "UserID_13"   // UserID_13 voted for this option
    ],
    // Other option fields...
  },
  "OptionID_3": {
    "QuestionID": "QuestionID_2",
    "OptionText": "steak",
    "VotesCount": 8,
    "UserVotes": [
      "UserID_3",   // UserID_3 voted for this option
      "UserID_4",   // UserID_4 voted for this option
      "UserID_6",   // UserID_6 voted for this option
      "UserID_7",   // UserID_7 voted for this option
      "UserID_8",   // UserID_8 voted for this option
      "UserID_9",   // UserID_9 voted for this option
      "UserID_10",  // UserID_10 voted for this option
      "UserID_12"   // UserID_12 voted for this option
    ],
    // Other option fields...
  },
  "OptionID_4": {
    "QuestionID": "QuestionID_2",
    "OptionText": "vegetables",
    "VotesCount": 12,
    "UserVotes": [
      "UserID_3",   // UserID_3 voted for this option
      "UserID_5",   // UserID_5 voted for this option
      "UserID_6",   // UserID_6 voted for this option
      "UserID_7",   // UserID_7 voted for this option
      "UserID_8",   // UserID_8 voted for this option
      "UserID_9",   // UserID_9 voted for this option
      "UserID_10",  // UserID_10 voted for this option
      "UserID_11",  // UserID_11 voted for this option
      "UserID_12",  // UserID_12 voted for this option
      "UserID_13"   // UserID_13 voted for this option
    ],
    // Other option fields...
  },
  // More option data...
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

