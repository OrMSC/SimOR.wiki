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
|     hinc_25                        |     Household income, “hhincadj” from PopSim  ($2024 dollars)      |
|     hworkers                    |     Number of workers in household, “nwrkrs_esr” from PopSim            |
|     veh                         |     Number of vehicles in household, “veh” from PopSim  |
|     np                     |     Number of persons in household, “np” from PopSim        |
|     hht                         |     Household/family   type:<ul><li>0 = Not in universe (vacant or GQ)</li><li>1 = Family household: married-couple</li><li>2 = Family household: male householder, no wife present</li><li>3 = Family household: female householder, no husband present</li><li>4 = Nonfamily household: male householder, living alone</li><li>5 = Nonfamily household: male householder, not living alone</li><li>6 = Nonfamily household: female householder, living alone</li><li>7 = Nonfamily household: female householder, not living alone.</li></ul>     |
|     gqflag                  |     Household   unit type:    0 = Non-GQ Household    1 = GQ Household  (RSG also references this field as "TYPE" and would be defined as 1 = household, 2 = institutional GQ, 3- noninstitutional GQ)   |
| HH_AOC | Average Auto Operating Cost for the household's fleet of vehicles (informed by the vehicle table).  For zero auto households, could either populate with the region average or a blank - probably blank is better. |

The following are fields that were [identified by RSG](Model-Inputs#synthetic-households-synthetic_hhscsv-file-fields), but don't seem to be needed (marked for further discussion):

| Name         | Type    | Description  |
|--------------|---------|---------------------------|
| SERIALNO     | Integer | PUMS household number |
| PUMA_GEOID   | Integer | Household PUMA Geographic ID   |
| TAZ          | Integer | Household TAZ ID |

## Person Inputs
(Note, you can have more fields than this at the person level, but these would be the only fields used by the ABM - as proposed)
|     Column Name        |     Description   |
|-|-|
| hhid | Household ID | 
| perid | Person ID (do we need this id, or can we use hhid + "-" + pnum, if it needs to be a sequential integer it should be calculated by the process |  
| pnum | Person Number - “sporder” from PopSim obtained from PUMS seed | 
| age | Age of Person ("agep") of from PopSim obtained from PUMS seed |
| sex | Gender of person from PopSim obtained from PUMS seed; 1) Male, 2) Female  |
| ptype | Person Type: <ul><li>1 = Full-Time Worker, where work status if full-time, age is 18+ and no schooling</li><li>2 = Part-Time Worker, where work status if part-time, age is 18+ and no schooling</li><li>3 = College Student, where work status is Any, age is 18+ and college+</li><li>4 = Non-Working Adult, where work status is unemployed, age is 18-64 and no schooling</li><li>5 = Non-Working Senior, where work status is unemployed, age is 65+ and no schooling</li><li>6 = Driving Age Student, where work status is Any, age is 16-17 and they are pre-college</li><li>7 = Non-Driving Student, where work status is None, age is 6-16 and they are pre-college</li><li>8 = Pre-school, where work status is None, age is 0-5 and no schooling</li></ul> Calculated using fields; agep, pemploy, pstudent. <ul><li>Full-Time Worker is 18+ and pemploy = 1</li><li>Part-Time Worker is 18+ and pemploy = 2</li><li>College Student is 18+ and schg = 6 or 7</li><li>Non-Working Adult is 18-64 and pemploy = 3</li><li>Non-Working Senior is 65+ and pemploy = 3</li><li>Driving Age Student is 16-17 years old</li><li>Non-Driving Age Student is 6-15 years old</li><li>Pre-school is 5 years old or younger</li></ul>|
| pemploy | Employment status of person: <ul><li>1 = Employed Full-Time</li><li>2 = Employed Part-Time</li><li>3 = Unemployed or Not in Labor Force</li><li>4 = Less than 16 Years Old</li></ul> Calculated using fields; agep, esr, wkhp, wkw. <ul><li>Full time = 16+ or coded as a worker under esr (1,2,4,5) and 35 more hours per week.</li><li>Part-time = coded as a worker under esr (1,2,4,5) or weeks worked in a year (wkw) 26 or less (5,6).</li><li>Unemployed = coded as a not in the workforce under esr (3,6).</li><li>Under 16 = remainder</li></ul> |
| educ | Educational attainment:<ul><li>1 = No schooling completed</li><li>9 = High school graduate</li><li>13 = Bacehlor's degree</li></ul> Built using field schl where schl 1-8 is "No schooling completed", 9-12 is "High school graduate", and higher values are "Bachelor's degree". |
| schg | School Grade Attending - -8=under 3 years or not enrolled, 1=Nursery school or preschool, 2=Kindergarten, 3=Grade 1 to grade 4, 4=Grade 5 to grade 8, 5=Grade 9 to grade 12, 6=College undergraduate, 7=Graduate or professional school |
| occcat | Person Occupation Category:  1=Management, Business, Science, and Arts, 2=White Collar, 3=Blue Collar, 4=Sales and Office Support, 5=Natural Resources, Construction, and Maintenance 6=Production, Transportation, and Material Moving 999=not a worker.  Built from detailed occupation codes defined by the [Standard Occupational Classification (SOC)](https://www.bls.gov/soc/) system built on the SOCP from PUMS and PopSim <ul><li>OCCP=1, SOC in 11,13,15,17,19,27,39</li><li>OCCP=2, SOC in 21,23,25,29,31</li><li>OCCP=3, SOC in 33,35,37</li><li>OCCP=4, SOC in 41,43</li><li>OCCP=5, SOC in 45,47,49</li><li>OCCP=6, SOC in 51,53,55</li></ul> |
| majoruni | Student of major university; 1=major university student (0 = not a major university student)  This is currently just a place holder.  The ABM is not envisioned to have a Major University Model when it is first deployed.  One the university model is functioning, the user will need to flag/determine which members of the population are students of identified major university - this would also include correctly placing/tagging those students in the correct zones. |
| ***BIKE COMFORT*** | Will likely be a score of 0-100, or potentially a categorical of something like 1-4.  Obtained from OHAS relationships, OMSC will need to develop an equation(s) for how to estimate the Bike level of comfort from other household / person attributes.  We will want to keep this as a user specified field (as opposed to internally calculated in the model), so that the user can run tests with different bike comfort levels for future scenarios. |
| ***Driver's license status*** | License Status:  0 = No License; 1 = License. Obtained from OHAS relationships, OMSC will need to develop an equation(s) for how to estimate whether the person has a valid driver's license from other household / person attributes.  We will want to keep this as a user specified field (as opposed to internally calculated in the model), so that the user can run tests with different levels of license status for future scenarios. |
| ***Transit / toll / everything cost modifiers*** | Will we be able to specify travel cost discounts at the person level.  As an example, see how important this will be for dialing in [transit fares](Oregon-Transit-Fares) across the state.  Design suggests names - TOLLFACTOR & FAREFACOR  | 

The following are fields that were [identified by RSG](Model-Inputs#synthetic-persons-synthetic_personscsv-file-fields), but don't seem to be needed (marked for further discussion):

| Name         | Type    | Description  |
|--------------|---------|---------------------------|
| PUMA_GEOID | Integer | Household PUMA Geographic ID
|TAZ | Integer | Household TAZ ID |
| MAZ | Integer | Household MAZ ID |
| WKHP | Integer | Usual hours worked per week in past 12 months |
| WKW | Integer | Weeks worked during past 12 months -9: under 16 years old or did not work in past 12 months 1: 50-52 weeks worked 2: 48-49 weeks worked 3: 40-47 weeks worked 4: 27-39 weeks worked 5: 14-26 weeks worked 6: 13 or fewer weeks worked |
| ESR | Integer | Employment Status Recode -9: Under 16 years old 1: Civilian employed, at work 2: Civilian employed, employed but not at work 3: Unemployed 4: Armed forces, at work 5: Armed forces, employed but not at work 6: Not in labor force |
| MIL | Integer | Military Service -9: under 17 years old 1: On active duty 2: Active in past, but not currently 3: Only active for training in Reserves/National Guard 4: Never served in military |
| NAICSP | Integer | NAICS ID of work occupation (Census Code) |
| INDP | Integer | Work industry code (Census code) |
| OCCP | Integer | Work occupation code (Census code) |
| DDRS | Integer | Self-care difficulty (-9: N/A (Less than 5 years old), 1: Yes, 2: No |
DEAR | Integer | Hearing difficulty (-9: N/A (Less than 5 years old), 1: Yes, 2: No |
DEYE | Integer | Vision difficulty (-9: N/A (Less than 5 years old), 1: Yes, 2: No |
DOUT | Integer | Independent living difficulty (-9: N/A (Less than 5 years old), 1: Yes, 2: No |
DPHY | Integer | Ambulatory difficulty (-9: N/A (Less than 5 years old), 1: Yes, 2: No |
DREM | Integer | Cognitive difficulty (-9: N/A (Less than 5 years old), 1: Yes, 2: No |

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
| 14. EMP_ACC | Accommodations employment (ACC) - NAICS 721 Accommodation |
| 15. EMP_FSD | Food Services and Drinking Places (FSD) - NAICS 722 Food Services and Drinking Places |
| X. EMP_ Grocery | ***Do we have a way to break out Grocery Stores???*** | 
| EMP_TOTAL  | Total of all Employment | 
| enrollgradekto8 | Grade School K-8 enrollment **To RSG - can we break out 6-8 (middle school), so we would have elementary different than middle.** | 
| enrollgradekto5 & enrollgrade6to8 | The current ABM structure doesn't have middle school broken out, but lets have OMSC partners collect at this level and plan to have the ABM build include this level of detail. |
| enrollgrade9to12 | Grade School 9-12 enrollment | 
| ech_dist | Elementary school district - Used to constrain school location choice for K-5 students. Must have at least 1 MAZ with K-5 enrollment in each district. Numbers do not need to be sequential. | 
| mid_dist | Middle school district - Used to constrain school location choice for 6-8 students. Must have at least 1 MAZ with 6-8 enrollment in each district. Numbers do not need to be sequential. **The ABM does not currently use use district (lumped in with ech), the ABM will need to be updated.**| 
| hch_dist | High school district - Used to constrain school location choice for 9-12 students. Must have at least 1 MAZ with 9-12 enrollment in each district. Numbers do not need to be sequential. | 
| collegeenroll | College enrollment (Can add fields to denote classroom space, university parking supply, and major university indicator if implementing the university travel model) |
| hparkcost | Average cost of parking for one hour in hourly stalls in this zone, $2024 dollars (note BAYDAG also had an expected cost field, should consider if/how to represent expected cost vs posted cost, same for daily and monthly costs below) |  
| dparkcost | Average cost of parking for one day in daily stalls, $2024 dollars (note if parking is free in the zone, but with a time constraint (like 2 hours free), a dollar estimate representing the pressure to move one's vehicle can be approximated, based on the risk of fine and the amount of the fine.)  | 
| mparkcost | Average cost of parking for one day in monthly stalls, amortized over 22 workdays, $2024 dollars.| 
| parkactive | Acres of Active Park, User needs to approximate how many acres of a given park would be in typical active use.  OMSC might want to consider a different continuous size term, like estimated daily visitors, or some similar proxy to make this more consistent across parks.  Example, a park might have 10 acres of green space for walking or 10 acres of baseball fields and the sport fields will likely get more person traffic.  Perhaps the OMSC can develop a guidance document for consistently approximating visitors and use a park visitors value instead of acres. **Alex Proposal - I suggest we treat "active" as a L-M-H variable, so 1,2,3.  Where 1 is a very low use park and 3 is very high use.  For actual space, we use Open Space as the traditional acres input.  For every zone that has a postive acres value, it will have an "active" score of 1, 2, or 3 capture under "parkactive".**| 
| openspaceparkpreserve | Acres of Open Park or Preserve. OMSC should consider if two park acres fields are meaningful and should be kept (and can be maintained) | 
| HOTELRM | Total number of hotel rooms.  Not sure if we want to retain this - might be better to handle in PopSim input, similar to SOABM.  OMSC will need to learn how BAYDAG is using this and what the model does with hotel rooms.  Note that BAYDAG also has fields; budgetroom, economyroom, luxuryroom, midpriceroom, upscaleroom **looking to RSG to help us understand how this field is used and what OMSC options are - if we need to collect this**| 
| effective_acres | Effective acres in the zone - Total Acres minus any acres that can't be used for development.  Effective Acres  | 
| MicroAccessTime | Micro-mobility access time (mins) - typically 5 or 10 for BAYDAG.  Recommend setting all to 10 in OMSC with the exception of dense areas in Metro.  If fully not available, set at 1200.  **To Consider - Design suggested e-scooter and e-bike access time as separate inputs.**  | 
| remoteAVParking | Remote AV parking available in the zone: 0 = Not available, 1 = Available - For now these can all be set to zero.  In the future consider, choosing a zone which is close to PARK and Ride set as 1, everything else set to zero. | 
| terminal_time |  Recommended to assume a value of 1 for all non-CBD zones, and CBD at 2 or more based on parking difficulty. |
| ***Walkability / DevType*** | From the MMM conversation it was flagged that our customers would like the ability to test the idea of complete streets and desirable new multi-use developments (CFA scenarios) different than past MF or less ped friendly land development.  The point being that "intersections" doesn't do enough to help identify what makes an area nice and or safe and walkable.  Ideally we can come up with something like a 0-100 walkability score to use. |

### Thoughts on DevType / Walkability 

US EPA and UD4H's [Smart Location Database Technical Document](https://www.epa.gov/system/files/documents/2023-10/epa_sld_3.0_technicaldocumentationuserguide_may2021_0.pdf) has some interesting ways to think about design.  I (Alex) propose that we use SLDs definition for Pedestrian-Oriented Facilities for intersection count as opposed to all intersections.  Pedestrian-Oriented Facilities are defined as:
  - Any link having a speed of 30mph or less and suitable for walking (like having sidewalks).
  - Any pathway or trail on which automobile travel is not permitted.
  - For all of the above, pedestrians must be permitted on the link
  - For all of the above, controlled access highways, tollways, highway ramps, ferries, parking lot roads, tunnels, and facilities having four or more lanes of travel in a single direction (implied eight lanes bi-directional) are excluded.

With that definition I think we would tally up new intersection counts within 1/2 mile for each MAZ, but this time it would be ped friendly links only and not all intersections.  Then we could review Metro's Dev Type areas and see if there are nice definable boundaries for the future (similar to how they use the all intersection count - but this one would be more sensitive to ped friendly changes, like reducing speed and adding trails).

**Maybe the easiest way forward is to calculate Intersection density for each MAZ the tradition way, and then to also collect this ped-oriented intersection density for each MAZ, and we will then have both variables to consider in estimation.**

It might also be helpful to list out the SLDs definition of walkability, but this is just being listed for knowledge sharing.  It's not being proposed to use this calculation

Walkability Index score = (w/3) + (x/3) + (y/6) + (z/6)

Where: 
  * w = CBG ranked score for intersection density (note - this intersection density has auto-oriented intersections eliminated)
  * x = CBG ranked score for proximity to transit stops 
  * y = CBG ranked score for employment mix 
  * z = CBG ranked score for employment and household mix

### Zonal Fields Calculated Not Input 

The following are zone inputs that are likely needed for estimation but it is assumed these will be calculated by a pre-processor from other inputs and not input by the user directly:
|  Column Name   |    Description  | Notes|
|-|-|-|
| hhs | household size | hhs=total population/ total number of households (hh) | 
| pop | total population | tabulated from household/person inputs | 
| totngqhhs | Total non-group quarters households | tabulated from household/person inputs |
| hhp | total household population (exclude gq pop) | tabulated from household/person inputs | 
| gqpop  | Total group quarters households/population | tabulated from household/person inputs | 
| totInt | Total intersections | In the past this has been total intersections.  For estimation we should calculate and test various versions of this, like only intersections or length of road that are safe and desirable to walking and biking.  Like filtering out high speed high functional class and only totaling miles or intersections from that safe network.  SLD definitions can give some ideas here.  ***This might be able to take the place of the walkability concept/request above.*** | 
| duden | Dwelling unit density | note density should use input effective acres, not total acres| 
| empden | Employment density | note density should use input effective acres, not total acres | 
| popden | Population density | note density should use input effective acres, not total acres | 
| retempden | Retail employment density | note density should use input effective acres, not total acres | 
| PopEmpDenPerMi | Population and employment density per mile | PopEmpDenPerMi is a floating calculation of population plus employment divided by miles and calculated on a ‘floating’ basis for all MAZs within 0.5 miles of the MAZ. It is calculated in a script (run4d) as: (totEmp+totPop)/(totAcres/640. (Empden+ popden)*640= PopEmpDenPerMi | 
| EXTERNAL | If something like this is needed for ABM calculation, it can be calculated by code. | An external station flag; all internal zones left blank, all external = -1 |
| external_work; external_nonwork | if this is needed, it can be tabulated from SWIM input |  Internal zones get a 0 value |
| WLKTIME_BUS | Walking time to local bus (9999 if not available) | Calculated from all-streets network |
| WLKTIME_BRT | (Calculated from all-streets network) Walking time to bus-rapid transit (9999 if not available) | Calculated from all-streets network |
| WLKTIME_LRT | (Calculated from all-streets network) Walking time to light-rail transit (9999 if not available) | Calculated from all-streets network |
| WLKTIME_CR | (Calculated from all-streets network) Walking time to commuter rail (9999 if not available) | Calculated from all-streets network |
| EXPPRK_MNTH | (Calculated) Expected average monthly parking cost from origin to all destinations ($2024 cents) | Calculated |
| EXPPRK_DAY | (Calculated) Expected average daily parking cost from origin to all destinations ($2024 cents) | Calculated |
| EXPPRK_HR | (Calculated) Expected average hourly parking cost from origin to all destinations ($2024 cents) | Calculated |
| PARKAREA |  Parking constrained area code: 1: Constrained parking area (destinations in area have an expected cost and parking location choice model is applied. 2: Buffer area (free parking in area is included in expected cost for destinations in PARKAREA 1, but destinations in area do not have an expected cost and parking location choice model not applied), 3: Not parking constrained or buffer area (free unconstrained parking). | Calculated |

Some additional context can be found in the [write-up performed by RSG as part of the design](Model-Inputs#calculated-fields-in-maz-data-file).

## Network Inputs

***These are rough notes for how the OMSC might need to start think about network development and maintenance to develop the required skims***
  * Highway network - typical highway attributes; speeds, costs, functional class, number of lanes - https://github.com/RSGInc/SOABM/wiki/Networks-and-Zone-Data#link-attributes  ***(note for ODOT, Capacity is currently a look-up table, is the OMSC okay with a look-up table approach, or do we need to plan to have this be a user input.  ODOT pushes for look-up table to reduce user error and create consistency.  Users can still apply unique location adjustments, with an override factor that's defaulted to zero - "CAPADJ")***
  * Some newer attributes to consider; Aux lanes, medians, costs/tolls by time of day
  * Links need a reference code to pull and push information to connected datasets (LRM, XD, maybe OSM way ids), need to consider how to link to 8 MPO network inventory effort that ODOT has contracted to complete.
  * Highway Transport Classes/Users - probably attempt to keep to just the "metro 4" - SOV, HOV, Med Truck, Heavy Truck (although do we need to assign VOTs as their own traveler segmentation)
  * Walking will likely assume travel is viable on all non-access controlled FCs along with multi-use paths.  
  * For multi-use paths, work must be done to ensure that end points of paths are properly linked to the road network (so that walkers/bikers can correctly move from the road network to formal or informal path connections. 
  * Multi-use paths also need careful review of segment breaks.  MAZs may be connected in an automated fashion.  Whether computer or human created MAZ connectors, care needs to be taken to ensure that MAZs have proper access to multi-use paths.  This typically means reviewing node placement (link splits) and ensuring that each MAZ has a close and correct access point to near-by multi-use paths.  Special attention/review should be given to popular (heavily used) paths.
  * For Bike accessibility we can start with Metro's fields further detailed below.  ODOT is desiring to get to a level of stress variable on the network.  The metro variables might be enough to approximate, but further discussion will likely be needed.

## Metro Bike Network Attributes

***These are attributes from Metro's "Bike Cookbook".  They serve as the starting point for how to attribute Oregon's ABM networks.  For more detail, see file - bike_Cookbook_2018_RTP23updates_v0pt8_clean.pdf.***
  * BIKEFAC - Bike Facility Present; 0 = none, 1 = a conventional, striped bike lane, 2 = a protected bike lane or street-level cycle track.  Requires at least some measure of physical separation from adjacent motor vehicle travel lanes for most of its length (e.g. curbs or other vertical elements such as bollards, posts, parked cars, or planters).  3 = bicycle boulevard/neighborhood greenway. DO NOT include bike routes that have only signage and/or “sharrows”.  4 = off-network, paved, regionally significant multi-use path.  DO NOT include localized, discontinuous, or unpaved paths (e.g. park paths) in this designation.
  * TRAFFCAT [0, 1, 2, 3] - These attributes are not intended to be updated with auto network assignment results. Despite the specificity implied by their names, they function as a more generic “local/big/bigger/biggest” categorization (where local/big/bigger/biggest roughly map to AADTs of <5k/10k/20k/30k). Value is irrespective of absence or presence of bike facility. Currently calculated based on capacity and speed profiles. [See Appendix B for derivation.]  ***ODOT note - we should revisit the look up table and see if we can ensure a good approximation to BLTS in the look up table.  Ideally we would rename, re-define this attribute to BLTS - given how close the description is.***
  * SLOPE - calculated average slope over the link segment.  Suggest calculating automatically from local DEM data.
  * Metro's Bike model requests Signalized / stop controlled attribution at nodes.  ODOT's current highway assignment also uses intersection control - two reasons to ensure that nodes "controltype" attribute is properly populated.  First priority is getting signals identified.  Next priority is getting stops properly represented.  Roundabouts would also be good to capture given the state's desire to better represent roundabouts, but there's no current use for this coding (just future plans).

Further questions or issues to work through:
  * FYI - cleaned up coding / attribution, by combining 0/1 flags into single attributes (like 4 separate flag fields being combined into "BIKEFAC").
  * Under BIKEFAC - there's no coding for unpaved / informal park paths.  Are these really a 0 (the same as no bike lane), shouldn't they be coded as something different than a non-bike lane highway?  Maybe this will be captured in a different way - given that they have no traffic conflicts.
  * Bridge spans won't be as meaningful outside of Metro - we will have to find someway to reflect regionally important segments that aren't Metro specific.

## Transit and Park and Ride Representation

OMSC's ABM implementation will want to build on Metro's approach-to-date for transit and park-and-ride network representation.  This currently is a place holder, which will be populated by Metro/OMSC to better describe how transit should be coded and stored for proper assignment and skimming.  While Metro and the OMSC is populating this section, it is important to capture that the ABM is envisioned to have 4-5 skimming periods; EA, AM, MD, PM, EV.  Trip based models likely don't have this level of transit route representation / complexity.  While we are drafting a coding representation approach, we need to ensure we are thinking through how to populate each of the 4-5 skim sets with time-of-day appropriate information.

## Skims

The ABM only indirectly uses network inputs.  The ABM's direct inputs are skims.  Currently the ABM is spec'd to have the 24 hour day broken into 5 assignment/skimming time periods; EA, AM, MD, PM, EV.  The model framework that OMSC is starting from (BAYDAG) has 1760 skims (352 for each of the 5 skimming periods).  OMSC will be actively working to reduce the number of skims needed in the ABM.  The following is the anticipated list of skims for each time period:
  * 15 SOV matrices = 5 skim types (Distance, Reliability, Time, Toll Cost, Distance w/Tolls) x 3 Income VOT sensitivity (High, Medium, Low) 
  * 18 HOV matrices = 6 skim types (Distance, Reliability, Time, Toll Cost, Distance w/Tolls, Distance w/ HOV lanes) x 3 Income VOT sensitivity (High, Medium, Low) ***For both SOV and HOV - do we need distance with tolls? Do we really want to carry around all these HOV skims for a couple miles of OHV lanes in the Metro region?  I would suggest we fully drop the HOV skim set in estimation and it could just be a specialized assignment treatment only.***
  * 9 Truck Matrices = 3 skim types (Distance, Time, Toll Cost) x 3 Income VOT sensitivity (High, Medium, Low) ***We might want to skim trucks differently for aspects like Metro's freight model.  But I can't think why we would be feeding truck skims back to ActivitySim, so I don't believe any of these should be in the ActivitySim skim set.***

***All the skims below still need significant work and thought. Below is just what we are starting from with the BAYDAG setup.***

  * 4 Active Matrices = Bike Logsum, Bike Time, Bike Distance, Walk Time
  * 39 Transit Matrices = 3 vehicle types (Bus, Mix, Premium ~Light Rail) x 14 skim types (Fare, Access, Egress, First Wait Time, Dwell Time, Number of Transfers, Bus In-Vehicle Travel Time (IVTT), Total IVTT, Transfer Wait Time, Transfer Walk Time, Total Walk Time ), where (3 skim types don't apply to Bus, LR IVTT, Exp IVTT, CMR IVTT)) (( 3x14 ) - 3)
  * 78 Park and Ride Matrices = 3 vehicle types (Bus, Mix, Premium ~Light Rail) x 2 directions of travel (inbound / outbound) x 14 skim types (Fare, Access, Egress, First Wait Time, Dwell Time, Number of Transfers, Bus In-Vehicle Travel Time (IVTT), Total IVTT, Transfer Wait Time, Transfer Walk Time, Total Walk Time ), where (3 skim types don't apply to Bus, LR IVTT, Exp IVTT, CMR IVTT)) (( 3x14 ) - 3)
  * 78 Kiss and Ride Matrices = 3 vehicle types (Bus, Mix, Premium ~Light Rail) x 2 directions of travel (inbound / outbound) x 14 skim types (Fare, Access, Egress, First Wait Time, Dwell Time, Number of Transfers, Bus In-Vehicle Travel Time (IVTT), Total IVTT, Transfer Wait Time, Transfer Walk Time, Total Walk Time ), where (3 skim types don't apply to Bus, LR IVTT, Exp IVTT, CMR IVTT)) (( 3x14 ) - 3)
  * 78 Transportation Network Company (TNC) Skims = 3 vehicle types (Bus, Mix, Premium ~Light Rail) x 2 directions of travel (inbound / outbound) x 14 skim types (Fare, Access, Egress, First Wait Time, Dwell Time, Number of Transfers, Bus In-Vehicle Travel Time (IVTT), Total IVTT, Transfer Wait Time, Transfer Walk Time, Total Walk Time ), where (3 skim types don't apply to Bus, LR IVTT, Exp IVTT, CMR IVTT)) (( 3x14 ) - 3)
