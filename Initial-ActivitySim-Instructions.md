## Readme
These are working instructions that ODOT has developed to start to communicate that ActivitySim inputs that exist for the "BAYDAG" version of ActivitySim.  It's important to remember that Oregon's final ABM setup, won't have this exact set of inputs or instructions.  Oregon's ABM estimation will start with BAYDAG but will be revised.  The instructions will allow the OMSC members to discuss what they do and do not like about the BAYDAG setup and make changes specific to how the OMSC would like Oregon's ABM platform implemented.

The following lays out the input develop into tables:
  * household inputs
  * person inputs
  * zonal inputs
  * skims
  * Network inputs (needed to build the skims)

## Household Inputs

|     Column Name     (SANDAG)    |     [Description (SANDAG)](https://github.com/SANDAG/ABM/wiki/input-files#population-synthesizer-household-data)     |     [Oregon Notes (BRM)](https://github.com/RSGInc/SOABM/wiki/Running-the-Population-Synthesizer#household-file-format)   |
|-|-|-|
|     hhid                        |     Unique   Household ID  |     unique household id from PopSim  |
|     household_serial_no         |     Household   serial number |     Not sure if needed, if needed - develop a unique number |
|     taz                         |     TAZ   of household  |     TAZ that the household falls in |
|     mgra                        |     MGRA   of household “SANDAG Master-Geographic Reference Area (MGRA). The SANDAG current MGRA system consists of 32,000 zones, which are roughly equivalent to Census block groups (see Figure T.2). To avoid computational burden, SANDAG relies   on a 4,600 Transportation Analysis Zone (TAZ) system for highway skims and   assignment, but performs transit calculations at the more detailed “     Ref: appendix-t-SANDAG-travel-demand-model-documentation.pdf -mgra is more granular    |    MAZ that the household falls in |
|     hinccat1                    |    Household   income category:<ul><li>1 = <$30k</li><li>2 = $30-60k</li><li>3 = $60-100k</li><li>4 = $100-150k</li><li>5 = $150k+</li></ul>                                                                                                                                                                                                                                                                                                                                                                                                            |        Categorize “hinc” which is originally from “hhincadj” of synthetic households.csv (binning a continuous variable from PUMS / PopSim         |
|     hinc                        |     Household income   |     “hhincadj” from PopSim        |
|     hworkers                    |     Number of workers in household   |     “nwrkrs_esr” from PopSim            |
|     veh                         |     Number of vehicles in household  |     “veh” from PopSim  |
|     persons                     |     Number of persons in household   |     “np” from PopSim        |
|     hht                         |     Household/family   type:<ul><li>0 = Not in universe (vacant or GQ)</li><li>1 = Family household: married-couple</li><li>2 = Family household: male householder, no wife present</li><li>3 = Family household: female householder, no husband present</li><li>4 = Nonfamily household: male householder, living alone</li><li>5 = Nonfamily household: male householder, not living alone</li><li>6 = Nonfamily household: female householder, living alone</li><li>7 = Nonfamily household: female householder, not living alone.</li></ul>     |     “hht” of from PopSim, with the extra note that hht=-8 is replaced by 0 to match with SANDAG “hht” category.     |
|     bldgsz                      |     Building size - Number of Units in Structure & Quality:<ul><li>1 = Mobile home or trailer</li><li>2 = One-family house detached</li><li>3 = One-family house attached</li><li>8 = 20-49 Apartments</li><li>9 = 50 or more apartments</li></ul>   |     “bld” from PopSim. Only bld =-8 is replaced by 0 to match with SANDAG “bld” category.     |
|     unittype                    |     Household   unit type:    0 = Non-GQ Household    1 = GQ Household   |     “gqflag” from PopSim     |
|     version                     |     Synthetic   population run version. Presently set to 0.|     Presently   set to 0        |
| poverty | Poverty indicator utilized for social equity reports. Percentage value where value <= 2 (200% of the [Federal Poverty Level](https://aspe.hhs.gov/2020-poverty-guidelines)) indicates household is classified under poverty. | Poverty=Income / Threshold Income=hinc Threshold will be based on following table - "2024 POVERTY GUIDELINES FOR THE 48 CONTIGUOUS STATES AND THE DISTRICT OF COLUMBIA" from [this link](https://aspe.hhs.gov/topics/poverty-economic-mobility/poverty-guidelines/prior-hhs-poverty-guidelines-federal-register-references/2020-poverty-guidelines)|

## Person Inputs

|     Column Name     (SANDAG)    |     [Description (SANDAG)](https://github.com/SANDAG/ABM/wiki/input-files#population-synthesizer-person-data)     |     [Oregon Notes (BRM)](https://github.com/RSGInc/SOABM/wiki/Running-the-Population-Synthesizer#person-file-format)   |
|-|-|-|
| hhid | Household ID | unique household id from PopSim |
| perid | Person ID | unique person id within each household from PopSim obtained from PUMS seed |
| Household_serial_no |     Household   serial number |     Not sure if needed, if needed - develop a unique number |  
| pnum | Person Number | “sporder” from PopSim obtained from PUMS seed | 
| age | Age of Person | "agep" of from PopSim obtained from PUMS seed |
| sex | Gender of person; 1) Male, 2) Female | "sex" from PopSim obtained from PUMS seed |
| miltary | TBD | TBD |
| pemploy | Employment status of person: <ul><li>1 = Employed Full-Time</li><li>2 = Employed Part-Time</li><li>3 = Unemployed or Not in Labor Force</li><li>4 = Less than 16 Years Old</li></ul> |  Using fields; agep, esr, wkhp, wkw. <ul><li>Full time = 16+ or coded as a worker under esr (1,2,4,5) and 35 more hours per week.</li><li>Part-time = coded as a worker under esr (1,2,4,5) or weeks worked in a year (wkw) 26 or less (5,6).</li><li>Unemployed = coded as a not in the workforce under esr (3,6).</li><li>Under 16 = remainder</li></ul> |
| pstudent | Student status of person: <ul><li>1 = Pre K-12</li><li>2 = College Undergrad+Grad and Prof. School</li><li>3 = Not Attending School</li></ul> | Using field schg where schg 1-5 is k-12 and 6 & 7 is college. |
| ptype | Person Type: <ul><li>1 = Full-Time Worker, where work status if full-time, age is 18+ and no schooling</li><li>2 = Part-Time Worker, where work status if part-time, age is 18+ and no schooling</li><li>3 = College Student, where work status is Any, age is 18+ and college+</li><li>4 = Non-Working Adult, where work status is unemployed, age is 18-64 and no schooling</li><li>5 = Non-Working Senior, where work status is unemployed, age is 65+ and no schooling</li><li>6 = Driving Age Student, where work status is Any, age is 16-17 and they are pre-college</li><li>7 = Non-Driving Student, where work status is None, age is 6-16 and they are pre-college</li><li>8 = Pre-school, where work status is None, age is 0-5 and no schooling</li></ul> | Using fields; agep, pemploy, pstudent. <ul><li>Full-Time Worker is 18+ and pemploy = 1</li><li>Part-Time Worker is 18+ and pemploy = 2</li><li>College Student is 18+ and pstudent = 1</li><li>Non-Working Adult is 18-64 and pemploy = 3</li><li>Non-Working Senior is 65+ and pemploy = 3</li><li>Driving Age Student is 16-17 years old</li><li>Non-Driving Age Student is 6-15 years old</li><li>Pre-school is 5 years old or younger</li></ul>|
| educ | Educational attainment:<ul><li>1 = No schooling completed</li><li>9 = High school graduate</li><li>13 = Bacehlor's degree</li></ul> | Using field schl where schl 1-8 is "No schooling completed", 9-12 is "High school graduate", and higher values are "Bachelor's degree". |
| grade | School grade of person:<ul><li>0 = N/A (not attending school)</li><li>2 = K to grade 8</li><li>5 = Grade 9 to grade 12</li><li>6 = College undergraduate</li></ul> | Using field schg where schg 1-4 is K to grade 8, 5 is Grade 9-12, and higher values are "College undergraduate", (N/A is 0) |
| occen5 | Occupation:<ul><li>0 = Not in universe (Under 16 years or LAST-WRK = 2)</li><li>1..997 = Legal census occupation code</li></ul> | TBD |
| occsoc5 | Detailed occupation codes defined by the [Standard Occupational Classification (SOC)](https://www.bls.gov/soc/) system | built on the SOCP from PUMS and PopSim |
| indcen | Industry code defined in PECAS: They are about 270 industry categories grouped by 6-digit NAICS code (North American Industrial Classification System) | TBD |
| weeks | Weeks worked in 2010:<ul><li>1 = 50 to 52 weeks</li><li>5 = 14 to 26 weeks</li></ul> | Using field wkw, the only change from PopSim processing is that -8 is changed to 0 |
| hours | Hours worked in 2010:<ul><li>0 = Not in universe(Under 16 years)</li><li>1..99 = 1 to 99 hours worked per week</li></ul> | Using field wkhp, the only change from PopSim processing is that -8 is changed to 0 |
| rac1p | Race of person:<ul><li>1 = White Alone</li><li>2 = Black or African American Alone</li><li>5 = American Indian and Alaska Native Tribes specified; or American Indian or Alaska Native, not specified and no other races</li><li>6 = Asian Alone</li><li>7 = Native Hawaiian and Other Pacific Islander Alone</li><li>8 = Some Other Race Alone</li><li>9 = Two or More Major Race Groups</li></ul> | Uses RACE1P from PUMS and PopSim |
| hisp | Hispanic flag: Non-Hispanic (0) Hispanic (1) | Uses HISP from PUMS and PopSim |
| version | Synthetic population run version. | Presently set to 0. |
| naics2_original_code | TBD | TBD |
| soc2 | TBD | TBD |

## MAZ (Zone) Inputs

|     Column Name     (SANDAG)    |     [Description (SANDAG)](https://github.com/SANDAG/ABM/wiki/input-files#master-geographic-reference-areas-inputs)     |     [Oregon Notes (BRM)](https://github.com/RSGInc/SOABM/wiki/Networks-and-Zone-Data#mainzone-maz-attributes)   |
|-|-|-|
| mgra | MGRANumber | | 
| taz | TAZ Number | | 
| hs | housing structures | | 
| hs_sf | single family structures | | 
| hs_mf | multi family structures | | 
| hs_mh | mobile homes | | 
| hh | total number of households | | 
| hh_sf | number of households - single family | | 
| hh_mf | number of households - multi family | | 
| hh_mh | number of mobile homes | | 
| gq_civ | GQ civilian | | 
| gq_mil | GQ military | | 
| i1 | Number of households with income less than $15,000 ($2010) | | 
| i2 | Number of households with income $15,000-$29,999 ($2010) | | 
| i3 | Number of households with income $30,000-$44,999 ($2010) | | 
| i4 | Number of households with income $45,000-$59,999 ($2010) | | 
| i5 | Number of households with income $60,000-$74,999 ($2010) | | 
| i6 | Number of households with income $75,000-$99,999 ($2010) | | 
| i7 | Number of households with income $100,000-$124,999 ($2010) | | 
| i8 | Number of households with income $125,000-$149,999 ($2010) | | 
| i9 | Number of households with income $150,000-$199,999 ($2010) | | 
| i10 | Number of households with income $200,000 or more ($2010) | | 
| hhs | household size | | 
| pop | total population | | 
| hhp | total household population (exclude gq pop) | | 
| emp_ag | Agriculture | | 
| emp_const_non_bldg_prod | Construction Non-Building production (including mining) | | 
| emp_const_non_bldg_office | Construction Non-Building office support (including mining) | | 
| emp_utilities_prod | Utilities production | | 
| emp_utilities_office | Utilities office support | | 
| emp_const_bldg_prod | Construction of Buildings production | | 
| emp_const_bldg_office | Construction of Buildings office support | | 
| emp_mfg_prod | Manufacturing production | | 
| emp_mfg_office | Manufacturing office support | | 
| emp_whsle_whs | Wholesale and Warehousing | | 
| emp_trans | Transportation Activity | | 
| emp_retail | Retail Activity | | 
| emp_prof_bus_svcs | Professional and Business Services | | 
| emp_prof_bus_svcs_bldg_maint | Professional and Business Services (Building Maintenance) | | 
| emp_pvt_ed_k12 | Private Education K-12 | | 
| emp_pvt_ed_post_k12_oth | Private Education Post-Secondary (Post K-12) and Other | | 
| emp_health | Health Services | | 
| emp_personal_svcs_office | Personal Services Office Based | | 
| emp_amusement | Amusement Services | | 
| emp_hotel | Hotels and Motels | | 
| emp_restaurant_bar | Restaurants and Bars | | 
| emp_personal_svcs_retail | Personal Services Retail Based | | 
| emp_religious | Religious Activity
| emp_pvt_hh | Private Households | | 
| emp_state_local_gov_ent | State and Local Government Enterprises Activity | | 
| emp_fed_non_mil | Federal Non-Military Activity | | 
| emp_fed_mil | Federal Military Activity | | 
| emp_state_local_gov_blue | State and Local Government Non-Education Activity production | | 
| emp_state_local_gov_white | State and Local Government Non-Education Activity office support | | 
| emp_public_ed | Public Education K-12 and other | | 
| emp_own_occ_dwell_mgmt | Owner-Occupied Dwellings Management and Maintenance Activity | | 
| emp_fed_gov_accts | Federal Government Accounts | | 
| emp_st_lcl_gov_accts | State and Local Government Accounts | | 
| emp_cap_accts | Capital Accounts | | 
| emp_total | Total employment | | 
| enrollgradekto8 | Grade School K-8 enrollment | | 
| enrollgrade9to12 | Grade School 9-12 enrollment | | 
| collegeenroll | Major College enrollment | | 
| othercollegeenroll | Other College enrollment | | 
| adultschenrl | Adult School enrollment | | 
| ech_dist | Elementary school district | | 
| hch_dist | High school district | | 
| pseudomsa | Pseudo MSA -1: Downtown2: Central3: North City4: South Suburban5: East Suburban6: North County West7: North County East8: East County
| parkarea | Category determining functionality of parking models –parkarea field codes1: Trips with destinations in this MGRA may choose to park in a different MGRA, parking charges apply (downtown)2: Trips with destinations in parkarea 1 may choose to park in this MGRA, parking charges might apply (quarter mile buffer around downtown)3: Only trips with destinations in this MGRA may park here, parking charges apply (outside downtown paid parking, only show cost no capacity issue)4: Only trips with destinations in this MGRA may park here, parking charges do not apply (outside downtown, free parking) |  | 
| hstallsoth | Number of stalls allowing hourly parking for trips with destinations in other MGRAs | | 
| hstallssam | Number of stalls allowing hourly parking for trips with destinations in the same MGRA | | 
| hparkcost | Average cost of parking for one hour in hourly stalls in this MGRA, dollars | | 
| numfreehrs | Number of hours of free parking allowed before parking charges begin in hourly stalls | | 
| dstallsoth | Stalls allowing daily parking for trips with destinations in other MGRAs | | 
| dstallssam | Stalls allowing daily parking for trips with destinations in the same MGRA | | 
| dparkcost | Average cost of parking for one day in daily stalls, dollars | | 
| mstallsoth | Stalls allowing monthly parking for trips with destinations in other MGRAs | | 
| mstallssam | Stalls allowing monthly parking for trips with destinations in the same MGRA | | 
| mparkcost | Average cost of parking for one day in monthly stalls, amortized over 22 workdays, dollars | | 
| zip09 | 2009 Zip Code | | 
| parkactive | Acres of Active Park | | 
| openspaceparkpreserve | Acres of Open Park or Preserve | | 
| beachactive | Acres of Active Beach | | 
| budgetroom | Number of budget hotel rooms | | 
| economyroom | Number of economy hotel rooms | | 
| luxuryroom | Number of luxury hotel rooms | | 
| midpriceroom | Number of midprice rooms | | 
| upscaleroom | Number of upscale rooms | | 
| hotelroomtotal | Total number of hotel rooms  | | 
| luzid |   | | 
| truckregiontype |   | | 
| district27 |   | | 
| milestocoast | Distance (miles) to the nearest coast | | 
| acres | Total acres in the mgra (used in CTM) | | 
| effective_acres | Effective acres in the mgra (used in CTM) | | 
| land_acres | Acres of land in the mgra (used in CTM) | | 
| MicroAccessTime | Micro-mobility access time (mins) | | 
| remoteAVParking | Remote AV parking available at MGRA:0 = Not available1 = Available | | 
| refueling_stations | Number of refueling stations at MGRA | | 
| totInt | Total intersections | | 
| duden | Dwelling unit density | | 
| empden | Employment density | | 
| popden | Population density | | 
| retempden | Retail employment density | | 
| totintbin | Total intersection bin | | 
| empdenbin | Employment density bin | | 
| dudenbin | Dwelling unit density bin | | 
| PopEmpDenPerMi | Population and employment density per mile | | 

