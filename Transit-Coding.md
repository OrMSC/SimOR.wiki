
## Transit Data Elements Stored in Visum

The version file uses the following VISUM network objects to define Transit Service:
1. Nodes – network nodes  
2. Stop Points – Physical transit stops, with no required attributes.  
3. Stop Areas –  There can be multiple stop points per stop area in VISUM.  Stop Areas are the main Visum network object to hold stop attribution and detail.  
4. Stops – Groups of stop areas.  There can be multiple stop areas per stop in VISUM  (stops and stop points allow for improved representation of the transit options available to users, but the model largely focuses on Stop Areas and therefore most coding energy should be put into properly representing stop areas and possibly any stop point detail that exists within a larger stop areas).
5. Lines – Transit lines, with no required attributes for the ABM (but does need to exist to code line routes, which are the key object that the ABM interfaces with).  The available Transport Systems for transit lines are Bus, Commuter Rail, Express Bus, and Light Rail.
6. Line Routes – Transit routes within a named line (like the "Red Line" might have both an inbound and outbound route).
7. Time Profiles – Transit line link run times and stop dwell times.  **update this description after tables below are spelled out**

The following sections describe each of the attributes that need to be defined by the user for each Transit data Element.


### Transit Fields Calculated Not Input 

The following are transit inputs that are calculated by a pre-processor from other inputs and not input by the user directly:

### Node Attributes

| Field             | Description                                          |
|-------------------|------------------------------------------------------|
| brdco               | boarding penalty - **We should provide some description for how this is calculated and what the values represent** |


### Stop Area Attributes

| Field             | Description                                          |
|-------------------|------------------------------------------------------|
| Stop Service Type (4 binary inputs): <ul><li>sa_isbrt<li>sa_isscr</li><li>sa_islrt</li><li>sa_iscrr</li></ul> | Each of these variables are defined as: <ul><li>isbrt - Highest-order service = Bus Rapid Transit (BRT) (mode 'a') <li>isscr - Highest-order service = street car (mode 'e') </li><li>islrt - Highest-order service = light rail (mode 'l') </li><li>iscrr - Highest-order service = commercial rail (mode 'r') </li></ul> |


