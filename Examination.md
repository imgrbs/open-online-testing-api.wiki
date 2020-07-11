# Create Exam
## Request Body Example
**POST** `/exam`

```json
{
  "name": "ข้อสอบเพิ่มความรู้ชุดที่ 1",
  "questionsId": [
    1,
    2
  ],
  "categories": [
    "math",
    "history"
  ]
}
```

# Get All Exam
## Response Body Example
**GET** `/exams`

```json
{
  "exams": [
    {
      "id": 1,
      "name": "ข้อสอบเพิ่มความรู้ ชุดที่ 1",
      "questions": [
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
      ],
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
}
```

