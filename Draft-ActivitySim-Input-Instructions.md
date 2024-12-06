## Readme
These are working instructions that ODOT has developed to start to communicate that ActivitySim inputs that are desired for the final SimOR design.  There is no model framework that currently uses this exact input structure.  The idea is that the "donor model" update task would use these instructions as a guide in updating the BAYDAG (donor model) setup to best align with OMSC's direction and vision.  It's important to remember that Oregon's final ABM setup, won't have this exact set of inputs or instructions.  Oregon's ABM estimation starts with BAYDAG, is then revised to align to something similar to this set, and will ultimately be further changed a revised based on what is learned during the estimation process.  These instructions will allow the OMSC members to discuss what they do and do not like about the BAYDAG setup and make changes specific to how the OMSC would like Oregon's ABM platform implemented.

The following lays out the input develop into tables:
  * [household inputs](Draft-ActivitySim-Input-Instructions#Household-Inputs)
  * [person inputs](Draft-ActivitySim-Input-Instructions#Person-Inputs)
  * [zonal inputs](Draft-ActivitySim-Input-Instructions#MAZ-or-Zone-Inputs)
  * [skims](Draft-ActivitySim-Input-Instructions#Skims)
  * [Network inputs](Draft-ActivitySim-Input-Instructions#Network-Inputs) (needed to build the skims)

## Household Inputs
(Note, you can have more fields than this at the household level, but these would be the only fields used by the ABM - as proposed)

|     Column Name       |     Description |
|-|-|
|     hhid                        |     Unique Household ID  |  
|     MAZ                     |        MAZ that the household falls in |
|     hinc_25                        |     Household income, “hhincadj” from PopSim  ($2025 dollars)      |
|     hworkers                    |     Number of workers in household, “nwrkrs_esr” from PopSim            |
|     veh                         |     Number of vehicles in household, “veh” from PopSim  |
|     np                     |     Number of persons in household, “np” from PopSim        |
|     hht                         |     Household/family   type:<ul><li>0 = Not in universe (vacant or GQ)</li><li>1 = Family household: married-couple</li><li>2 = Family household: male householder, no wife present</li><li>3 = Family household: female householder, no husband present</li><li>4 = Nonfamily household: male householder, living alone</li><li>5 = Nonfamily household: male householder, not living alone</li><li>6 = Nonfamily household: female householder, living alone</li><li>7 = Nonfamily household: female householder, not living alone.</li></ul>     |
|     gqflag                    |     Household   unit type:    0 = Non-GQ Household    1 = GQ Household     |


## Person Inputs
(Note, you can have more fields than this at the person level, but these would be the only fields used by the ABM - as proposed)
|     Column Name        |     Description   |
|-|-|
| hhid | Household ID | 
| perid | Person ID (do we need this id, or can we use hhid + "-" + pnum  |  
| pnum | Person Number - “sporder” from PopSim obtained from PUMS seed | 
| age | Age of Person ("agep") of from PopSim obtained from PUMS seed |
| sex | Gender of person from PopSim obtained from PUMS seed; 1) Male, 2) Female  |
| ptype | Person Type: <ul><li>1 = Full-Time Worker, where work status if full-time, age is 18+ and no schooling</li><li>2 = Part-Time Worker, where work status if part-time, age is 18+ and no schooling</li><li>3 = College Student, where work status is Any, age is 18+ and college+</li><li>4 = Non-Working Adult, where work status is unemployed, age is 18-64 and no schooling</li><li>5 = Non-Working Senior, where work status is unemployed, age is 65+ and no schooling</li><li>6 = Driving Age Student, where work status is Any, age is 16-17 and they are pre-college</li><li>7 = Non-Driving Student, where work status is None, age is 6-16 and they are pre-college</li><li>8 = Pre-school, where work status is None, age is 0-5 and no schooling</li></ul> Calculated using fields; agep, pemploy, pstudent. <ul><li>Full-Time Worker is 18+ and pemploy = 1</li><li>Part-Time Worker is 18+ and pemploy = 2</li><li>College Student is 18+ and schg = 6 or 7</li><li>Non-Working Adult is 18-64 and pemploy = 3</li><li>Non-Working Senior is 65+ and pemploy = 3</li><li>Driving Age Student is 16-17 years old</li><li>Non-Driving Age Student is 6-15 years old</li><li>Pre-school is 5 years old or younger</li></ul>|
| pemploy | Employment status of person: <ul><li>1 = Employed Full-Time</li><li>2 = Employed Part-Time</li><li>3 = Unemployed or Not in Labor Force</li><li>4 = Less than 16 Years Old</li></ul> Calculated using fields; agep, esr, wkhp, wkw. <ul><li>Full time = 16+ or coded as a worker under esr (1,2,4,5) and 35 more hours per week.</li><li>Part-time = coded as a worker under esr (1,2,4,5) or weeks worked in a year (wkw) 26 or less (5,6).</li><li>Unemployed = coded as a not in the workforce under esr (3,6).</li><li>Under 16 = remainder</li></ul> |
| educ | Educational attainment:<ul><li>1 = No schooling completed</li><li>9 = High school graduate</li><li>13 = Bacehlor's degree</li></ul> Built using field schl where schl 1-8 is "No schooling completed", 9-12 is "High school graduate", and higher values are "Bachelor's degree". |
| schg | School Grade Attending - -8=under 3 years or not enrolled, 1=Nursery school or preschool, 2=Kindergarten, 3=Grade 1 to grade 4, 4=Grade 5 to grade 8, 5=Grade 9 to grade 12, 6=College undergraduate, 7=Graduate or professional school |
| occp | Person Occupation:  1=Management, Business, Science, and Arts, 2=White Collar, 3=Blue Collar, 4=Sales and Office Support, 5=Natural Resources, Construction, and Maintenance 6=Production, Transportation, and Material Moving 999=not a worker.  Built from detailed occupation codes defined by the [Standard Occupational Classification (SOC)](https://www.bls.gov/soc/) system built on the SOCP from PUMS and PopSim <ul><li>OCCP=1, SOC in 11,13,15,17,19,27,39</li><li>OCCP=2, SOC in 21,23,25,29,31</li><li>OCCP=3, SOC in 33,35,37</li><li>OCCP=4, SOC in 41,43</li><li>OCCP=5, SOC in 45,47,49</li><li>OCCP=6, SOC in 51,53,55</li></ul> |
| majoruni | Student of major university; 1=major university student (0 = not a major university student)  This is currently just a place holder.  The ABM is not envisioned to have a Major University Model when it is first deployed.  One the university model is functioning, the user will need to flag/determine which members of the population are students of identified major university - this would also include correctly placing/tagging those students in the correct zones. |


## MAZ or Zone Inputs
(Note, you can have more fields than this at the MAZ level, but these would be the only fields used by the ABM - as proposed)
(Also, also note - there would be many more fields that the model tabulates for the user (like total households by MAZ), but the user would not be expected to double enter those values here - those values would come from the household and person tables)

|  Column Name    |    Description   |
|-|-|
| MAZ | MAZ number | 
| TAZ | TAZ number | 
| 1. EMP_NRM | Natural Resources and Mining (NRM) - NAICS 11 Agriculture, Forestry, Fishing and Hunting - NAICS 21 Mining, Quarry and Oil and Gas Extraction |
| 2. EMP_CON | NAICS 23 Construction |
| 3. EMP_NHTMFG | Non-High Tech Manufacturing (NHTMFG) - NAICS 31-33 Manufacturing (except NAICS 334) |
| 4. EMP_HTMFG | High Tech Manufacturing (HTMFG) - NAICS 334 Computer and Electronic Product Manufacturing  |
| 5. EMP_WT | NAICS 42 Wholesale Trade |
| 6. EMP_TWU | Transportation, Warehousing, and Utilities (TWU) - NAICS 22 Utilities - NAICS 48 Transportation - NAICS 49 Warehousing and Delivery Service Providers |
| 7. EMP_RET | NAICS 44-45 Retail Trade |
| 8. EMP_IFRPBS | Information, Finance, Real Estate, Professional, Business Service (IFRPBS) - NAICS 51 Information - NAICS 52 Finance and Insurance - NAICS 53 Real Estate and Rental Leasing - NAICS 54 Professional, Scientific, and Technical Services - NAICS 55 Management of Companies and Enterprises - NAICS 56 Administrative and Support and Waste Management |
| 9. EMP_HCS | Health Care and Social Assistance (HCS) - NAICS 62 Health Care and Social Assistance |
| 10. EMP_OSV | Other Service (OSV) - NAICS 81 Other Services, except Public Administration |
| 11. EMP_GOVNE | Government, No Education (GOVNE) - NAICS 92 Public Administration (Does not include Education Services, which is often included in GOV employment data) |
| 12. EMP_EDU | NAICS 61 Education Services (Private + Government) |
| 13. EMP_AER | Arts, Entertainment, Recreation (AER) - NAICS 71 Arts, Entertainment, and Recreation |
| 14. EMP_FSD | Food Services and Drinking Places (FSD) - NAICS 722 Food Services and Drinking Places |
| 15. EMP_ Grocery | ***Do we have a way to break out Grocery Stores???*** | 
| EMP_TOTAL  | Total of all Employment | 
| enrollgradekto8 | Grade School K-8 enrollment | 
| enrollgrade9to12 | Grade School 9-12 enrollment | 
| collegeenroll | Major College enrollment (example SOU, attracts younger students), note if a Major University model were added, the use of this field would change. |
| majorcollege_pt_Undergrad, majorcollege_ft_Undergrad, majorcollege_All_Undergrad, major_All_Graduate | Will SimOR need these? not well documented, nor clear that these are needed.  All undergrad and all graduate should sum to college enroll.  Part-time and Full-time undergrad should sum to All Undergrad | 
| othercollegeenroll | Other College enrollment (Community College, attracts older students) | 
| othercollege_pt_Undergrad, othercollege_ft_Undergrad, othercollege_All_Undergrad, other_All_Graduate | Will SimOR need these? not well documented, nor clear that these are needed.  All undergrad and all graduate should sum to other college enroll.  Part-time and Full-time undergrad should sum to All Undergrad | 
| adultschenrl | Adult School enrollment (Trade School, attracts older students) | 

Need to review this section

|  temp   |    temp  | temp|
|-|-|-|
| ech_dist | Elementary school district | "ECH_DIST" from CT-RAMP inputs, Elementary school district. Used to constrain school location choice for K-8 students. Must have at least 1 MAZ with K-8 enrollment in each district. Numbers do not need to be sequential. | 
| hch_dist | High school district | "HCH_DIST" from CT-RAMP MAZ inputs, High school district. Used to constrain school location choice for 9-12 students. Must have at least 1 MAZ with 9-12 enrollment in each district. Numbers do not need to be sequential. | 
| pseudomsa | Pseudo MSA -1: Downtown2: Central3: North City4: South Suburban5: East Suburban6: North County West7: North County East8: East County | DISTID (District ID) from CT-RAMP MAZ inputs |
| parking_type | Category determining functionality of parking models –parkarea field codes1: Trips with destinations in this MGRA may choose to park in a different MGRA, parking charges apply (downtown)2: Trips with destinations in parkarea 1 may choose to park in this MGRA, parking charges might apply (quarter mile buffer around downtown) 3: Only trips with destinations in this MGRA may park here, parking charges apply (outside downtown paid parking, only show cost no capacity issue) 4: Only trips with destinations in this MGRA may park here, parking charges do not apply (outside downtown, free parking) | PARKAREA from CT-RAMP MAZ inputs, which follows the same definition  | 
| parking_spaces | not documented | number of parking spaces - can approximate - suggest using the sum of the stalls fields below |
| hstallsoth | Number of stalls allowing hourly parking for trips with destinations in other MGRAs | from CT-RAMP - Number of stalls allowing hourly parking for trips with destinations in other MAZs. Note that number of stalls is used to calculate an average distance-weighted parking cost for each MAZ in mode choice, since the actual parking location is unknown when the choice of mode is made. Lots with more spaces will affect the weighted parking cost more than a lot with few spaces. | 
| hstallssam | Number of stalls allowing hourly parking for trips with destinations in the same MGRA | from CT-RAMP - Number of stalls allowing hourly parking for trips with destinations in the same MAZ | 
| hparkcost | Average cost of parking for one hour in hourly stalls in this MGRA, dollars | from CT-RAMP - Average cost of parking for one hour in hourly stalls in this MAZ, $2010 dollars | 
| numfreehrs | Number of hours of free parking allowed before parking charges begin in hourly stalls | from CT-RAMP - Number of hours of free parking allowed before parking charges begin in hourly stalls. A 0 indicates that parking charges begin immediately (most common). | 
| dstallsoth | Stalls allowing daily parking for trips with destinations in other MGRAs | from CT-RAMP - Stalls allowing daily parking for trips with destinations in other MAZs. | 
| dstallssam | Stalls allowing daily parking for trips with destinations in the same MGRA | from CT-RAMP - Stalls allowing daily parking for trips with destinations in the same MAZ | 
| dparkcost | Average cost of parking for one day in daily stalls, dollars | from CT-RAMP - Average cost of parking for one day in daily stalls, $2010 dollars | 
| mstallsoth | Stalls allowing monthly parking for trips with destinations in other MGRAs | from CT-RAMP - Stalls allowing monthly parking for trips with destinations in other MAZs | 
| mstallssam | Stalls allowing monthly parking for trips with destinations in the same MGRA | from CT-RAMP - Stalls allowing monthly parking for trips with destinations in the same MAZ | 
| mparkcost | Average cost of parking for one day in monthly stalls, amortized over 22 workdays, dollars | from CT-RAMP - Average cost of parking for one day in monthly stalls, amortized over 22 workdays, $2010 dollars.| 
| zip09 | 2009 Zip Code | zip code that the MAZ centroid falls in | 
| parkactive | Acres of Active Park | PARKACRES from CT-RAMP MAZ inputs, Park acres (active acres of park). | 
| openspaceparkpreserve | Acres of Open Park or Preserve | ideally this would be split out from PARKACRES above. Currently, Park Acres includes all rec space. But the BAYDAG example seems to break out park space, versus open space which would be good to capture if possible.  A quick way to test, might be to assume 40/60 or 30/70 or some percentage to move some of the PARKACRES into open space, or maybe known open space zones are shifted over by hand. | 
| beachactive | Acres of Active Beach | the example dataset has zero - Oregon models should default with 0 | 
| budgetroom | Number of budget hotel rooms | doesn't seem to be required for testing - populating with zero seems to be an option | 
| economyroom | Number of economy hotel rooms | doesn't seem to be required for testing - populating with zero seems to be an option  | 
| luxuryroom | Number of luxury hotel rooms | doesn't seem to be required for testing - populating with zero seems to be an option  | 
| midpriceroom | Number of midprice rooms | doesn't seem to be required for testing - populating with zero seems to be an option  | 
| upscaleroom | Number of upscale rooms | doesn't seem to be required for testing - populating with zero seems to be an option  | 
| hotelroomtotal | Total number of hotel rooms  | HOTELRMTOT from CT-RAMP MAZ inputs, but note that we haven't been populating this very well in CT-RAMP models | 
| luzid | looks to be a larger land use zone ID  | I would consider this as a census tract or similar numeric code (keep the numbers integers - not names (long)  | 
| truckregiontype | no good documentation  | example data is either 1 or 0.  Just set as all 1. | 
| district27 | no good documentation  | Values seem to max out at 27.  Values seem to be largely 8, 15, 27.  Maybe try and get the model running by setting all values to 27.  | 
| milestocoast | Distance (miles) to the nearest coast | Mile to coast: how zone is close to the beach. We are uniformly far away from beach. We just put 20 mile form coast. If we put too much like 100, it may blow up the utility. | 
| acres | Total acres in the mgra (used in CTM) | Total Acres in the zone. | 
| effective_acres | Effective acres in the mgra (used in CTM) | Total Acres minus any acres that can't be used for development. | 
| land_acres | Acres of land in the mgra (used in CTM) | Total Acres minus water or anything that wouldn't count as land. | 
| MicroAccessTime | Micro-mobility access time (mins) | typlically 5 or 10.  Recommend setting all to 10.  If fully not available, set at 1200.| 
| remoteAVParking | Remote AV parking available at MGRA:0 = Not available1 = Available | choose a zone which is close to PARK and Ride set as 1, everything else set to zero. | 
| refueling_stations | Number of refueling stations at MGRA | approximate some gas station zones (count of gas stations in each MAZ | 
| poe_id | not documented | An external station flag; all internal zones left blank, all external = -1 
| external_work; external_nonwork | not documented | Can be approximated by the number of trips entering at each external station.  User can approximate the percentage of trips that are work related or non. Suggest having the two values sum to the total daily vehicle demand at the external station.  Internal zones get a 0 value |
| external_TAZ; external_MAZ | not documented | All internals are blank, external zones have a value of 1. |
| walk_dist_local_bus | not documented | suggest using MAZ centriods and GTFS stop points to find the distance |
| walk_dist_premium_transit | not documented | suggest using MAZ centriods and GTFS stop points to find the distance |
| ML_DIST | not documented | ML_DIST is the distance on managed lanes from the MAZ to the nearest of several key MAZs in San Diego. It was used in the initial transponder ownership model but it is not used in the current one and can be dropped from the Oregon implementations. For Oregon populate this zone input with zeros. |
| AVGTTS | not documented | one of the input of Temporary Static Transponder Model Input |
| PCTDETOUR | not documented | This appears to be the percentage of travel at the external station that's coming from a detour.  Assume zero for all zones. |
| terminal_time | not documented | Recommended to assume a value of 1 for all zones. |
| exp_hourly; exp_daily; exp_monthly | not documented | "exp" stands for "expected parking costs".  These are distance and quantity averaged-parking for each zone.  In the case of Oregon, these values should match the cost parking cost; hparkcost; dparkcost; mparkcost.  |

The following are zone inputs that are likely needed for estimation but it is assumed these will be calculated by a pre-processor from other inputs and not input by the user directly:
|  Column Name   |    Description  | Notes|
|-|-|-|
| hhs | household size | hhs=total population/ total number of households (hh) | 
| pop | total population | tabulated from household/person inputs | 
| hhp | total household population (exclude gq pop) | tabulated from household/person inputs | 
| totInt | Total intersections | taken from pre-processor output from CT-RAMP ABM runs | 
| duden | Dwelling unit density | taken from pre-processor output from CT-RAMP ABM runs | 
| empden | Employment density | taken from pre-processor output from CT-RAMP ABM runs | 
| popden | Population density | taken from pre-processor output from CT-RAMP ABM runs | 
| retempden | Retail employment density | taken from pre-processor output from CT-RAMP ABM runs | 
| totintbin | Total intersection bin | Total intersection 0 = 0; 1-79 = 1; 80-129 = 2; >130 = 3 | 
| empdenbin | Employment density bin | empden 0 = 0; 0.1-10 = 1; 10-30 = 2; >30 = 3 | 
| dudenbin | Dwelling unit density bin | duden 0 = 0; 0.1-5 = 1; 5-10 = 2; >10 = 3| 
| PopEmpDenPerMi | Population and employment density per mile | PopEmpDenPerMi is a floating calculation of population plus employment divided by miles and calculated on a ‘floating’ basis for all MAZs within 0.5 miles of the MAZ. It is calculated in a script (run4d) as: (totEmp+totPop)/(totAcres/640. (Empden+ popden)*640= PopEmpDenPerMi | 

## Skims

The BAYDAG model has ~1800 skims currently which are summarized as follows.  All of the skims are repeated for 5 time periods and will therefore not be repeated here.  Each time period has 352 skims (352 x 5 = 1760).  The 360 are summarized as follows:
  * 30 SOV matrices = 5 skim types (Distance, Reliability, Time, Toll Cost, Distance w/Tolls) x 3 Income VOT sensitivity (High, Medium, Low) x 2 Yes/No Toll Transponder
  * 36 HOV matrices = 6 skim types (Distance, Reliability, Time, Toll Cost, Distance w/Tolls, Distance w/ HOV lanes) x 3 Income VOT sensitivity (High, Medium, Low) x 2 Yes/No Toll Transponder
  * 9 Truck Matrices = 3 skim types (Distance, Time, Toll Cost) x 3 Income VOT sensitivity (High, Medium, Low) 
  * 4 Active Matrices = Bike Logsum, Bike Time, Bike Distance, Walk Time
  * 39 Transit Matrices = 3 vehicle types (Bus, Mix, Premium ~Light Rail) x 14 skim types (Fare, Access, Egress, First Wait Time, Dwell Time, Number of Transfers, Bus In-Vehicle Travel Time (IVTT), Total IVTT, Transfer Wait Time, Transfer Walk Time, Total Walk Time ), where (3 skim types don't apply to Bus, LR IVTT, Exp IVTT, CMR IVTT)) (( 3x14 ) - 3)
  * 78 Park and Ride Matrices = 3 vehicle types (Bus, Mix, Premium ~Light Rail) x 2 directions of travel (inbound / outbound) x 14 skim types (Fare, Access, Egress, First Wait Time, Dwell Time, Number of Transfers, Bus In-Vehicle Travel Time (IVTT), Total IVTT, Transfer Wait Time, Transfer Walk Time, Total Walk Time ), where (3 skim types don't apply to Bus, LR IVTT, Exp IVTT, CMR IVTT)) (( 3x14 ) - 3)
  * 78 Kiss and Ride Matrices = 3 vehicle types (Bus, Mix, Premium ~Light Rail) x 2 directions of travel (inbound / outbound) x 14 skim types (Fare, Access, Egress, First Wait Time, Dwell Time, Number of Transfers, Bus In-Vehicle Travel Time (IVTT), Total IVTT, Transfer Wait Time, Transfer Walk Time, Total Walk Time ), where (3 skim types don't apply to Bus, LR IVTT, Exp IVTT, CMR IVTT)) (( 3x14 ) - 3)
  * 78 Transportation Network Company (TNC) Skims = 3 vehicle types (Bus, Mix, Premium ~Light Rail) x 2 directions of travel (inbound / outbound) x 14 skim types (Fare, Access, Egress, First Wait Time, Dwell Time, Number of Transfers, Bus In-Vehicle Travel Time (IVTT), Total IVTT, Transfer Wait Time, Transfer Walk Time, Total Walk Time ), where (3 skim types don't apply to Bus, LR IVTT, Exp IVTT, CMR IVTT)) (( 3x14 ) - 3)

352 = 30+36+9+4+39+78+78+78

1760 = 352 x 5 times of day (EA, AM, MD, PM, EV)

## Network Inputs

For this first phase, we don't really know what BAYDAG network inputs looked like to generate the skims, nor do we need to know.  On the next phase where we propose new skims for use in Oregon estimation / development, we will associate the skim instruction with specific network need inventory / coding needs.