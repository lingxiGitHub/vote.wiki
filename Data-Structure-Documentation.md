
```markdown
# Data Structure Documentation

## Example Data

### User Table

```json
{
  "UserID_1": {
    "Username": "user1",
    "Email": "user1@example.com",
    "Password": "password1"
  },
  "UserID_2": {
    "Username": "user2",
    "Email": "user2@example.com",
    "Password": "password2"
  },
  "UserID_3": {
    "Username": "user3",
    "Email": "user3@example.com",
    "Password": "password3"
  },
  "UserID_4": {
    "Username": "user4",
    "Email": "user4@example.com",
    "Password": "password4"
  },
  "UserID_5": {
    "Username": "user5",
    "Email": "user5@example.com",
    "Password": "password5"
  },
  "UserID_6": {
    "Username": "user6",
    "Email": "user6@example.com",
    "Password": "password6"
  },
  "UserID_7": {
    "Username": "user7",
    "Email": "user7@example.com",
    "Password": "password7"
  },
  "UserID_8": {
    "Username": "user8",
    "Email": "user8@example.com",
    "Password": "password8"
  },
  "UserID_9": {
    "Username": "user9",
    "Email": "user9@example.com",
    "Password": "password9"
  },
  "UserID_10": {
    "Username": "user10",
    "Email": "user10@example.com",
    "Password": "password10"
  }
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
    "VotesCount": 3,
    "UserVotes": [
      "UserID_3",   // UserID_3 voted for this option
      "UserID_4",   // UserID_4 voted for this option
      "UserID_5"    // UserID_5 voted for this option
    ]
  },
  "OptionID_2": {
    "QuestionID": "QuestionID_1",
    "OptionText": "dog",
    "VotesCount": 2,
    "UserVotes": [
      "UserID_9",   // UserID_9 voted for this option
      "UserID_10"   // UserID_10 voted for this option
    ]
  },
  "OptionID_3": {
    "QuestionID": "QuestionID_2",
    "OptionText": "steak",
    "VotesCount": 3,
    "UserVotes": [
      "UserID_6",   // UserID_6 voted for this option
      "UserID_7",   // UserID_7 voted for this option
      "UserID_8"    // UserID_8 voted for this option
    ]
  },
  "OptionID_4": {
    "QuestionID": "QuestionID_2",
    "OptionText": "vegetables",
    "VotesCount": 2,
    "UserVotes": [
      "UserID_3",   // UserID_3 voted for this option
      "UserID_5"    // UserID_5 voted for this option
    ]
  },
  "OptionID_5": {
    "QuestionID": "QuestionID_2",
    "OptionText": "pizza",
    "VotesCount": 0,
    "UserVotes": []
  },
  "OptionID_6": {
    "QuestionID": "QuestionID_2",
    "OptionText": "sushi",
    "VotesCount": 0,
    "UserVotes": []
  }
  // Add more options as needed...
}


```

### Comment Table

```json
{
  "CommentID_1": {
    "PostID": "PostID_1",
    "UserID": "UserID_5",
    "Content": "I think a cat would be a great choice...",
    "Timestamp": "2023-09-09T12:45:00Z"
  },
  "CommentID_2": {
    "PostID": "PostID_1",
    "UserID": "UserID_6",
    "Content": "Dogs are loyal companions...",
    "Timestamp": "2023-09-09T13:00:00Z"
  },
  "CommentID_3": {
    "PostID": "PostID_2",
    "UserID": "UserID_7",
    "Content": "I prefer pizza for dinner!",
    "Timestamp": "2023-09-10T14:30:00Z"
  },
  "CommentID_4": {
    "PostID": "PostID_2",
    "UserID": "UserID_8",
    "Content": "Sushi is a great choice too!",
    "Timestamp": "2023-09-10T15:15:00Z"
  }
  // More comment data...
}

```

