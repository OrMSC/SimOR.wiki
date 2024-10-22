## Readme
These are working instructions that ODOT has developed to start to communicate that ActivitySim inputs that exist for the "BAYDAG" version of ActivitySim.  It's important to remember that Oregon's final ABM setup, won't have this exact set of inputs or instructions.  Oregon's ABM estimation will start with BAYDAG but will be revised.  The instructions will allow the OMSC members to discuss what they do and do not like about the BAYDAG setup and make changes specific to how the OMSC would like Oregon's ABM platform implemented.

The following lays out the input develop into tables:
  * household inputs
  * person inputs
  * zonal inputs
  * skims
  * Network inputs (needed to build the skims)

## Household Inputs

|     Column Name     (SANDAG)    |     Description     (SANDAG)     |     [Oregon Notes (BRM)](https://github.com/RSGInc/SOABM/wiki/Running-the-Population-Synthesizer#household-file-format)   |
|-|-|-|
|     hhid                        |     Unique   Household ID  |     unique household id from PopSim  |
|     household_serial_no         |     Household   serial number |     Not sure if needed, if needed - develop a unique number |
|     taz                         |     TAZ   of household  |     TAZ that the household falls in |
|     mgra                        |     MGRA   of household     “SANDAG   Master-Geographic Reference Area (MGRA). The SANDAG current   MGRA system consists of 32,000 zones, which are roughly equivalent to Census   block groups (see Figure T.2). To avoid computational burden, SANDAG relies   on a 4,600 Transportation Analysis Zone (TAZ) system for highway skims and   assignment, but performs transit calculations at the more detailed “     Ref: appendix-t-SANDAG-travel-demand-model-documentation.pdf        -mgra   is more granular    |    MAZ that the household falls in |
|     hinccat1                    |    Household   income category:<ul><li>1 = <$30k</li><li>2 = $30-60k</li><li>3 = $60-100k</li><li>4 = $100-150k</li><li>5 = $150k+</li></ul>                                                                                                                                                                                                                                                                                                                                                                                                            |        Categorize “hinc” which is originally from “hhincadj” of synthetic households.csv (binning a continuous variable from PUMS / PopSim         |
|     hinc                        |     Household   income   |     “hhincadj” from PopSim        |
|     hworkers                    |     Number   of workers in household   |     “nwrkrs_esr” from PopSim            |
|     veh                         |     Number   of vehicles in household  |     “veh” from PopSim  |
|     persons                     |     Number   of persons in household   |     “np” from PopSim        |
|     hht                         |     Household/family   type:    0 = Not in universe (vacant or GQ)    1 = Family household: married-couple    2 = Family household: male householder, no wife present    3 = Family household: female householder, no husband present    4 = Nonfamily household: male householder, living alone    5 = Nonfamily household: male householder, not living alone    6 = Nonfamily household: female householder, living alone    7 = Nonfamily household: female householder, not living alone.    |     “hht” of from PopSim, with the extra note that hht=-8 is replaced by 0 to match with SANDAG “hht” category.     |
|     bldgsz                      |     Building   size - Number of Units in Structure & Quality:    1 = Mobile home or trailer    2 = One-family house detached    3 = One-family house attached    8 = 20-49 Apartments    9 = 50 or more apartments   |     “bld” from PopSim. Only bld =-8 is replaced by 0 to match with SANDAG “bld” category.     |
|     unittype                    |     Household   unit type:    0 = Non-GQ Household    1 = GQ Household   |     “gqflag” from PopSim     |
|     version                     |     Synthetic   population run version. Presently set to 0.|     Presently   set to 0        |
| poverty | Poverty indicator utilized for social equity reports. Percentage value where value <= 2 (200% of the [Federal Poverty Level](https://aspe.hhs.gov/2020-poverty-guidelines)) indicates household is classified under poverty. | Poverty=Income / Threshold Income=hinc Threshold will be based on following table - "2024 POVERTY GUIDELINES FOR THE 48 CONTIGUOUS STATES AND THE DISTRICT OF COLUMBIA" from [this link](https://aspe.hhs.gov/topics/poverty-economic-mobility/poverty-guidelines/prior-hhs-poverty-guidelines-federal-register-references/2020-poverty-guidelines)|

## Person Inputs

|     Column Name     (SANDAG)    |     Description     (SANDAG)     |     [Oregon Notes (BRM)](https://github.com/RSGInc/SOABM/wiki/Running-the-Population-Synthesizer#person-file-format)   |
|-|-|-|
| hhid | Household ID | unique household id from PopSim |
| perid | Person ID | unique person id within each household from PopSim obtained from PUMS seed |
| Household_serial_no |     Household   serial number |     Not sure if needed, if needed - develop a unique number |  
| pnum | Person Number | “sporder” from PopSim obtained from PUMS seed | 
| age | Age of Person | "agep" of from PopSim obtained from PUMS seed |
| sex | Gender of person; 1) Male, 2) Female | "sex" from PopSim obtained from PUMS seed |
| pemploy | Employment status of person: <ul><li>1 = Employed Full-Time</li><li>2 = Employed Part-Time</li><li>3 = Unemployed or Not in Labor Force</li><li>4 = Less than 16 Years Old</li></ul> |  Using fields; agep, esr, wkhp, wkw. <ul><li>Full time = 16+ or coded as a worker under esr (1,2,4,5) and 35 more hours per week.</li><li>Part-time = coded as a worker under esr (1,2,4,5) or weeks worked in a year (wkw) 26 or less (5,6).</li><li>Unemployed = coded as a not in the workforce under esr (3,6).</li><li>Under 16 = remainder</li></ul> 

IF(AND(J2>=16,OR(M2=1,M2=2,M2=4,M2=5),L2>=35,OR(O2=1,O2=2,O2=3,O2=4)),1, 
IF(OR(OR(M2=1,M2=2,M2=4,M2=5),OR(O2=5,O2=6)),2,IF(OR(M2=3,M2=6),3,4)))
