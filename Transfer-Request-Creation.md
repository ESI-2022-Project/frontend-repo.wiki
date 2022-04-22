# Transfer Request Creation
- After course completion, the student wants to create a transfer request to get credits

## Get Request
- API URL: 'api/v1/course/transfer/'

#### `Request` body
```json
{
   "courseId": 1,
   "courseName": "CourseName",
}
```json

#### `Response` body

```json
{
   "subjectList":{
       "subject":{
           "subjectId": 1,
           "subjectName": "SubjectName",
        },
       "subject":{
           "subjectId": 2,
           "subjectName": "SubjectName",
        },
       "subject":{
           "subjectId": 3,
           "subjectName": "SubjectName",
        },
       "subject":{
           "subjectId": 4,
           "subjectName": "SubjectName",
        },
   }
}
```json
- Note #1: This is just dummy data
- Note #2: SubjectList can hold a different number of subjects
- Note #3: data types: int and string