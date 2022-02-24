## Pre-conditions

You manage currently your shape styles in a file located in plugins/archimap/drawio-integration/styles, f.i. archimap.xml
Optionally, you want to save a copy of the GLPI repository styles to a file.

## Steps

1. Go to menu Setup->Diagrams configuration
2. Create an entry with type "STYLEFILE", key "SOURCE" and value containing the file name. All this fields are case-sensitive.
![image](https://user-images.githubusercontent.com/8736398/155555375-9c1de54a-b115-46c9-941e-9eb2714d781c.png)
3. Save
4. (Optional) Create an entry with type "STYLEFILE", key "DESTINATION" and value containing the file name into which you want to save the styles. All this fields are case-sensitive.
![image](https://user-images.githubusercontent.com/8736398/155556305-c0ea2439-2bd4-4cf3-b386-a6d683db67f8.png)
5. Save

## Post-conditions
Each of your styles will be created as one new entry, in the Diagrams configuration list, with type "STYLE", key containing the style name, and value containing the style's XML
Optionally, a file will be created with the name you defined in the entry with type "STYLEFILE" and key "DESTINATION", containing all the styles.
Once done, you can delete these 2 "STYLEFILE" entries.