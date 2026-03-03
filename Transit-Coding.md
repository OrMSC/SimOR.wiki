
## Transit Data Elements Stored in Visum

The primary input for a scenario is the VISUM master version file.  This file contains the multiple zone systems, all zonal attributes, the highway network, the transit network, and multimodal network attributes (and paths).  **Note that all dollar inputs are in $2025.** 
The version file uses the following VISUM network objects:
1. Nodes – network nodes  
2. Stop Points – Physical transit stops, with no required attributes.  
3. Stop Areas –  There can be multiple stop points per stop area in VISUM.  Stop Areas are the main Visum network object to hold stop attribution and detail.  
4. Stops – Groups of stop areas.  There can be multiple stop areas per stop in VISUM  (stops and stop points allow for improved representation of the transit options available to users, but the model largely focuses on Stop Areas and therefore most coding energy should be put into properly representing stop areas and possibly any stop point detail that exists within a larger stop areas).
5. Lines – Transit lines, with no required attributes for the ABM (but does need to exist to code line routes, which are the key object that the ABM interfaces with).  The available Transport Systems for transit lines are Bus, Commuter Rail, Express Bus, and Light Rail.
6. Line Routes – Transit routes within a named line (like the "Red Line" might have both an inbound and outbound route).
7. Time Profiles – Transit line link run times and stop dwell times.  **update this description after tables below are spelled out**

The following sections describe each of the attributes that need to be defined for each Transit data Element.