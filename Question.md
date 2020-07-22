# [GET] /questions
for get all questions

## Example response
```json
[
  {
    "id": 1,
    "name": "What place that you must go?",
    "type": "OBJECTIVE",
    "choices": [
      {
        "id": 1,
        "label": "Berlin",
        "isCorrectAnswer": false
      },
      {
        "id": 2,
        "label": "Leipzig",
        "isCorrectAnswer": false
      },
      {
        "id": 3,
        "label": "Munich",
        "isCorrectAnswer": true
      },
      {
        "id": 4,
        "label": "Zurich",
        "isCorrectAnswer": false
      }
    ],
    "categories": [
      {
        "label": "history",
        "backgroundColor": "#2d2a4a",
        "color": "#ffffff"
      }
    ]
  },
  {
    "id": 2,
    "name": "Why 1+1 = 10 in your opinion?",
    "type": "SUBJECTIVE",
    "categories": [
      {
        "label": "computer",
        "backgroundColor": "#2d2a4a",
        "color": "#ffffff"
      },
      {
        "label": "math",
        "backgroundColor": "#000000",
        "color": "#ffffff"
      }
    ]
  }
]
```

___
# [POST] /question
for creating a question

Content-type: "application/json"
Request Body
| attribute  | type                      | description                            |
|------------|---------------------------|----------------------------------------|
| name       | String                    | question text                          |
| type       | "OBJECTIVE", "SUBJECTIVE" | SUBJECTIVE ข้อเขียน, OBJECTIVE ข้อช้อยส์    |
| choices    | [Choice]                  | รายการของตัวเลือก (สำหรับ objective type) |
| categories | [Category]                | รายการของประเภทคำถาม                   |

## Request Body Example 
```json
{
  "name": "If you have 20 harems, what place that you must go?",
  "type": "OBJECTIVE",
  "choices": [
    {
      "label": "Berlin",
      "isCorrectAnswer": false
    },
    {
      "label": "Leipzig",
      "isCorrectAnswer": false
    },
    {
      "label": "Munich",
      "isCorrectAnswer": true
    },
    {
      "label": "Zurich",
      "isCorrectAnswer": false
    }
  ],
  "categories": [
      {
        "label": "history",
        "backgroundColor": "#2d2a4a",
        "color": "#ffffff"
      }
  ]
}
```

## Example Response Body
Content-type: application/json
Http Status: 201 (CREATED)
```json
{
  "name": "If you have 20 harems, what place that you must go?",
  "type": "OBJECTIVE",
  "choices": [
    {
      "label": "Berlin",
      "isCorrectAnswer": false
    },
    {
      "label": "Leipzig",
      "isCorrectAnswer": false
    },
    {
      "label": "Munich",
      "isCorrectAnswer": true
    },
    {
      "label": "Zurich",
      "isCorrectAnswer": false
    }
  ],
  "categories": [
      {
        "label": "history",
        "backgroundColor": "#2d2a4a",
        "color": "#ffffff"
      }
  ]
}
```