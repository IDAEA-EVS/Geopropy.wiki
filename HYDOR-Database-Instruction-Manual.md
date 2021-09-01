***Instruction manual to complete the new tables added to HYDOR Database:***

**change in Borehole_(Sub)Units/Lithology table**

In points that there is a fault in a borehole, Top_Depth and Bottom_Depth have to be equal, and same as the depth of the fault point. the (Sub)Units field have to be chosen as 'fault'.

---
---
**Borehole_Chronopriority**

*prority_number*: (mandatory)

The number that shows the chronological sequence on the geological structures in a way that prority_number equal to one is the oldest structure and the highest prority_number is the newest structure 

*type*: (mandatory)
	
Structures compatible to process in this application are normal, intrusion, fault (diverse forms) and discordancy. For each one the mentioned structure, the table have to be complete in a specific way:

* *normal*
    - top_layer: (mandatory)
    - bottom_layer: (mandatory)
			
* intrusion

- top_layer: leave empty (blank) - (mandatory)
- bottom_layer: choose the unit name - (mandatory)
* fault 

(information have to be completed in fault_table and Borehole_(Sub)Units

>top_layer: leave empty (blank) - (mandatory)
>bottom_layer: leave empty (blank) - (mandatory)

* discordancy

>top_layer: (mandatory)

>bottom_layer: leave empty (blank) - (mandatory)

*preferred_angle*: optional

In case additional information about the angle of a layer needed, program will use this angle (in degree).

---
**fault_table**

*priority_number*:

The priorities available to choose in this table, are marked as fault in Borehole_Chronopriority table. 	

*Borehole_ID*:

Borehole ID of the fault point 

*Elevation*:  

elevation of the fault point

*preferred_angle*: optional

    In case additional information about the angle of a layer needed, program will use this angle (in degrees).

*type*: 

        Have to be set to 'fault'

##############################

**Topo_points**

This table saves the available surface points information

*X*:

        x coordination of the surface point

*Y*:

        y coordination of the surface point

*Z*:

        z coordination of the surface point 

*priority_num*:  optional  

        If just the geolocation data of the point is available, this field have to be empty. If the point is a contact point between 2 geological structures, the priority number (indicated in Borehole_Chronopriority table) of geological layer have to be identified here.   

*Type*:

        Have to be set to 'Topography'

*Polarity*: optional

        In case the point has priority information, the polaroty of the point has be identified.

*Angle*: optional

        In case the point has priority information, if there is a preferred angle for the surface layers and the connection between them, it can be introduced here.