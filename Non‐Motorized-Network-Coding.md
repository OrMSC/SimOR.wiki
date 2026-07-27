## Overview
The non-motorized network is managed in the VISUM network.  The Bike and Walk transport systems are used for generating bike and walk network impedances and assigning Bike and Walk demand.  The TransitWalk transport system is used for walk access to transit. 

**It's important to remember (for all modes) that just because a link traverses a zone does not mean that the zone has access to that link.  In the past this issue has cropped up on long bike or walk paths through parks, that have nodes at the starting and end points where the path crosses the auto network, but misses mid-point nodes at neighborhood connections.  The modeler must remember to break non-motorized links at connection points.  Similar to how motorized links are split (nodes added) at major driveway or access points.**

## Walk Mode Coding

In order to code a link for walk, set the TSysSet to include **Walk**.  The walk distance between MAZs is calculated using link length.  Link walk time is calculated using the user defined walk speed in the properties file.  

Walk access/egress to transit is modeled with the TransitWalk transport system, which is available to the Transit mode when generating skims and assigning trips.

## Bike Mode Coding

Bike coding is much more complex than walk coding.  Similar to walk coding, in order to code a link for bike, set the TSysSet to include **Bike**. The TSysSet must include Bike for all link segments where bike is allowed (a user would likely start by allowing bike everywhere and then remove bike where restricted, such as interstate ramps), and in addition to TSysSet, the user must also populate the network with several other fields, described in the following sections.

### Node Attribution

Bike coding relies on identifying signals.  Signals are stored and flagged in Visum under the "ControlType" field.  This field is commonly populated for general network inventory storage as well as improved representation of network congestion due to motorized traffic.  In addition, the bike model requires identifying signal locations at the node level.  The signals are identified through the ControlType field.  The code (and automated model processes and procedures) translate this field into a Boolean field labeled "SIGNAL" where 1 is a node with a signal, and 0 are all other node types.

Note, in complex networks that use main nodes to represent larger intersections, special logic may be needed to properly represent main nodes and later main turns.

### Link Attribution

| Attribute             | Type   | Values                                                                                                       | Comment                                                                                                      |
|-----------------------|--------|--------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| BIKEFAC               | Str    | LANE  BLVD  PROT  PATH                                                                                       | Defined on or off-street bicycle-specific facility. See specific notes below.                                |
| BIKEOPEN              | Int    | 0 = no  1 = yes                                                                                              | Open to bikes. Note: even closed links will affect bike utilities via traffic impacts on turning movements.  |
| RIVCROSS              | Int    | 0 = no  1 = yes                                                                                              | Single link in each direction defining major river crossing bridge central span                              |
| TRAFFCAT              | Int    | 0 = low traffic impact   1 = moderate traffic impact  2 = high traffic impact  3 = very high traffic impact  | Largely automated based on other variables but may be overridden. See specific notes below.                  |
| UPSLOPECAT            | Float  | 0 = <2% upslope  1 = 2-4% upslope  2 = 4-6% upslope  3 = 6%+ upslope                                         | Calculated as average over regular intervals along link, NOT between start/end nodes (script available)      |
| [STOP, optional]      | Int    | 0 = no  1 = yes                                                                                              | Stop sign applies to link at end node.                                                                       |
| [ELEVATED, optional]  | Int    | 0 = no  1 = yes                                                                                              | Flag for any link elevated above ground. Used only for road slope calculations.                              |

#### Bike Facility (BIKEFAC)

[TO DO - add images to improve how the users understands and codes BIKEFAC, beyond the text description]

#### Traffic Category (TRAFFCAT) 

This attribute is intended as a qualitative categorization of motor vehicle traffic “intensity.” It is not labeled as “traffic stress” because it does not account for bicycle facility presence or absence. In the original research, TRAFFCAT was coded based on interpolated AADT volume bins. Over the years, functional class and model capacity/speed crosswalks have been developed. Other specifications are possible but should NOT incorporate BIKEFAC. 

| TRAFFCAT  | City of Portland AADT (sum of travel directions, 2007)  | Functional Class (Portland region, 2010)  | Metro model 1-hr centerline capacity/speed1 (2020)  |
|-----------|---------------------------------------------------------|-------------------------------------------|-----------------------------------------------------|
|     0     | <10,000                                                 | local, residential                        | <1,400 & <=25mph                                    |
|     1     | 10,000 - <20,000                                        | collector, secondary, ramps               | >=1,400 & <=30mph                                   |
|     2     | 20,000 - <30,000                                        | primary arterial                          | >=2,400 & <=35mph                                   |
|     3     | 30,000+                                                 | highway, freeway                          | >=3,600 & any speed                                 |

The above table displays several examples of how to TRAFFCAT has been approached in the Metro region.  In addition to those approaches, ODOT uses the following methodology (noting that ODOT covers areas with much less traffic than the Metro region):

TRAFFCAT 0 = would include any path off street (no volume), and 25 mph (or lower) residential / local streets (can include collector if posted 25 or lower).
TRAFFCAT 1 = collectors, up to 30 mph
TRAFFCAT 2 = arterials 35 mph and below
TRAFFCAT 3 = any speed posted above 35 mph

#### River Crossing (RIVCROSS)

In the original research, major river crossings (defined as crossing the Willamette or Columbia River) were found to amplify the impacts of separation from vehicle traffic. At the time, all major crossings were fairly long (1/4 mi or more) and were either non-motorized only or had substantial motor vehicle traffic volumes; thus, the only attribute that mattered was BIKEFAC to determine the secondary river crossing utility terms. To generalize this coding, it is suggested to use the combination of BIKEFAC and TRAFFCAT, mainly to identify low-traffic volume, shared crossings. It is up to the analyst to classify a bridge as a “major river crossing.”  Major crossing in terms of bike traffic, meaning classifying a bridge as a major crossing will increase the amount of bike traffic assigned.

#### Upward Slope (UPSLOPECAT)  

This is a mostly automated variable. A Python script segments links into standard-length segments (10m) and averages the upslope along them (downward slope was not found to be a significant route choice factor in the original research). The script accepts a local, high-resolution DEM and can fall back to a National Elevation Dataset (NED, USGS) DEM where coverage is incomplete. Users will want to carefully check key areas of abrupt elevation change or along elevated or buried structures and override if necessary. An optional ELEVATED attribute automatically ignores slopes along those links. 

[To Do - Metro to post the script in the repo. Also note that ODOT has a similar scripted process for this field, so we as the OMSC should agree on one method and post it]

### Secondary Link Attribution

Secondary attributes are calculated via various procedures and scripts. They inform the pathfinding and utility calculation procedures.

| Attribute   | Type  | Values                                                                                                                           | Comment                                                                    |
|-------------|-------|----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| BIKEFACTYP  | Str   | 0 = off-street or fully grade separated  1 = on-street dedicated bike facility  2 = no dedicated bike facility (incl. sharrows)  | Referenced by pathfinder only                                              |
| TRAFFMIX    | Int   | 0 = none, low  1 = moderate  2 = high  3 = very high                                                                             | Mixed traffic exposure, defined by combination of TRAFFCAT and BIKEFACTYP  |
| BRGTYP      | Int   | 0 = fully separated or low traffic  1 = dedicated facility but no grade separation  2 = no dedicated bicycle facility            | Major river crossing (bridge) bicycle facility types                       |

### Turn Attribution

| Attribute  | Type  | Values                                                                                                                                                        | Comment                                                     |
|------------|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| ISTURN     | Str   | 0 = no  1 = yes (left or right)                                                                                                                               | Calculated based on angle                                   |
| USLT       | Int   | 0 = no  1 = left turn across moderate traffic  2 = left turn across high or very high traffic                                                                 | Unsignalized left turn across traffic                       |
| SIGDELAY   | Int   | 0 = no  1 = thru or left turn at signal                                                                                                                       | Signal delay proxy                                          |
| USCR       | Int   | 0 = no  1 = right turn, moderate or greater cross traffic  2 = thru or left turn, moderate cross traffic  3 = thru or left turn, high or very high traffic    | Unsignalized crossings (additive with USLT for left turns)  |

## Steps to Export Tables for Bike Skims

The bike network data is stored in Visum, however the bike skimming procedures occurs externally in python.  To supply that python skimming tool with the correct data, a series of procedural steps needs to be completed to export the data needed

## Path Finding Algorithm

Links [Length in Miles]

Length + 

Length * 0.5 * BIKEFACTYP +	[0=path, 1=lane/blvd/prot, 2=none] 

Length * 0.3 * TRAFFMIX==1 +	[dummy] 

Length * 1.5 * TRAFFMIX==2 +	[dummy] 

Length * 3.0 * TRAFFMIX==3	[dummy] 

Turns [Turn penalty is equivalent to 50 feet]

0.01 * ISTURN		[0=through, 1=left/right] 

## Network Utility Expression

Links 

-3.11 * BRGTYP==2 + 

-1.30 * BRGTYP==1 + 

  1.03 * Proportion with BIKEFAC==’BLVD’ + 

  1.03 * Proportion on BIKEFAC==’PROT’ + 

  1.57 * Proportion on BIKEFAC=’PATH’ + 

-2.85 * Proportion with UPSLOPECAT==1 + 

-7.11 * Proportion with UPSLOPECAT==2 + 

-13.0 * Proportion with UPSLOPECAT==3 + 

[-2.82(C) | -1.05(NC)] * Proportion with TRAFFMIX==1 + 

[-7.88(C) | -4.51(NC)] * Proportion with TRAFFMIX==2 + 

[-18.89(C) | -10.3(NC)] * Proportion with TRAFFMIX==3 + 

[-8.98(C) | -5.22(NC)] * Ln(Distance + 1) 

Turns 

-.782 * USLT==1 per mile + 

-1.87 * USLT==2 per mile + 

-.186 * SIGDELAY per mile + 

[-.0483 * STOP==1 per mile] +	 [considered optional] 

-.371 * ISTURN==1 per mile + 

-.338 * USCV==1 per mile + 

-.516 * USCV==2 per mile + 

-2.51 * USCV==3 per mile 


## General Guidance

An important reminder when creating biking and walking only paths:  
Heavily used access paths are critical network features in properly determining the accessibility to activities and transit by Non-motorized modes.  So care should be taken to ensure that all popular paths are included.  Sources like [Strava's Heat Map](https://www.strava.com/heatmap#9.00/-123.23311/42.45492/blue/all) can be used to help identify keep paths off the vehicle network that need to be added.  Sometimes these paths can be long between roadway connections through wooded parks or along rivers.  So the network coder may be tempted to only draw one long path with two nodes; one at each road connection.  However, when the MAZ connections to the network are created in the ABM run they can only connect to nodes.  If a mile long path has been added that crosses 10 MAZs, only the edge MAZs will have access to that nice non-motorized path if nodes are only placed at the ends.  Long paths need to be broken by nodes at each MAZ that has an access point to the path in order to properly represent accessibility to that path and the greater non-motorized network.