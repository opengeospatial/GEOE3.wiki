# Life Cycle Rules for 3D Building Data

Published 1.6.2022

## Introduction

### What Are Life Cycle Rules?

This wiki defines general life cycle rules for 3D building data. They determine the situations in which features retain or change their identities. For example, in which cases building is completely replaced or when it just gets a new version? By following these rules, it is possible to maintain historical information about buildings and utilize it later. On the contrary, the end-user can utilize these rules to check whether version information is accurate. 

The building is considered non-existent or archived if it does not contain any other parts except its foundation. For example, if a real-life building burns down and only its foundations are left, it does not exist anymore and should be archived in the database. If someone builds a new building on the same foundations, it is considered a new building and it gets a new ID. 

All rules are connected to the geometry and the ID number of the buildings. The two most common formats are CityGML and CityJSON. The rules can be applied similarly to both formats, but the terms ID and version information refer to different concepts.

### Identifiers
In CityJSON, applying the life cycle rules is simple because all parts of buildings have the same ID number (_fid_). Thus, only one ID changes.

The CityGML is more complex. Each building part (like _Roofsurface _and _WallSurface_) has a unique ID (_gml:id_), which is hierarchically connected to the building body with the parent_id attribute. For that reason, all parts that are higher in the hierarchy should be updated too. When one part of a building is updated or replaced, then also its parent feature must be updated. That will create a new version for the building part, for its parent object, and furthermore for their aggregated object in the parental hierarchy. 

### Version Information

In addition to identifiers, both formats contain multiple mandatory attributes related to the life cycle and version information of the data, which should also be up to date. 

In CityGML 2.0, attributes _creationDate_ and _terminationDate _represent transaction time in a database, and attributes _yearOfConstruction_ and _yearOfDemolition_ represent a building’s life cycle in the real life. The attribute _versionID_ describes a current version of the data. 

The CityGML 3.0 standard contains more parameters related to building lifetime, like _validFrom_, _validTo_, _dateOfRenovation_. Most of these attributes are also recommended to use in the CityJSON specification. If the data does not contain these attributes, they should be added to ensure that the data comply with its specifications and standards.

Shortly, whenever buildings or their parts are created, updated, or integrated, also their temporal and version information (e.g. _versionID_ and _dateOfRenovation_) should be updated when appropriate. Mandatory attributes depends on the used data format (see [CityGML standard](https://docs.ogc.org/guides/20-066.html#ug-model-versioning-section) and [CityJSON specification](https://www.cityjson.org/specs/1.1.1/)).


***

## Basic Workflows

### Creation and Integration

When new features are **created** or **integrated** into the database, there are four options:

1. No matching ID and no overlapping geometry
 >* New feature with a unique ID and version information
2. Matching ID and identical geometry
 >* New geometry and version information to the updated feature
3. Matching ID, but no overlapping geometry.
 >* If the feature represents a different building, there are errors because all IDs should be unique. In that case, change the ID with careful consideration. Ensure that the ID is unique and logical. 
4. No matching ID, but geometry is overlapping
 >* See [Overlapping rules](https://github.com/opengeospatial/GEOE3/wiki/#overlapping-rules)
5. Temporal information does not match
 >* Usually, newer is better, so replace and archive the older one. Remember to update the version information. If that causes overlapping, see [Overlapping rules](https://github.com/opengeospatial/GEOE3/wiki/#overlapping-rules)
 
### Deletion

When features are **deleted**, there are two options:
1. Features contain errors that affect other features, like intersections (See [Overlapping rules](https://github.com/opengeospatial/GEOE3/wiki/#overlapping-rules))
 >* Remove error messages from both features because they don’t intersect after deletion
 >* Archive the feature and its ID
2. Feature has no errors that affect other features
 >* Archive the feature and its ID

### Modification and update
When features are **modified** or **updated**, there are three options
1. No changes to ID or geometry
 >* Update version and other information for the same ID
2. Same ID, changes to the geometry
 >* If new geometries intersect or overlap with other features, see Overlapping rules
 >* Otherwise, update geometry and version information for the same ID
3. Changes to ID 
 >* Create a new feature with a unique ID. Version information resets.
 >* Replace and archive the old feature and its ID


***
## Overlapping rules

The following rules are based on the lowest parts of 3D buildings. Usually, they are extracted _GroundSurfaces_ or calculated 2D-forced footprints of the buildings. If the features do not contain area (like lines and points), a buffer with a 1.5-meter radius should be generated around them. If the building consists of several parts, their areas should be dissolved and used together. 

The actions are always performed based on the highest possible overlapping level (1. **intersecting** -> 2. **overlapping** -> 3. **identical**)

### 1. Intersecting

1. Features are **intersecting **if they touch or overlap each other, but not more than 5 % of their total area. (Error margin)
 >* Do not modify or replace the old feature
 >* Add a new feature and write an error message in metadata/attributes of both intersecting parts

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/Lifecycle_Intersecting.png" alt="Intersecting Venn Diagram" width="40%">

### 2. Overlapping
2. Features are **overlapping** if they touch each other more than 5 %, but less than 50 % of their total area.
 >* Remove and replace the old feature
 >* New feature replaces the old feature with a new unique ID

 >* **NOTE**: It is important to check all features before any deletion

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/Lifecycle_Overlapping.png" alt="Overlapping Venn Diagram" width="40%">

### 3. Identical
3. Features are **identical** if they overlap more than 50 % of their total area. In that case, the area of the new feature should be 0.5 – 2 times as large as the area of the old feature.

 >* **NOTE**: It is important to check all features before any deletion

a) Matching ID
 >* Update the old feature with a newer version

b) No matching ID
 >* Create a new feature with a unique ID
 >* Archive and replace the old feature

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/Lifecycle_Identical.png" alt="Identical Geometry Venn Diagram" width="40%">