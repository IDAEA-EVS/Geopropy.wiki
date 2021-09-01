**Geopropy Instruction Manual**

*cross_section* method generates geological cross sections in 3D in 3 stages based on the available data
the X coordination of boreholes have to be increasing.

---
---
# **cross_section variables**

**18 variables:**

*Database_dir* 

A string to define Hydor geodatabase direction (.mdb) 

---
*boretemp*

A python list contains borehole ids

---
*Lithology_table*

Table in database that corresponds to geological units in boreholes        

---
*box_bottom_rate*

1.1 (default) optional

---
*bottomlength*

15 (default) optional

---
*predefined_angle_degree*

45 in degrees (default) optional

---
*Merge_Layers*

{False(default),True} optional

---
*bottom_box_type*

{'normalbottombox' (default),'ratiobottombox'} optional

---
*xshifter*

0.5 (default) optional --Shift borehoel x coordination in case it is same as previous borehole by xshifter amount.

---
*yshifter*

0.5 (default) optional --Shift borehoel y coordination in case it is same as previous borehole by yshifter amount.

---
*epsbn_ratio*

0.05 (default) optional --A ratio based on borehole distance for 3D to 2D convertion of the points in boundary of the cross section.  

---
*eps_ratio*

0.01 (default) optional --A ratio based on borehole distance for 3D to 2D convertion of the points everywhere except in boundary of the cross section.

---
*ExtendLine_edit_distance*

5 (default) optional --The maximum distance a line segment can be extended to an intersecting feature.

Refer to arcpy.ExtendLine_edit function for more info.

---
*TrimLine_edit_dangle_length*


2 (default) optional --Line segments that are shorter than the specified Dangle Length and do not touch another line at both endpoints (dangles) will be trimmed.

Refer to arcpy.TrimLine_edit function for more info.

---
*Integrate_management_distance*

0.01 (default) optional --The distance that determines the range in which feature vertices are made coincident. To minimize undesired movement of vertices, the x,ytolerance should be fairly small.

Refer to arcpy.Integrate_management function for more info

---
*del_x*

10 (default) optional -- The radius in X axis to project surface point to 3D cross sections

---
*del_y*

10 (default) optional -- The radius in Y axis to project surface point to 3D cross sections

---
*smooth_2d*

False (default) optional --if true, a smoothed version of 2d cross section will be generated 

---
*gen_polygons*

True (default) optional --if false, the procedure stops after generating 3d lines! This means 2D cross section is not gonna be generated.

---
*developer_mode*

True (default) optional --if false, the error handling is more general and with less details        

