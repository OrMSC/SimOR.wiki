## Summary of Development Work and Costs

This page is a living summary of the dollars and FTE put towards SimOR, and/or related efforts.  The page is sub-divided into major groupings of work:
  - Survey
  - Data Augmentation for Estimation
  - Related Prep Efforts for Estimation
  - Estimation phases and revisions
  - Calibration and validate post-Estimation
  - Documentation, Training and Communication efforts

## Travel Survey

All model development work pivots off of the significant survey collect effort.  The following table describes the major survey task efforts and costs.  The second table captures how the work was funded (the survey work effort totals approximately $6,000,000 accumulated and spent over multiple (>5) years):

|        | Work Effort                       | Final Cost                                             |
|--------|-----------------------------------|--------------------------------------------------------|
| Task 1 | Admin & Planning                  | $27,000                                                |
| Task 2 | Design, Sampling,   Questionnaire | $173,000                                               |
|        | TOTAL NTE Phases 1   & 2          | $200,000                                               |
| Task 3 | Phase 3 Survey Implementation   | $4,527,408                                             |
|        | Project Management                | $272,004                                               |
|        | Prepilot Testing                  | $298,027                                               |
|        | Pilot                             | $649,907                                               |
|        | Data Collection                   | $2,613,765                                             |
|        | Data Processing                   | $693,705                                               |
| Task 4 | Ecommerce                         | $174,932                                               |
| Task 5 | Project Mgnt                      | $92,610                                                |
| Task 6 | Equity Focus Group                | $285,579                                               |
| Task 7 | Value of Time                     | $301,083                                               |
| Task 8 | Reporting                         | $372,669                                               |
|        | Total NTE Phase 3  (Tasks 3-8)    | $5,754,331.00  |
|        | Contingency                       | $753,324                                                 |

Survey Contributions
Phase 1 and 2:
  - OMPOC - $125,000
  - ODOT - $75,000

Phase 3 (Total Phase 3 $5,754,281):
| Agency    |     Federal   STBG        | Non-Certified STBG |     Federal PL     |     State PL Match      |   Other (CRRSAA)  |    IGA Total   |
|-----------|:-----------------:|:-------------:|:---------------------:|:-----------------------:|:-----------------:|:-------------------:|
| ODOT      |                        |           |  $3,589,200.00            |  $410,800.00             |                   |  $4,000,000.00     |
| Metro     |  $390,059.00              |                    |     |     |                   |  $390,059.00    |
| MRMPO     |  $117,854.00              |                    |  $93,320.00           |  $10,680.00            |                   |  $221,854.00    |
| RVMPO     |  $157,138.00              |                    |  $99,600.00           |  $11,400.00            |                   |  $268,138.00    |
| BMPO      |  $255,095.00              |                    |                               |                         |            |  $255,095.00    |
| SKATS     |   |                    |   |     |  $211,500.00  |  $211,500.00    |
| CLMPO     |  $250,000.00              |                    |     |      |                   |  $250,000.00    |
| Corvallis |  $58,635.00             |                    |  $21,535.00           |  $2,465.00          |                   |  $82,635.00  |
| Albany    |                         |                    |  $67,298.00           |  $7,702.00          |                 |  $75,000.00  |

While this cost (investment) is significant it resulted in a top quality product with invaluable information, quickly summarized here:
| Table     | Rows                  |
|-----------|-----------------------|
| Household |     22,179 households |
| Person    |     46,169 people     |
| Vehicle   |     37,261 vehicles   |
| Day       |    178,597 days       |
| Trip      |    700,579 trips      |
| Location  | 12,755,519 points     |

## Data Augmentation for Estimation

Along side the survey, each MPO region that participates in estimation needs to complete an "Estimation Data Bundle" (EDB).  The EDB provides all the context (within an MPO model area) of the options that existed around the recorded travel behavior / decisions in the survey records.  With the Survey and the EDBs, estimation can be completed to create the behavior relationships around how various travel decisions were reached / influenced.  Just the survey (or EDBs) on their own do not provide enough data for model estimation, both are needed.  The EDBs contain the following elements (for each MPO):
  - Zonal structure (both the TAZ and MAZ level)
  - Synthetic population at the smallest zonal level (MAZ) - both a person and household table
  - Employment data for the base year at the smallest zonal level (MAZ) 
  - All other zonal level inputs that are documented in Oregon's model design (things like school enrollment, parking conditions, recreational space...)
  - Multi-modal networks that allow for complete (ABM level) skimming of all desired time periods (4 or 5) across all desired skims
  - As a final step to ensure the EDB is ready for estimation, all of these inputs need to successfully run through Oregon's ActivitySim code base and results (skims mainly) need to be reviewed and found to be representative of the survey year (2023-24).

Completing these steps looks different for each MPO.  Some MPOs use all FTE, some all consultant funds, most utilize a mix.  The following attempts to summarize the level of effort expended by each model region to develop these EDBs.

#### Table by Approximate Hours per Task
|                        | Metro | SKATS | LCOG | CALM | SOABM | BRM |
|------------------------|-------|-------|------|------|-------|-----|
| Zonal   Structure      |       |  30     |      | 80   |       | 80  |
| Synthetic   Population |       |       |      | 40   | 40    | 40  |
| Employment   Data      |       |       |      | 5    |       | 5   |
| Other Zonal   Data     |       |       |      | 40   |       | 40  |
| Multi-Modal   Networks |       |       |      | 200  |       | 100 |
| Final ABM   Run        |       |       |      | 200  |       | 50  |
| Total                  |       |  30     |      | 565  | 40    | 315  |   

#### Table by Dollars of Support Contracted

|                        | Metro | SKATS | LCOG | CALM | SOABM | BRM |
|------------------------|-------|-------|------|------|-------|-----|
| Zonal   Structure      |       |       |      |    |       |  |
| Synthetic   Population |       |       |      |    |     |  |
| Employment   Data      |       |       |      |    |       |   |
| Other Zonal   Data     |       |       |      |    |       |  |
| Multi-Modal   Networks |       |       |      |   |       | |
| Final ABM   Run        |       |       |      |   |       |   |
| Total                  |       |       |      |   |     |   |  

Beyond the EDBs, multiple data items and efforts were also completed and collected:
  - Ray Jackson (SKATS) helped assemble a snap shot of the [transit fare structure](Oregon-Transit-Fares) during the survey
  - Becky Knudson (ODOT) helped assemble [fuel price records](Fuel-Costs-for-Estimation) during the survey

## Related Prep Efforts for Estimation

Oregon has been investing in the National [ActivitySim](https://github.com/ActivitySim/activitysim) pooled fund since July 2019.  As of 2025, Oregon has invested $210,000 (35k/yr) into the pooled ActivitySim development efforts.

The initial phase of contracted work towards estimation was a Design Document for the Joint Estimation.  This design document was coordinated across the OMSC partners and two consultant firms; a lead - RSG and a peer review - CS/WSP.  ODOT used it's funds for the design work in 2024, which totaled:
  - RSG (lead) - $197,248.79
  - CS (reviewer) - $65,693.78
  - Total - $262,942.57 

Starting in late 2024, LCOG consulted with RSG to convert their assignment methods (which largely mirror Metro's assignment methods) to Visum.  This work is the starting point basis for the ActivitySim connection to Visum.  LCOG invested $27,944.08 towards this work.

Building on LCOG's work, in 2025 Metro consulted with RSG to build on the assignment procedures built for LCOG and to make them ready for ActivitySim [get the longer list of tasks and costs that should be listed here from Peter].

## Estimation phases and revisions

(Will capture steps and costs in estimation specific efforts)

## Calibration and validate post-Estimation

(Will capture steps and costs in calibration and validation specific efforts)

## Documentation, Training and Communication efforts

To-date, some minor costs have been spent for Carole Richardson to support ABM communications under her role facilitating the OMSC.  Those products have been:
  - [ABM Overview](https://drive.google.com/file/d/17qyieLSnjrA3J0G3r4sE7sjx0vHuHyCq/view)