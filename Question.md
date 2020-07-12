# [GET] /questions
for get all questions

## Example response
```json
[
  {
    "id": 1,
    "name": "If you have 20 harems, what place that you must go?",
    "type": "objective",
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
    "type": "subjective",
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



## Request Body Example 
for create a choice question

Content-type: "application/json"
Request Body
| attribute  | type                      | description                            |
|------------|---------------------------|----------------------------------------|
| name       | String                    | question text                          |
| type       | "objective", "subjective" | subjective ข้อเขียน, objective ข้อช้อยส์    |
| choices    | [Choice]                  | รายการของตัวเลือก (สำหรับ objective type) |
| categories | [Category]              | รายการของประเภทคำถาม                   |

```json
{
  "name": "If you have 20 harems, what place that you must go?",
  "type": "objective",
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
    "history"
  ]
}
```
for create a text question
```json
{
    "type": "text",
    "questionText": "1 + 1 = ?"
}
```

## Request Body Example 
for creating a choice question
```json
{
    "id": "5f03164100657756d47d0885",
    "type": "choice",
    "questionText": "1 + 1 = ?",
    "choices": [
        "1",
        "2",
        "3"
    ],
    "correctChoicePositions": [
        1
    ]
}
```

for creating a text question
```json
{
    "id": "5f03163c00657756d47d0884",
    "type": "text",
    "questionText": "1 + 1 = ?"
}
```