## Transit Fares Collected Alongside the 2023-24 Survey
The following represents a snapshot of Oregon's MPO transit fare detail that should be used along-side estimation (recorded 6-6-2024, so these are in 2024 dollars):

### Fare - Single Ride
|                 | LTD    | Cherriots | TriMet | RVTD   | Grants Pass |
|-----------------|--------|-----------|--------|--------|--------|
| Adult           | $1.75  | $1.60     | $2.80  | $2.00  | $1.00 |
| Youth           | $0.85  | $0.00     | $1.40  | $1.00  | $0.50 |
| Older Adult     | $0.00  | $0.80     | $1.40  | $1.00  | $0.50 |
| Student         | $0.00  |    N/A    |   N/A  |   N/A  | N/A |
| Children        | $0.00  | $0.00     | $0.00  |   N/A  | $0.00 |
| w/ Disabilities | $0.85  | $0.80     | $1.40  | $1.00  | $0.50 |

### Fare - Daily
|                 | LTD    | Cherriots | TriMet | RVTD   | Grants Pass |
|-----------------|--------|-----------|--------|--------|--------|
| Adult           | $3.50  | $3.25     | $5.60  | $6.00  | $3.00 |
| Youth           | $1.75  | $0.00     | $2.80  | $6.00  | $1.50 |
| Older Adult     | $0.00  | $0.80     | $2.80  | $6.00  | $1.50 |
| Student         | $0.00  |    N/A    |   N/A  |   N/A  | N/A |
| Children        | $0.00  | $0.00     | $0.00  |   N/A  | $0.00 |
| w/ Disabilities | $1.75  | $0.80     | $2.80  | $6.00  | $1.50 |

### Age Definition
|                 | LTD   | Cherriots | TriMet | RVTD  | Grants Pass |
|-----------------|-------|-----------|--------|-------|--------|
| Adult           | 19-64 | 19-59     | 18-64  | 18-61 |17-61 |
| Youth           | =< 18 | 0-18      | 7-17   | 10-17 | 6-16 |
| Older Adult     | >=65  | >= 60     | >= 65  | >=62  | >=62 |
| Student         | K-12  |           |        |       |      |  
| Children        | 0-5   |           | <=6    | <=9   | 0-5 |

### Additional Details
  * At the time of the survey, Corvallis, Albany, and Bend operated transit freely.  This might be just for residence or with ID, but I don't think we will worry about that complexity for the model development / estimation
  * Grants Pass has a commuter line between Grants Pass and Medford (Route 100), the fare structure for that line follows RVTD charging as opposed to Grants Pass (Josephine County).  So if possible, that commuter line (Route 100) should be coded as RVTD, under their fare structure.
  * Grants Pass also has a half priced discount for Medicare card and Veterans.
  * Most had eFare support. LTD, Cherriots, RVTD, and Bend had "Umo" - Stored value card and app.  TriMet had Hop - Stored value, also allows tap by credit/debit card and phone.