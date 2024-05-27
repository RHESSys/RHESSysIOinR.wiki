## Worldfile Header    
### IOin_hdr()    
When creating a Header file with IOin_hdr, the concatenate c() function must be used to create a character vector when multiple definition files for a level (i.e. multiple soil, veg, landuse, climate stations) are included. The entire string of def files within the concatenate function must be enclosed by parentheses, and each element must be separated by commas with no spaces between elements, for example:

stratum = c("../defs/veg_Pine.def,../defs/veg_Deciduous.def,../defs/veg_Grass.def"),    

⚠️ Enclose entire list of def files in parenthesis - do not put parenthesis around each def file.    
Separate each def file by a comma - do not include spaces between elements. List a def file followed by a comma followed immediately by the next def file.
