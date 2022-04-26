# Get all courses from the platform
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

# Get all courses by filtering from the platform
## Get Request
- API URL: 'api/v1/learnit/coursesBy/?type=COMPLETED'

#### 200 `Response` body

```json
{
  "courses": [
    {
      "id": "1",
      "name": "Machine Learning",
      "syllabus": "Pandas; Spark; Data analyse",
      "status":"COMPLETED"
    },
    {
      "id": "2",
      "name": "Machine Learning",
      "syllabus": "Pandas; Spark; Data analyse",
      "status":"COMPLETED"
    }
  ]
}
```

- Note #1: This is just dummy data
- Note #2: data types: string