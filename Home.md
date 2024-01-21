Welcome to the strange_matter_specification wiki!

### Things to do
[ ] Define property and definition services to host items that can be assembled as components, these services will want to serve both properties and components definitions where the definitions can be standard or dynamically defined based on the standard properties<br>
[ ] Flush out and illustrate Archetypes as predefined collections of components (GS)<br> 
[ ] Should instance data be assembled via relationship or scene graph-like assembly that nods towards USD, but differs in crucial ways around id and static typing of components? (BSI, Other)<br>
[ ] Should Typical components "default" to be expressed in the instance, and then be overridden by instance versions of the same components, or should each component that is "typical" be discreetly referenced?  When sharing data, how does one selectively share the components that they wish to vs having to share all types and all components<br>
[ ] Geometry Needs (Various Vendors)<br> 
[ ] USD Coordination (TBD) <br> 


### Key Technology Decisions 

[x] All items are components; Those include Data, Relationship and Collection Components  
[x] Components should have a header and a separate payload  
[x] JSON Schema should be used as a starting point to define components  
[x] A standard location component is a necessity, and the basis of design is a Column Oriented Transformation Matrix  
[x] A standard approach to units is necessary  
[x] A Standard ID component for Strange Matter is required to allow payload-independent identification and user data to be added      
 
[x} There is a strong case to place a classification value on all components  
[x] The standard PBR Format should be MaterialX to ensure interop and reuse in GLTF and USD Efforts.  
[]  The primary examples of storage should be in  
- [] SQLite  
- [] Parquet  - Is Parquet's GIS extension used and useful as a reference  https://geoparquet.org/?

[] Given the number of component definitions, do we need to look for columnar-oriented formats as opposed to row-oriented formats for on-disk representations? 


