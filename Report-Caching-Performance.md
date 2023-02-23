
# Quipucords Report Caching

Quipucord Caching Performance analysis was done with three data set sizes, 10K, 100K, and 200K systems.

_Note:_ 
These performance numbers were obtained on an M1 Macbook Pro, your mileage may vary.

Deployment Repors:  `GET /api/v1/reports/#/deployments/`

Format: `csv`

| Number of Systems | Query # | Response time | Caching disabled |
| ----------------- | ------- |    :-----:    |      :-----:     |
| 10K  | 1st | 0.6 s | 0.8 s  |
|      | 2nd | 0.6 s | 0.8 s  |
|      | 3rd | 0.6 s | 0.8 s  |
| 100K | 1st | 9 s   | 9 s    |
|      | 2nd | 5 s   | 9 s    |
|      | 3rd | 5 s   | 9 s    |
| 200K | 1st | 19 s  | 16 s   |
|      | 2nd | 10 s  | 16 s   |
|      | 3rd | 9.5 s | 16 s   |

Format: `json`

| Number of Systems | Query # | Response time |
| ----------------- | ------- |    :-----:    |
| 10K  | 1st | 0.3 s |
|      | 2nd | 0.3 s |
|      | 3rd | 0.3 s |
| 100K | 1st | 2 s   | 
|      | 2nd | 2 s   |
|      | 3rd | 2 s   |
| 200K | 1st | 4.3 s  |
|      | 2nd | 4.3 s  |
|      | 3rd | 4.3 s |

