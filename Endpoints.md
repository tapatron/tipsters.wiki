prefix: /api/tipsters

GET /countries?limit=3
Response: 
````
[
    {
        "id": "2729668e-c0b3-4478-bfdc-f2200ea0ad1e",
        "name": "England",
        "competitions": [
            {
                "id": "63802730-436a-4a45-b91a-67e688888888",
                "name": "Premier League",
                "priority": 1
            },
            {
                "id": "63802730-436a-4a45-b91a-67e652be4158",
                "name": "Championship",
                "priority": 2
            }
        ],
        "priority": 1
    },
    {
        "id": "2729668e-c0b3-4478-bfdc-f2200ea0ad1e",
        "name": "Spain",
        "competitions": [
            {
                "id": "63802730-436a-4a45-b91a-67e652be4158",
                "name": "La Liga",
                "priority": 1
            },
            {
                "id": "63802730-436a-4a45-b91a-67e688888888",
                "name": "La Liga 2",
                "priority": 2
            }
        ],
        "priority": 2
    },
    {
        "id": "2729668e-c0b3-4478-bfdc-f2200ea0ad1e",
        "name": "Germany",
        "competitions": [
            {
                "id": "63802730-436a-4a45-b91a-67e652be4158",
                "name": "Bundesliga 1",
                "priority": 1
            },
            {
                "id": "63802730-436a-4a45-b91a-67e688888888",
                "name": "Bundesliga 2",
                "priority": 2
            }
        ],
        "priority": 3
    }
]
```

POST /matches
Body: List of competition IDs

Response: 

```
[
    {
        "id": "some uuid",
        "home": "Arsenal",
        "away": "Chelsea",
        "home_score": null,
        "away_score": null,
        "date": "2016-04-10T20:25:06.819",
        "competition_id": "some uuid",
        "odds": {
            "home": 1.7,
            "draw": 3.7,
            "away": 2.7
        }
    },
    ...
]
```

