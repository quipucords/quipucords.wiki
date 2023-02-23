
# Quipucords Report Caching

Quipucord Caching Performance analysis was done with three data set sizes, 10K, 100K, and 200K systems.

_Note:_ 
These performance numbers were obtained on an M1 Macbook Pro, your mileage may vary.

Deployment Reports:  `GET /api/v1/reports/#/deployments/?mask=False`

Format: `csv`

| Number of Systems | Query # | Response time | Caching disabled |
| ----- | :-----: | -----: | -----: |
| 10K  | 1st | 1.145 s | 0.8 s  |
|      | 2nd | 0.569 s | 0.8 s  |
|      | 3rd | 0.579 s | 0.8 s  |
| 100K | 1st | 9.855 s   | 9 s    |
|      | 2nd | 5.326 s   | 9 s    |
|      | 3rd | 5.160 s   | 9 s    |
| 200K | 1st | 20.427 s  | 16 s   |
|      | 2nd | 10.262 s  | 16 s   |
|      | 3rd | 10.191 s  | 16 s   |

Format: `json`

| Number of Systems | Query # | Response time |
| ----- | :-----: | -----: |
| 10K  | 1st | 0.345 s |
|      | 2nd | 0.265 s |
|      | 3rd | 0.264 s |
| 100K | 1st | 2.186 s | 
|      | 2nd | 2.396 s |
|      | 3rd | 2.424 s |
| 200K | 1st | 4.747 s |
|      | 2nd | 4.833 s |
|      | 3rd | 4.968 s |

Format: `tar.gz`

| Number of Systems | Query # | Response time |
| ----- | :-----: | -----: |
| 10K  | 1st | 0.373 s |
|      | 2nd | 0.342 s |
|      | 3rd | 0.385 s |
| 100K | 1st | 2.721 s | 
|      | 2nd | 2.949 s |
|      | 3rd | 2.975 s |
| 200K | 1st | 5.524 s |
|      | 2nd | 6.099 s |
|      | 3rd | 5.886 s |

