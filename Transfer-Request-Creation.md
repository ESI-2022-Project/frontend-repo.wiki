# Transfer Request Creation
- After course completion, the student wants to create a transfer request to get credits

## Get Request
- API URL: ```api/v1/course/transfer/{id}```

#### `Request` body
```json
{
   "courseId": 1,
}
```

#### `Response` body

```json
{
   "subjectList":{
       "subject":{
           "subjected": "123",
           "subjectName": "SubjectName",
        },
       "subject":{
           "subjectId": "123",
           "subjectName": "SubjectName",
        },
       "subject":{
           "subjectId": "123",
           "subjectName": "SubjectName",
        },
       "subject":{
           "subjectId": "123",
           "subjectName": "SubjectName",
        },
   }
}
```
- Note #1: This is just dummy data
- Note #2: SubjectList can hold a different number of subjects
- Note #3: data types: string