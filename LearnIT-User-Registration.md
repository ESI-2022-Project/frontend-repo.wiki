# LearnIT User Registration
- A student creates an account in the LearnIT system.
## POST Request
- API URL: ```api/v1/```

#### `Request` body

```json
{
  "email": "user@ut.ee",
  "password": "password"

}
```

#### 200: `Response` body

```json
{
  "studentId": "11112222"
}
```
#### 404: `Response` body

```json
{
 "error": "user not found"
}
```
- Note #1: This is just dummy data
- Note #2: data types: string