# [GET] /questions
for get all questions

## example response
```json
[
    {
        "id": "5f03163c00657756d47d0884",
        "type": "text",
        "questionText": "1 + 1 = ?"
    },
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
]
```

___
# [POST] /question
for creating a question

## example request 
for create a choice question
```json
{
    "type": "choice",
    "questionText": "1 + 1 = ?",
    "choices": ["1", "2", "3"],
    "correctChoicePositions": [1] // index
}
```
for create a text question
```json
{
    "type": "text",
    "questionText": "1 + 1 = ?"
}
```

## example response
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