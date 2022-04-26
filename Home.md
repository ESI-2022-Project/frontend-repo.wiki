# Get all courses from the platform
- short description
## Get Request
- API URL: 'api/v1/learnit/courses'

#### 200 `Response` body

```json
{
  "courses": [
    {
      "id": "1",
      "name": "Machine Learning",
      "syllabus": "Pandas; Spark; Data analyse",
      "status":"NOT_TAKEN"
    },
    {
      "id": "2",
      "name": "Machine Learning",
      "syllabus": "Pandas; Spark; Data analyse",
      "status":"IN_PROGRESS"
    }
  ]
}
```

- Note #1: This is just dummy data
- Note #2: data types: string