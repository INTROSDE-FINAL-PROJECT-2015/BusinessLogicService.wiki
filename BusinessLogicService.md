Base URI https://evening-caverns-23148.herokuapp.com/sdelab/get/

### REST endpoints:

**POST /person/{idPerson}/measure**

Checks if the goal is met or not, in affirmative case it will 
return a song else it will return a motivational quote

Request body:

```json
    {
      "measureValue": "14",
      "dateRegistered": 866073600000,
      "measureDefinition": {
        "idMeasureDefinition": 4,
        "measureType": "pressureMax",
        "measureValueType": "integer"
      }
    }
```

Response Body:

```json
{
  "reached": "T",
  "author": "Steven Wilson - Collecting Space",
  "content": "https://soundcloud.com/steven-wilson/13-collecting-space"
}
```


**POST person/1/dailygoals**

Computes the Max score and the score reached stores and returns the values. 

Request body:

```json
[
  {
    "idGoal": 1,
    "idPerson": 1,
    "value": "T",
    "question": "Did You Walk at least 30 min?"
  },
  {
    "idGoal": 2,
    "idPerson": 1,
    "value": "T",
    "question": "Did You eat vegetables today?"
  },
  {
    "idGoal": 3,
    "idPerson": 1,
    "value": "F",
    "question": "Did You all daily exercises?"
  }
]
```

Response Body:

```json
{
  "total": "300",
  "reached": "200"
}
```
