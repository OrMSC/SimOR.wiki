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

[TO DO - add images to improve how the users understands and codes BIKEFAC, beyond the text description]

Traffic Category (TRAFFCAT) 

This attribute is intended as a qualitative categorization of motor vehicle traffic “intensity.” It is not labeled as “traffic stress” because it does not account for bicycle facility presence or absence. In the original research, TRAFFCAT was coded based on interpolated AADT volume bins. Over the years, functional class and model capacity/speed crosswalks have been developed. Other specifications are possible but should NOT incorporate BIKEFAC. 

| TRAFFCAT  | City of Portland AADT (sum of travel directions, 2007)  | Functional Class (Portland region, 2010)  | Metro model 1-hr centerline capacity/speed1 (2020)  |
|-----------|---------------------------------------------------------|-------------------------------------------|-----------------------------------------------------|
|     0     | <10,000                                                 | local, residential                        | <1,400 & <=25mph                                    |
|     1     | 10,000 - <20,000                                        | collector, secondary, ramps               | >=1,400 & <=30mph                                   |
|     2     | 20,000 - <30,000                                        | primary arterial                          | >=2,400 & <=35mph                                   |
|     3     | 30,000+                                                 | highway, freeway                          | >=3,600 & any speed                                 |

The above table displays several examples of how to get to 

## General Guidance

An important reminder when creating biking and walking only paths:  
Heavily used access paths are critical network features in properly determining the accessibility to activities and transit by Non-motorized modes.  So care should be taken to ensure that all popular paths are included.  Sources like [Strava's Heat Map](https://www.strava.com/heatmap#9.00/-123.23311/42.45492/blue/all) can be used to help identify keep paths off the vehicle network that need to be added.  Sometimes these paths can be long between roadway connections through wooded parks or along rivers.  So the network coder may be tempted to only draw one long path with two nodes; one at each road connection.  However, when the MAZ connections to the network are created in the ABM run they can only connect to nodes.  If a mile long path has been added that crosses 10 MAZs, only the edge MAZs will have access to that nice non-motorized path if nodes are only placed at the ends.  Long paths need to be broken by nodes at each MAZ that has an access point to the path in order to properly represent accessibility to that path and the greater non-motorized network.