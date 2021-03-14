## Pre-conditions

* You are creating or modifying a library (see [[How to create or modify a library stored on the GLPI repository]])
* You have access to (a copy of) the GLPI DB schema and you know the table name, its fields and the foreign key tables of the GLPI asset that you want to link

## Steps

1. Right-click on the library's shape that you want to link and select "Link to repository"  
If the menu "Link to repository" doesn't appear, you have probably not assigned a name to this shape
[[https://github.com/ericferon/glpi-archimap/blob/master/Archimap-screenshot12.png|alt=Link to repository]]

2. A new window opens with a list of fields to fill in :  
[[https://github.com/ericferon/glpi-archimap/blob/master/Archimap-screenshot13.png|alt=Fill form 1]]  
[[https://github.com/ericferon/glpi-archimap/blob/master/Archimap-screenshot14.png|alt=Fill form 2]]  
[[https://github.com/ericferon/glpi-archimap/blob/master/Archimap-screenshot15.png|alt=Fill form 3]]  
  * __Stencil id__ : a default value is proposed by the system, based on the shape's unique name. You shouldn't change it !
  * __Access type__ : currently, only "Local, via SQL" is available
  * __Main table__ : you enter the name of the asset's table name
  * __Main table columns__ : you enter a comma-separated list of the fields that the "autocomplete" function must search on  
   The fields are not limited to the main table : they may belong to joined tables, with the right table prefix
  * __Join criteria__ : 
  * __Join columns__ : 
  * __Selection criteria__ : 
  * __Sort criteria__ : 
  * __Display as__ : 
  * __CSS Class__ : 
  * __Class__ : 
  * __Link__ ; 


## Post-conditions

You have linked one library shape to a GLPI table