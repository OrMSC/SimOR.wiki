**This is currently straight copied from SOABM - need to update for SimOR**

The primary input for a scenario is the SOABM.ver VISUM master version file.  This file contains the multiple zone systems, all zonal attributes, the highway network, and the transit network.  Note that all dollar inputs are in $2010. 
The version file uses the following VISUM network objects:
1. Nodes – network nodes, with the attributes required in [Node Attributes](Networks-and-Zone-Data#node-attributes).
2. Main Nodes - network nodes representing intersections at arterials coded as one-way streets. See [Auto Network Coding](https://github.com/RSGInc/SOABM/wiki/auto-Network-Coding) for details.
3. Links – network links, with the attributes required in [Link Attributes](Networks-and-Zone-Data#link-attributes). See [VDF Definition](https://github.com/RSGInc/SOABM/wiki/soabm-volume-delay-function-definition) for how link attributes are used in the volume-delay function. 
4. Turns – network turns, with no required attributes except for setting TSysSet=empty for prohibited turns.
5. Zones – TAZS, with the attributes required in [TAZ (ZONE) Attributes](Networks-and-Zone-Data#taz-zone-attributes).  TAZs in ABM are only used for auto skims and assignment and therefore do not contain land use data.  External TAZs are numbered 1-99 and internal TAZs are 100+.  Note that MAZ's are smaller than TAZs, but are stored in Main Zones instead of zones because MAZs don't require connectors, and TAZs do.
6. Connectors – TAZ connectors, with TSySet and t0 (initial travel time) set.  Only TAZ (auto) connectors are coded in the input file.  The VISUM Python procedures code the MAZ and TAP connectors.  **Make sure to code nodes along walk and bike paths so MAZ connectors can be built.**
7. Main Zones – MAZs, with the attributes required to run the ABM are stored in [Mainzone (MAZ) Attributes](Networks-and-Zone-Data#Mainzone-maz-attributes).  The ABM generates all trips to and from MAZs, which requires all land use data to be coded at the MAZ level as well, additional information can be found on the [Editing Land Use](https://github.com/RSGInc/SOABM/wiki/Editing-Land-Use-Data) page.  The MainZone SEQMAZ field is calculated within the ABM run and is the MAZ identifying field exported to OR-RAMP as the MAZ ID due to a coding requirement in CT-RAMP where zone numbers need to be sequential.  Therefore, the SEQMAZs must be numbered from 1 to X, with X equal to the number of MAZs, which is again handled internally within the code.  The MainZone TAZ field is export to OR-RAMP as the MAZ’s TAZ.  There are no external MAZs.  The MAZ polygon needs to be drawn since the VISUM calculated attribute AreaMi2 is used for the MAZ area for the density measures.  
8. Stop Points – Physical transit stops, with no required attributes.
9. Stop Areas – TAPs, with the attribute required in [TAP (STOPAREA) Attributes](Networks-and-Zone-Data#tap-stoparea-attributes).  The Stop area ID is used as the TAP ID in OR-RAMP.  There can be multiple stop points per stop area in VISUM, but this is currently not the case since the network was imported from Google transit.  
10. Stops – Groups of stop areas.  There can be multiple stop areas per stop in VISUM, but this is currently not the case since the network was imported from Google transit.
11. Lines – Transit lines, with no required attributes.  The line name is currently set to the Google transit operator and route number.  The available Transport Systems for transit lines are Bus, Commuter Rail, Express Bus, and Light Rail.
12. Line Routes – Transit lines, with a headway attribute for each time period [Lineroute Attributes](Networks-and-Zone-Data#lineroute-attributes).  The headway needs to be coded in seconds.  If the line is not available in a time period, then set the headway to a very large number such as 99999.  Line routes code the sequence of links and stop points for each line.  The lines are currently coded as round trip line routes due to the Google transit import.  Line routes can be coded by direction if desired. See [Transit Network Coding](transit-network-coding) for more details on transit network coding.
13. Time Profiles – Transit line link run times and stop dwell times.  The transit line run and dwell times are updated after highway assignment using the VISUM procedure – Set Run and Dwell Times.  Even though Google transit schedules were loaded into the version file in order to calculate headways, they are not used in the model.
14. Network –  Each version file has a master Network object that all network objects inherit from.  The ABM network has a [link capacity time-of-day factor](https://github.com/RSGInc/SOABM/wiki/Networks-and-Zone-Data#time-of-day-periods-and-link-capacities) for calculating time period specific link capacities from the input link attribute one-hour capacity.  

### Node Attributes

| Field             | Description                                                                                                                                                                                                    |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| No                | Link number, managed by VISUM.                                                                                                                                                                                  |
| Xcoord            | X coordinate of the node                                                                                                                                                                                                      |
| Ycoord            | Y coordinate of the node
| ControlType       | The type of Control at the Intersection, available options:
|                   | unknown - this is the default setting and is used for all local intersections and shaping nodes. The large majority of nodes are left as unknown.
|                   | Uncontrolled - currently uncontrolled is used in a similar way as unknown, but ideally the network would be cleaned to a point where the Uncontrolled label was only used for intersection known to have no control (so the default should remain unknown, unless the intersection is specifically uncontrolled.
|                   | Two-way stop - the user needs to ensure that the major flow is properly set (see [VDF Network Coding](https://github.com/RSGInc/SOABM/wiki/auto-network-coding) for more details).
|                   | Two-way yield - currently very few exist on the network.  Only use in known locations of a yield sign.  As with Two-way stops, the major flow needs to be reviewed and properly set.
|                   | Signalized - all signalized intersections need to be coded properly, with the major flow reviewed and a number of other details as specified in [VDF Network Coding](https://github.com/RSGInc/SOABM/wiki/auto-network-coding). 
|                   | All-way stop - All-way stops should be captured, no other additional detail is needed at all-way stops. Currently coded for collectors and above.
|                   | Roundabout - currently not used, but it's hoped that roundabouts will get a unique congestion treatment with further development.  So the intersections with roundabout should be faithfully coded.  Roundabouts drawn with more than one node should be aggregated using a main node.
|                   | Note that all controlled intersections drawn with more than one node should be aggregated using a main node (see [VDF Network Coding](https://github.com/RSGInc/SOABM/wiki/auto-network-coding) for more details).                                                                                                                                                                             

### Link Attributes

| Field             | Description |
|-------------------|----------------------------------------------------------------------------------|
| No                | Link number, managed by VISUM.  |
| FromNodeNo        | From node  |
| ToNodeNo          | To node |
| TypeNo            | Link type.  VISUM uses TypeNo to index into the VDF lookup grid in the procedures settings.  During the VDF data prep step, the TypeNo is set equal to the PlanNo (facility type) since there is a separate VDF configuration by facility type.  Therefore, this field is updated by the ABM process and should not be set by the user. Each VDF configuration makes use of the one [VDF](https://github.com/RSGInc/SOABM/wiki/soabm-volume-delay-function-definition) DLL developed for this ABM.   |
| TSysSet           | Allowed transport systems (i.e. modes, transit systems descriptions are found [here](transit-network-coding#transit-transportation-systems)):    |
|                   | SOV         = Single-occupant non-toll vehicle |                
|                   | SOVToll     = Single-occupant toll vehicle  |                                                                                                                                                                                            
|                   | HOV2        = High-occupant 2 person non-toll vehicle | 
|                   | HOV2Toll    = High-occupant 2 person toll vehicle  |               
|                   | HOV3        = High-occupant 3+ person non-toll vehicle |
|                   | HOV3Toll    = High-occupant 3+ person toll vehicle  | 
|                   | Truck       = All Trucks (note - the truck mode can be tolled in assignment, on the network, but the tolls will not impact destination choice or mode switching).  |                                                                                                                                                                                                                                                                                                                                                                                
|                   | Bike*        = Bike mode allowed |
|                   | Walk*        = Walk mode allowed  |                                                                                                                                                                                                   
|                   | It should be noted that CT-RAMP uses TSysySet to create bike and pedestrian networks. Bike and walking is only allowed where TSysSet is coded for those modes.  See the [Non-Motorized](https://github.com/RSGInc/SOABM/wiki/non-motorized-network-coding) page for additional information. |
| Length            | Link length in miles                                                                                                                                                                                           |
| V0PrT             | Free flow speed                                                                                                                                                                                                |
| CapPrT     | Link Sectional Capacity (across all lanes). There are a number of fairly complex internal steps and aspects that go into the [ABM's VDF](soabm-volume-delay-function-definition).  Therefore Capacity is not a simple user input like in most static assignment models; instead capacity is derived from a number of inputs.  To help the user assess bottlenecks the minimum capacity (the minimum value where both mid-link and intersection approach capacities are considered) is stored for the given assignment period as one of the final model steps.  This results in the user having access to an informative capacity value and resulting volume to capacity ratio in the final Visum version files.  This resulting capacity is stored in CapPrT, which allows for the internally calculated VolCapRatio fields in Visum to be populated properly.  Therefore, capacity cannot be coded by the user as it is calculated and updated during the model run.                                                                                                                                                                                             |
| PlanNo            | Facility type                                                                                                                                                                                                  |
|                   | 1=Interstate                                                                                                                                                                                                   |
|                   | 3=Principal Arterial                                                                                                                                                                                           |
|                   | 4=Minor Arterial                                                                                                                                                                                               |
|                   | 5=Major Collector                                                                                                                                                                                              |
|                   | 6=Minor Collector                                                                                                                                                                                              |
|                   | 7=Local Road                                                                                                                                                                                                   |
|                   | 30=Ramp                                                                                                                                                                                                        |
| Toll_PrTSys(DSEG) | Toll for each demand segment in $2010 dollars. See extra [Note](Networks-and-Zone-Data#toll-coding-context) on how to code Tolls below.                                        |
| NumLanes          | Number of lanes.                                                                                                                                                       |
| AUX_LANES         | Number of auxiliary lanes on freeways. Auxiliary lanes are used in the link capacity calculation, see [VDF](https://github.com/RSGInc/SOABM/wiki/soabm-volume-delay-function-definition).                                                                                                                                                                                   |
| MEDIAN            | Type of median, to be coded by user. Median is used in the link capacity calculation, see [VDF](https://github.com/RSGInc/SOABM/wiki/soabm-volume-delay-function-definition).
|                   | 0 = No-Median/Outside the TAZ boundaries                                                                                                                                                                     |
|                   | 1 = Raised Median                                                                                                                                                                                              |
|                   | 2 = Striped Median                                                                                                                                                                                             |
|                   | 3 = Two-way left turn lane (TWLTL)                                                                                                                                                                                                      |
|                   | Note that all roadways with a physically coded median (i.e separate nodes and one-way vehicle links for each direction) are coded as MEDIAN = 0.                                                             |
| PROGRESSION_FACTOR | Set between a value of 0.5 and 1.2, default is 1.  A value of 0.5 indicates a corridor where the signals are so well coordinated that the [Uncongested Signal Delay](https://github.com/RSGInc/SOABM/wiki/soabm-volume-delay-function-definition) (the delay imposed by the fact that there is an at grade crossing) is cut in half. 1 represents the average condition - isolated signals with no coordination.  1.2 would be a corridor so badly timed that the signals were adding 20% more delay to the system beyond the baseline condition of an isolated signal.    |
|  MID_LINK_CAP_ADJ |  This value is a setting to allow the user to add local knowledge and judgement to the network.  The default value is 0.  A value of zero means no adjustment and the capacity is calculated using the input vdf_lookup_table.csv.  A value greater than zero for specific links is subtracted from the value assigned by the lookup table.  The capacity adjustment should never be over 500 for a given link.  |
| [TOD]_Speed       | TomTom speed by time-of-day, used for initial skimming. If set to 0, the speed will be calculated by VISUM scripts based on the linkSpeeds.csv input table.  Users should consider setting to zero in all future year scenarios.                                                                                                                    |
| Lanes_[TOD]       | Lanes by time-of-day, which is set equal to NUMLANES by the time-of-day TAZ skimming and assignment procedures.  This attribute does not need to be edited by the user.  The code does not currently allow for the number of lanes to change throughout the day, but these fields were kept so that the functionality of having a different number of lanes by period could be quickly added back in. |
| FFSPEED           | Used to store and get V0PrT since V0PrT is overwritten by the initial TomTom speed skimming procedures. Cannot be coded by the user as it is updated during the model run.                                                                                                     |
| Speed[Day]        | TomTom historic speed data. Does not need to be coded by user. Documentation field.                                                                                                                                                                                     |
| AddVal1,2,3       | Used for internal calculations. Does not need to be coded by user.  |    
| AUTO_COST       | An internal calculation field for TAZ assignment in the ABM to hold distance and toll time penalties for the auto mode. Does not need to be coded by user.  | 
| TRUCK_COST       | An internal calculation field for TAZ assignment in the ABM to hold distance and toll time penalties for the truck mode. Does not need to be coded by user.  |      

## Background to the Auto Network for the ABM

Editing networks requires an understanding of the model inputs as described on the [Networks and Zone Data](Networks-and-Zone-Data) page. You should familiarize yourself with the various elements that make up the network before editing. You should also be familiar with network editing in VISUM before attempting to modify the network.

Typically network editing involves adding, deleting, or modifying nodes and links. Whenever you add, delete, or modify a link, you need to make sure that all of the required values in the [Link Attributes](Networks-and-Zone-Data#link-attributes) table are populated.

Unlike a traditional trip-based model, which has one zone system, the ABM has three zone systems. Since VISUM’s network data model only supports one zone system for skimming and assignment, the VISUM Zones need to be changed on-the-fly from TAZs to MAZs or TAPs. This means that each version file created during the model run may have a different set of zones and connectors depending on the purpose. Thus, it is important to always start with the input master version file when making editing since it contains all three zone systems. **The VISUM Zones are TAZs, the VISUM MainZones are MAZs, and the VISUM StopAreas are TAPs**.

The ABM model network is based off a NAVTEQ network that includes local and in some locations even private roads. Therefore, given the overall scale of the model network, all manual network coding is only performed for roadways and intersections containing at least a collector classification street or greater (arterial, ramp, interstate).

## Introduction to Coding VDF Specific Detail

The following specific link attributes must be coded onto the network for the volume-delay function (VDF) works properly:

 - FromNodeNo: The "from" node
 - ToNodeNo: The "to" node
 - TypeNo: The VDF link type (set by the code, not the user)
 - TSysSet: Allowed transportation system modes
 - FFSPEED: Free-flow speed (internal calculation field set by the code, not the user)
 - PlanNo: Link facility type
 - Toll_PrTSys(DSEG): The toll for each demand segment in $2010 dollars (typically 0)
 - NumLanes: The number of through or mid-block lanes
 - AUX_LANES: The number of auxiliary lanes on freeways 
 - MEDIAN: Type of median

In addition to link attributes, a number of intersection (node) attributes must be reviewed and properly coded in order to properly capture intersection capacities.  Please see [Intersection Coding](https://github.com/RSGInc/SOABM/wiki/Auto-Network-Coding#intersection-coding) below for specific details.  For additional information on how the VDF is calculating delay, please see the [VDF Definition](https://github.com/RSGInc/SOABM/wiki/soabm-volume-delay-function-definition) page.

The following section describes how to code various aspects of the auto network.

## Link Attributes

### Median Type

“MEDIAN” should be populated with an integer between 0 and 3, indicating the following treatments:
 	- 0 = No Median
 	- 1 = Raised Median (Jersey Barrier, curb, or raised pavement area)
 	- 2 = Striped Median (Hatched painted median shadow, etc.)
 	- 3 = Two-Way-Left Turn Lane (TWLTL)

Currently, the volume-delay function does not differentiate between the different median treatments; it only matters whether there is a median or not.

Examples of each of the four median treatments are shown below.

![](wiki_images/medianTypes.jpg)

### Auxiliary Lanes

“AUX_LANES” should be populated with an integer representing the number of auxiliary lanes along a freeway segment. Note that the auxiliary lanes should not be included in the Visum “Lanes” attribute, but only in the “AUX_LANES” attribute. An example of a freeway auxiliary lane is shown below. Note that there are no auxiliary lanes in the base-year SOABM auto network.

![](wiki_images/auxlane.jpg)

## Intersection Coding

Intersection edits focus on the Node and Turns Visum network elements. The following four VDF attributes should be coded at the intersections (nodes or main nodes) for all intersections that include a minimum collector classification or higher:
 - Intersection control type
 - Direction of free flow or major movement (unsignalized intersections or two-way stop only)
 - Lane lengths (signalized intersections only)
 - Intersection Configurations (signalized intersections only)

In addition, some intersections require special attention due to separated through links. These intersections are addressed with [Main Nodes](https://github.com/RSGInc/SOABM/wiki/Auto-Network-Coding#main-nodes), as discussed in a following section.

### Intersection Control Type

Intersection control type can be identified from base-year Google Earth aerial imagery or based on traffic engineering judgment for future facilities. The following types of intersection control are coded on the Visum node “ControlType” attribute:

 - Signalized
 - All-way stop
 - Two-way stop
 - Two-way yield
 - Roundabout
 - Uncontrolled
 - Unknown (default)

The figure below shows examples of each type of control used in the ABM network.

![](wiki_images/intersectionControlTypes.jpg)


### Direction of Free Flow or Major Movement

For all signalized, two-way stop controlled, two-way yield controlled intersections, the free flow or major movement must be coded to correctly represent the correct traffic control condition. The free flow direction is coded using the “Major Flow Manually” tool in the Visum Junction Editor. The figure below shows how to use the “Major Flow Manually” too to code the free-flow movement correctly at a two-way stop controlled intersection.

![](wiki_images/freeFlowDirectionCoding.jpg)

### Signalized Intersection Turn Lanes and Storage Lengths

Signalized intersections require additional network detail, including auxiliary turn lanes and storage lengths. The lane data is coded into the turn attributes from the junction editor, which is opened by double-clicking on the target node while in editing mode. The figure below shows an example how to code additional lanes and lane lengths at an intersection using the junction editor.

![](wiki_images/SignInterAuxLaneCoding.jpg)

### Intersection Configuration

In additional to turn lanes and storage lengths, the ABM model requires all signalized intersections to have the correct allowed movements. The allowed movements for a specific lane can be visualized for editing with the following steps:

1.	Open junction editor for the target intersection (node)
2.	Click on the “Geometry” tab of the junction editor viewer (this typically opens in a separate view from the junction editor itself)
3.	Click on the “Lane turns” tab within the junction editor window (see figure below)
4.	Click on the “Mark leg” button (the pink square) on the approach leg where you wish to edit
5.	Visualize the allowed movements for a specific lane by clicking on the “Mark movement” button (white box, turns yellow when active for editing)
6.	Use the “x” button to close and the “+” button to open an allowed movement. 

All movements are allowed by default when they do not conflict with another allowed movement on their approach leg. A dashed line represents a closed movement, and a solid line represents an open movement. When opening and closing allowed movements, be cautious of which buttons are associated with each movement. Zoom in on the movements for better visualization. Note that by default the network should be set to close U-turns when editing. 

![](wiki_images/allowedMovementEx.jpg)

### Main Nodes

In several locations throughout the ABM network, links are separated by direction at intersections. This situation typically occurs on major arterials with raised medians. In these locations, the Visum “Main Node” network elements are used to consolidate the signalized intersections to the appropriate movements required for the VDF functions. The figure below shows an example of how to apply a main node to an intersection with links separated by direction of traffic flow.

![](wiki_images/mainNodeEx.jpg)

Overall, Main Node coding should follow the same guidelines as outlined for regular node intersections, using the Visum “ControlType” attribute to indicated signalized intersections, and adding turn lanes and modifying movements in the Main Node junction editor. However, Main Nodes do have added complexity. Some key editing guidelines include:
 
 - Only include nodes directly associated with intersection movements within the Main Node boundary. Accidentally including any nodes that simply split links (shaping nodes) will prevent correct movement editing and result display after the run.
 - Make sure that the control type is set to “unknown” for all nodes within the Main Node boundary. Only the Main Node is assigned the field control type (Signalized, Two-way Stop, etc.)
 - U-turn movement are typically allowed by default for a main node on all approaches with multiple links. Unless the intersection allows for U-turns in real life, these allowed movements should be closed.

More detail on “Main Node” editing can be found in Section 15.20 (pages 1208 – 1231) of the PTV Visum 18 – Manual. 

## Checking your edits

After editing the auto or non-motorized network, it is a good idea to check network connectivity. To do so, run the following steps:

1. Go to Calculate + Network Check
2. Unclick all the procedure except for Check network consistency between “All zones” for each transport system edited
3. Run the procedure
4. Click the ! to review the errors (i.e. OD pairs that are not connected)
5. Close Calculate + Network Check
6. Go To Graphics + Shortest Path Search ([Network Shortest Path Search Check](Other#network-shortest-path-search-check))
7. Try to find a shortest path for the transport system edited for an OD pair that is not connected.  Use distance for walk and bike and t0 for auto modes.
8. Work from the origin zone or destination zone toward the other end of the trip to find the unconnected links, turns, or nodes.
9. Repair the connection and repeat until all OD pairs are connected.

### Network Shortest Path Search Check
![](wiki_images/figure27.jpg)

The highway network is shown in below, with a detailed view of Medford and Grants Pass also shown.  

![](wiki_images/figure9.jpg)
VISUM HIGHWAY NETWORK

![](wiki_images/figure10.jpg)
MEDFORD HIGHWAY NETWORK

![](wiki_images/figure11.jpg)
GRANTS PASS HIGHWAY NETWORK