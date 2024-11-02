Welcome to the learning-management-system wiki!

# API Contract for Course Creation

## Endpoint: Create New Course

### Method: POST
### URL: `/api/v1/courses`

### Description
This endpoint is used to create a new course with basic information, including title, subtitle, category, topic, language, level, and duration.

### Request Headers

| Key           | Value             | Description              |
|---------------|-------------------|--------------------------|
| Content-Type  | application/json  | Specifies the request content type as JSON |

### Request Body

| Parameter             | Type       | Required | Description                                    |
|-----------------------|------------|----------|------------------------------------------------|
| `title`               | `string`   | Yes      | The title of the course (max length: 80 chars).|
| `subtitle`            | `string`   | No       | A brief subtitle for the course (max length: 120 chars).|
| `course_category`     | `string`   | Yes      | The category of the course (e.g., "Development").|
| `course_sub_category` | `string`   | No       | A sub-category of the course (e.g., "Web Development").|
| `course_topic`        | `string`   | No       | The main topic taught in the course.           |
| `course_language`     | `string`   | Yes      | The primary language of the course content.    |
| `subtitle_language`   | `string`   | No       | An optional language for subtitles.            |
| `course_level`        | `string`   | Yes      | The level of the course (e.g., "Beginner", "Intermediate", "Advanced").|
| `duration`            | `integer`  | Yes      | The duration of the course.                    |
| `duration_unit`       | `string`   | Yes      | The unit of the duration (e.g., "Day", "Week").|

#### Example Request Body

```json
{
  "title": "Introduction to JavaScript",
  "subtitle": "Learn the basics of JavaScript programming",
  "course_category": "Development",
  "course_sub_category": "Web Development",
  "course_topic": "JavaScript Programming",
  "course_language": "English",
  "subtitle_language": "Spanish",
  "course_level": "Beginner",
  "duration": 30,
  "duration_unit": "Day"
}
```

### Example Response Body
```json
{
  "success": true,
  "message": "Course created successfully",
  "data": {
    "course_id": "12345",
    "title": "Introduction to JavaScript",
    "subtitle": "Learn the basics of JavaScript programming",
    "course_category": "Development",
    "course_sub_category": "Web Development",
    "course_topic": "JavaScript Programming",
    "course_language": "English",
    "subtitle_language": "Spanish",
    "course_level": "Beginner",
    "duration": 30,
    "duration_unit": "Day"
  }
}
```