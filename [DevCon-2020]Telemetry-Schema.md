## DevCon Event Envelope
```javascript

{
    "eid": String,
    "mid": String,
    "ets": Long,
    "did": String,
    "profileId": String, // Visitor Id
    "teacherId": String, // Optional, Teacher profile Id
    "studentId": String, // Optional, Student profile Id
    "stallId": String, //Stall unique id
    "ideaId": String, //Idea unique id
    "sid": String, // Unique id for each game session (Present only for quiz)
    "contentId": String,
    "contentType": String,
    "contentName": String,
    "edata": EDATA
}
```

### Types of events:
- **DC_REGISTER**
- **DC_VISIT**
- **DC_ATTENDANCE**
- **DC_ENGAGEMENT**
- **DC_ASSESS**
- **DC_EXIT**
- **DC_EARN**
- **DC_PROCTOR**

### EDATA

**DC_REGISTER** 
```javascript
{}
```
Sample:
```javascript
{
    "eid": "DC_REGISTER",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "profileId": "visitor-1",
    "edata": {
    }
}
```

**DC_VISIT**
```javascript
{}
```
Sample:
```javascript
{
    "eid": "DC_VISIT",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "profileId": "visitor-1",
    "stallId": "STA2",
    "ideaId": "IDE1",
    "edata": {
    }
}
```

**DC_ATTENDANCE**
```javascript
{}
```
Sample:
```javascript
{
    "eid": "DC_ATTENDANCE",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "sid": "Session20",
    "profileId": "visitor-1",
    "studentId": "student-1",
    "stallId": "STA2",
    "ideaId": "IDE1",
    "edata": {
    }
}
```

**DC_ENGAGEMENT**
```javascript
{
    "duration": Int // TimeSpent on content in seconds
}
```
Sample:
```javascript
{
    "eid": "DC_ENGAGEMENT",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "profileId": "visitor-1",
    "studentId": "student-1",
    "stallId": "STA2",
    "ideaId": "IDE1",
    "contentId": "do_53487589875983478",
    "contentType": "Content",
    "contentName": "content-1",
    "subject": "Science",
    "grade": "Class-6",
    "edata": {
        "duration": 110
    }
}
```

**DC_ASSESS**
```javascript
{
    "duration": Int, // TimeSpent to answer in seconds
    "maxScore": Int, // Max score for the assessment
    "score": Int,
    "accuracy": Long // Accuracy for RQI(Games)
}
```
Sample:
```javascript
{
    "eid": "DC_ASSESS",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "profileId": "visitor-1",
    "stallId": "STA3",
    "ideaId": "IDE1",
    "sid": "Session20",
    "contentId": "do_53487589875983478",
    "contentType": "AssessmentItem",
    "contentName": "Assessment1",
    "edata": {
        "duration": 110,
        "maxScore": 10,
        "score": 5
    }
}
```

**DC_EXIT** 
```javascript
{}
```
Sample:
```javascript
{
    "eid": "DC_EXIT",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "profileId": "visitor-1",
    "stallId": "STA3",
    "ideaId": "IDE1",
    "edata": {
    }
}
```

**DC_EARN**
```javascript
{
    "type": String, // "Visitor" if given to visitor or "Stall" if given to stall from visitors 
    "points": Int,  // points earned
    "badges": List // list of badges earned
}
```
Sample:
```javascript
{
    "eid": "DC_EARN",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "profileId": "visitor-1",
    "studentId": "student-1",
    "stallId": "STA3",
    "ideaId": "IDE1",
    "edata": {
        "type": "Visitor",
        "points": "5",
        "badges": ["badge1", "badge2"]
    }
}
```

**DC_PROCTOR**
```javascript
{
    "attention_percentage": String,
    "anon_profile_ids": List, 
    "total_frames_captured": Int 
}
```
Sample:
```javascript
{
    "eid": "DC_PROCTOR",
    "mid": "gsyhbvtfd99a6c2723d67aaa649190ba",
    "ets": 1547613077259,
    "did": "8ceeb01fd99a6c2723d67aaa649190ba",
    "profileId": "visitor-1",
    "stallId": "STA3",
    "ideaId": "IDE1",
    "edata": {
        "attention_percentage": "90%",
        "anon_profile_ids": ["visitor-1", "visitor-2"],
        "total_frames_captured": 10
    }
}
```