# Background

This wiki page has been developed in the GeoE3 project for helping data producers, data suppliers, data integrators and data users to manage data quality using quality rules. This approach was originally developed in ESDIN project followed by ELF project. Quality rules then were further developed by the National Land Survey of Finland. The wiki is partially based on the book 'Modeling Guide for 3D Objects' produced by SIG3D Quality Working Group in 2014.

The goals of GeoE3 (Geospatially Enabled Ecosystem for Europe) -project are 1) to enhance accessibility and interoperability of the geospatial and other data, 2) to dynamically harmonize the geospatial data based on use cases and new APIs, and 3) to build an ecosystem based on national platforms. The project started October 2020 and will last 3 years. More info on the project [website](https://geoe3.eu/blog/) and [main wiki page](https://github.com/opengeospatial/GEOE3/wiki).

This wiki includes operational processes, which support publishing actively used quality rules for customers/users and avoid controlling conflicts. 

This wiki page covers: 
* [Theoretical background of quality rules](#Theoretical-Background-of-Quality-Rules)
* [Overview and main principles of the quality rules process](#Overview-and-Main-Principles-of-the-Quality-Rules-Process)
* [Scenario Flowcharts of managing quality rules](#Scenario-Flowcharts)
* [Constructing quality rules and writing Structure](#Constructing-Quality-Rules-and-Writing-Structure)
* [Quality rules publication process](#Publishing-Quality-Rules)

Quality rules are based on general management of quality in data provider organization. GeoE3 approach on quality is part of the ETL process and is illustrated by the technical architecture.

# Theoretical Background of Quality Rules

## Quality elements

There are several definitions for data quality depending on perspective, use cases, roles or life-cycle phase. For example, data suppliers compare data set to its conceptual model and criteria, whereas end-user compare data to its use case and usability. Data has high quality, if its user say so. 

According to the ISO 19157 standard, the quality of geospatial data can be assessed with the help of the data quality information model. In addition of metadata quality, the model consists of five components,which every has a few quality elements: 1) Completeness, 2) Positional accuracy, 3) Thematic quality, 4) Temporal quality and 5) Logical consistency

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/Quality_Elements.jpg" alt="Quality elements and their hierarchy" width="60%">

<br>
<br>
<table>
    <thead>
        <tr>
            <th>Quality Component</th>
            <th>Quality Element</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2><b>Completeness</b><br><br><i>Differences between the data set and the real-world Universe of Discourse (UoD)</i></td>
            <td>Commission</td>
            <td>Data contains redundant information that should not exist </td>
        </tr>
        <tr>
            <td>Omission</td>
            <td>Data has missing information that should be included according to its definition</td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td rowspan=4><b>Logical Consistency</b><br><br><i>Correctness of data model, structures, attributes, and relationships</i></td>
            <td>Conceptual Consistenxy</td>
            <td>Data fits to its conceptual model</td>
        </tr>
        <tr>
            <td>Domain Consistency</td>
            <td>Attribute values of the data are within allowed range</td>
        </tr>
        <tr>
            <td>Format Consistency</td>
            <td>Data is in appropriate format and thus can be saved</td>
        </tr>
        <tr>
            <td>Topological consistency</td>
            <td>Correctness of the explicitly encoded topological relations and characteristics of the data</td>
        </tr>
    </tbody>
</table>

The quality rules are focused only on logical consistency component as they can be fully automatized. Also, the logical consistency is the only mandatory component, when others are negotiable and depending on the agreed threshold. 

It should be noted that correctness errors may cause completeness errors. For example, if some attribute is missing, it is more like conceptual error than omission because the data set does not comply with its conceptual schema. 

The rules can be applied automatically to data sets by using FME-scripts or some open source alternative. 

Source: ISO 19157 standard, ESDIN Quality Final Report


## Data Quality Evaluation Process and Roles

Quality management is a fundamental part of all phases of the data life cycle. According to ESDIN, data quality evaluation process has four main phases:

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/DQM_process%26roles.jpg" alt="DQ Evaluation process flow chart" width="60%">

1. **Quality planning**<br><br>
Data integrator and other stakeholders define quality requirements, -promises, and -rules for the data. Quality requirements are for supplier and quality promises are for customers. Quality requirements are always stricter than promises. 

2. **Quality control**<br><br>
Quality control is a part of quality management process, which focus on fulfilling the pre-defined quality requirements.<br><br>
Data integrator creates and publish conceptual models and related instructions for gathering and constructing the material. Other tasks include e.g. maintenance of web pages and other supportive functions related to quality rules.
Quality control of the data supplier is the basic work within the organization, like education and acquisition of needed software. 

3. **Quality assurance**<br><br>
Quality assurance is a part of quality management, which focus on ensuring that quality requirements are achieved. This is basic quality work, which is based on commonly agreed methods and responsibilities. For example, audits or quality tests can be part of quality assurance.

4. **Quality improvement**<br><br>
Quality improvement is a continuous process which happens with the help of the data improvement report.<br><br> 
If the data does not meet the commonly agreed quality specifications, the data producer will rectify and improve the data at source, and then re-initiate the quality evaluation process. The alternative option is to update and fix the data during the evaluation process. That may be faster approach, especially if it is possible to do automatically.<br><br>
Note: sometimes it is better to publish imperfect data to end user than wait for improvements. It is important to inform end user about data quality in both cases. Also, the quality metadata report can be given to data producer to contribute and assist the future releases of data.

**Conclusion table**
| | Quality planning | Quality control | Quality assurance | Quality improvement |
|:---|:---|:---|:---|:---|
| Data producer | |Training, personnel resources and quality management system of the organization|Test completeness, and positional and thematic accuracy|Fix errors at source based on quality reports|
| Data supplier |  |  |Test completeness, and positional and thematic accuracy|  |
| Data integrator |Define quality specifications: <ul><li>Measures and goals</li><li>Quality Rules</li><li>Comments</li></ul>|Define conceptual models and create instructions for gathering the material|Test logical consistency and produce quality reports by using automatized quality software. Possible audit processing|Fix errors if it is possible to do automatically using quality software|
| End user |Comment on quality specifications based on use case|  |  |Give feedback about quality, if necessary|

Alternative image:

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/DQM_Process_alt2.jpg" alt="ALTERNATIVE DQ Evaluation process flow chart" width="60%">

Source: ESDIN Quality Final Report  

# Overview and Main Principles of the Quality Rules Process

The main idea of the process is to ensure that an automated quality evaluation process can be utilized in original data supplier organization, data integrator process (ETL) or in a data user organization. An automated quality evaluation process uses quality rules, which are provided in an Excel spreadsheet. In addition, this process guarantees that customer will always get the latest version of spreadsheet containing quality rules corresponding to application implementation.

Quality rules check logical consistency of the dataset i.e. dataset should comply with the given rules. 
* Does feature meets the criteria in relation to the data model? 
* Does feature meets the criteria in relation to the data structure? 
* Does feature attribute information meets the criteria?
* Does feature meets the criteria in relation to connectivity between other features? 

## Process overview

Main steps of the process:
1. Recognize demand
2. Sketch a new rule or version 
3. Consider implementation
4. Implement the rule
5. Publish the rule and its definition to the customer

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C1_Process_Principles.jpg" alt="Process overview flowchart" width="60%">

**Note!** Please check the scenario flowcharts for the different use cases before making any changes.

1. [Create new quality rule](#Create-New-Quality-Rule)
2. [Change implemented quality rule (published rule)](#Change-Implemented-Quality-Rule-(Published-Rule))
3. [Change or delete quality rule under implementation (unpublished rule)](#Change-or-Delete-the-Rule-under-Implementation-(Unpublished-Rule))
4. [Disable quality rule](#Disable-the-Quality-Rule)
5. [Re-enable quality rule](#Re-enable-the-Quality-Rule)
6. [Delete implemented quality rule](#Delete-Implemented-Quality-Rule)
7. [Edit spelling of implemented quality rule](#Edit-Spelling-of-the-Implemented-Quality-Rule)

## Controlling Quality Rules in a Spreadsheet
### Definitions
|Concept|Definitions|
|:---|:---|
|**Excel sheet of quality rules**|Excel file that contains definitions of quality rules. It is stored in the Confluence to ensure that newest version is always achievable for every user. It is forbidden to keep local copy of the file and modify it over time without saving newest version to online after every edit session. <br><br>Common rules are stored into one Excel file and each theme has its own file. The rules will be gathered into one Excel file for customer publication.|
|**Quality rules storage**|Database containing information of quality rules for application use|
|**Type of quality rules in database**|The type of quality rule in database corresponds to the technical implementation. One type is suitable for limited number of different rules, but it always has similar definition and error message.|
|**Implementation status**|Implementation status is a value domain representing implementation phase and life cycle. (See [Implementation status](#Implementation-status)|
|**Version**|Quality rule version. Version number increases every time when quality rule is modified in database. <br><br> An increment in version number affects the quality rule ID. A new version is combination of the existing ID value and sequential number in form of .1 <br><br>For example: <br> <ul><li>YhtGeom001 → YhtGeom001.1 → YhtGeom001.2</li><li>YhtGeom002 → YhtGeom002.1 → YhtGeom002.2</li></ul>|
|**Quality rule ID**|Quality rule ID is an identification value that identifies the present version. The changes in version affects to ID (see version)|
|**GeoE3 quality software**|Example program that applies quality rules automatically for to the data sets. Property of NLS-FI.|
|**Integration database**|Database that contains different types of data sets from several sources and/or authors.|

### Implementation status

You can set the status of implementation by using drop-down menus in Excel or typing the status directly into the cell. Excel will allow only the pre-defined names. 

|Status|Definition|
|:---|:---|
|**Draft**|The development team or a theme can create new rules, which will automatically belongs to the draft phase at first. You can freely modify draft rules without creating a new version. The rules that are in the draft phase will be defined for the implementation and owned by their author.|
|**Definition ready**|When the draft is complete, the status of implementation changes. The rule to be accepted for the definition is placed in the ’definition ready’ state for waiting for a review of the other stakeholders.|
|**In the work queue**|If the rule and its definition are commonly accepted by all stakeholders, the rule will be set into ’in the work queue’ state. In this case, the product owner will prioritize the rule and it will move further into the ’under implementation’ category.| 
|**Under implementation**|The status will change into ’Under implementation’ when the rule moves into the development period.|
|**Implemented**|The rule is implemented on the application and it will be published to the users together with the next application version.|
|**Deletion**|Implemented rule or some version of it will be completely removed from the database. The corresponding row in Excel will remain but the status will change to ’Deletion’. Also, removable rules will move into the ’deleted rules’ tab in Excel.|
|**Disabled**|Implemented rule is disabled and GeoE3 Quality Software doesn’t check the rule. Its application implementation is not removed, which means you can easily reactivate the rule.|

### Version Control
Principles:
* If you are editing the spreadsheet, you always must commit changes to online when you finish editing (e.g. after workday), so the risk of conflicts is minimized. 
* Communication about the requirements of the theme is recommendable with the data producer(s). 
* As a default, you shouldn’t modify the existing rule, which definition is at least “ready”. It is preferable to create a new version of that rule (see exception: [Edit spelling of the quality rule](#Edit-Spelling-of-the-Implemented-Quality-Rule)

The versions are managed at two different levels:
1) **The newest version of Excel sheet is always stored online**
  * After every modification, you should save Excel sheet to online in order to ensure that the newest version is achievable online. 
    * The work can be unfinished when you commit changes (see [Implementation status](#Implementation-status). Every time you save the sheet, you should also upload it to online. 
    * Report your changes to the commit message.
    * It is forbidden to keep and modify local version of the file without uploading it to online.
2) **The newest versions of quality rules are stored into Excel file**
  * Creating a new quality rule or editing existing rule starts always on a new row. 
    * Every new rule has unique identifier i.e. so-called ID: ExampleRule001
    * When existing rule is modified, sequential number will arise or increase in a form of .1: ExampleRule001.1
  * Never delete any rules from Excel



# Scenario Flowcharts

## Create New Quality Rule

If there are not already implemented rule, it is possible to create a new one. <br><br>
New quality rule will be always written on a new row in Excel. The row contains all the necessity information about the rule:
* The rule gets unique ID value according to its target category.
* Definition and error message are written according to RuleSpeak-practicalities 
* Severity level

Simple flowchart:

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C2_Create_New_Rule.jpg" alt="Create new rule - flowchart" width="60%">

Detailed flowchart: 

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C2_Create_New_Rule_DETAILED.jpg" alt="Create new rule - detailed flowchart" width="60%">

## Change Implemented Quality Rule (Published Rule)

Modifying already implemented and published quality rule could be necessary if someone wants to change the definition or the description of the rule. The process can be applied when: 
* an attribute information or a theme changes, which affects to the rule (new version to a new row)
* the severity level changes (new version to a new row)
* the logic of the implemented rule changes (new version to a new row)
* the logic of the error message changes (new version to a new row)
* the spelling of the error message changes, but logic remains the same (new version to a new row)


Simple flowchart:

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C3_Modify_implemented_rule.jpg" alt="Modify implemented rule - flowchart" width="60%">

Detailed flowchart:

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C3_Modify_implemented_rule_DETAILED.jpg" alt="Modify implemented rule - detailed flowchart" width="60%">


## Change or Delete the Rule under Implementation (Unpublished Rule)
Changing the rule under implementation can be necessary if there are need for changes, and the new quality rule or the new version of it has been moved into implementation phase

* Consider demand with the product owner
* The product owner submits changes to the team for implementation

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C4_Change_or_delete_the_rule_under_implementation.jpg" alt="Change or delete the rule - flowchart" width="60%">

## Disable the Quality Rule
It is possible to disable quality rule temporarily. That might happen if there is need to collect new attribute information, or if coverage is not sufficient, for example. 

* Consider demand with product owner
* Product owner prioritize implementation

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C5_Disable.jpg" alt="Disable rule - flowchart" width="60%">

## Re-enable the Quality Rule
It is possible to activate rules again, if they are disabled earlier.
* Consider need with product owner
* Product owner will prioritize implementation

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C7_Re-enable.jpg" alt="Re-enable rule - flowchart" width="60%">

## Delete Implemented Quality Rule
If there are no use for the quality rules anymore, the rules can be deleted. If some rules are deleted, it is important to inform customers so they can adapt their processes. 

* The development team can delete quality rule if there is a newer version of it.

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C6_Deletion.jpg" alt="Delete the rule - flowchart" width="60%">

## Edit Spelling of the Implemented Quality Rule
It is not possible to change spelling of quality rule without creating new version, if it affects to the functionality of the application. 

Fields that affect functionality of the application: 
* Error message

Fields that doesn’t affect functionality of the application: 
* Definition

It is possible to make following changes without going through the theme: 
* Fixing typos

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C8_Typography.jpg" alt="Edit spelling - flowchart" width="60%">


# Constructing Quality Rules and Writing Structure
Quality rules are always written with same format according to [RuleSpeak](http://www.rulespeak.com/en/Basic%20RuleSpeak%20Dos%20and%20Donts%20v2-2-5.pdf)-guidelines. Consistent spelling is more transparent for all users, and makes reading quality report easier. 

## Usable key words for error messages and definitions
* Always use negative expression in error messages to describe what is incorrect. Please use keywords is/are not or cannot be.
* In definitions, please use keyword must.
* Numeral values will be written according to English grammar. Integers and values smaller than ten will be expressed as a text. Value ranges are in a numerical format. 

## Error Concequences (Severity)

Severity level of quality rules can be either a warning or a rejection. The type of severity level depends on the theme and the error type. Some quality rules can interrupt the process, for example if the feature does not contain geometry or violates some other rule related to specific theme. Other quality rules can cause a warning due to missing attribute information or erroneous topology, for example. 

GeoE3 Quality Software contains a simple model where consequences of errors are modelled in a following way:

1) Rejective level quality rules reject a feature or the whole dataset if the it doesn’t meet specifications.  
    * Consequence of rejective errors in **testing environment** of geospatial data suppliers: only single feature will be rejected. The feature doesn’t move into the integration database and you can inspect it from the quality report. Other (flawless) features will either pass the GeoE3 Quality Software or cause warnings. 
    * Consequence of rejective errors in **productional environment**: the whole dataset will be rejected if it contains at least one erroneous feature. That prevents the data from moving and keeps the database consistent. Also, the topology stays coherent as it doesn’t get any missing values. You can see all rejections from the quality report afterwards. 

2) Warning level quality rules will clear erroneous attribute information of the feature in the case of single attribute information. The feature will move into the database and doesn’t affect processing other features. Warnings will be stored in the quality report. 
    * Consequences are similar in both environments (testing and productional) at the moment.

3) Exception: Change detection radar
    * The features with the same ID in input datasets, will be rejected before the processing. That means these features don’t move into the integration database. Also, they don’t appear in the quality report as GeoE3 Quality Software doesn’t process them. Instead of the quality report, they appear in the text file named XXXXXX. In the case of ID duplicates, it is important to communicate with customers to ensure logical consistency.

**Note!** If the error concequence doesn’t correspond to the theme, it is possible to develop more consequences for the errors. In that case, the product owners should agree additions.  

## Quality Rule Spellings According to its Theme
<table style="width:100%">
<tbody>
<tr>
<td>QUALITY FACTOR ELEMENT</td>
<td>RULE TYPE</td>
<td>Example theme or target category</td>
<td>IN DATABASE (subtype)</td>
<td>Severity level of example question</td>
<td>DESCRIPTIVE QUESTION</td>
<td>EXAMPLE ERROR MESSAGE</td>
<td>EXAMPLE DEFINITION</td>
</tr>
<tr>
<td colspan="8">Format Consistency</td>
</tr>
<tr>
<td rowspan="4">"degree to which data are stored in accordance with the physical structure of the dataset" (ISO 19157)</td>
<td>Data type</td>
<td>All</td>
<td>TYPE</td>
<td>Note</td>
<td>Does the attribute information X have data type Y?&nbsp;</td>
<td>Data type of the attribute XXX is not YYY.</td>
<td>Data type of the attribute information XXX must be YYY.</td>
</tr>
<tr>
<td>Association</td>
<td>All</td>
<td>COMPOSITE</td>
<td>Note</td>
<td>Does one or the other attribute information have a value X?&nbsp;</td>
<td>Both XXX and YYY attributes cannot be empty at the same time.</td>
<td>At least one of the attribute information X or Y must have a value based on data model.</td>
</tr>
<tr>
<td>String length</td>
<td>All</td>
<td>CHAR_LENGTH</td>
<td>Note</td>
<td>Does the string Y have not more than N characters?&nbsp;</td>
<td>The length of the XXX attribute is not maximum/minimum/exactly N characters. <br /><br />OR <br /><br />The length of the XXX attribute string is not 1-5 characters. &nbsp;</td>
<td>The length of the attribute string XXX must be maximum/minimum/exactly N characters.&nbsp;</td>
</tr>
<tr>
<td>Geometry type</td>
<td>All</td>
<td>GEOM_TYPE</td>
<td>Discard</td>
<td>Does geometry X have type Y?</td>
<td>The geometry type cannot be a point.</td>
<td>The geometry type must be a point.</td>
</tr>
<tr>
<td colspan="8">Completeness omission</td>
</tr>
<tr>
<td rowspan="3">"Data has missing information that should be included according to its definition"</td>
<td>Missing attribute information</td>
<td>Buildings and structures</td>
<td>NOT_NULL</td>
<td>Note</td>
<td>Is field empty or NULL?</td>
<td>The value of the attribute information XXX cannot be empty.&nbsp;</td>
<td>The attribute information XXX must have a value based on data model.&nbsp;</td>
</tr>
<tr>
<td>Missing attribute information</td>
<td>All</td>
<td>NOT_NULL</td>
<td>Note</td>
<td>Is the field empty or NULL?</td>
<td>The value of the attribute information XXX cannot be empty.&nbsp;</td>
<td>The attribute information XXX must have value based on data model.&nbsp;</td>
</tr>
<tr>
<td>Missing geometry information</td>
<td>All</td>
<td>EMPTY_GEOM</td>
<td>Discard</td>
<td>Does the feature have geometry?</td>
<td>Geometry cannot be empty.</td>
<td>The feature must have a geometry.</td>
</tr>
<tr>
<td colspan="8">Domain Consistency</td>
</tr>
<tr>
<td rowspan="5">"Adherence of values to the value domains or value range&rdquo;</td>
<td>Value range</td>
<td>All</td>
<td>RANGE</td>
<td>Note</td>
<td>Is the value between A&hellip;N?</td>
<td>The value of the attribute XXX is not in allowed range (A-N)?&nbsp;</td>
<td>The value of the attribute XXX must be in the allowed range (A-N)</td>
</tr>
<tr>
<td>Value domain</td>
<td>All</td>
<td>IN</td>
<td>Note</td>
<td>Is the value in the list A, B, C, D?</td>
<td>The value of the attribute XXX is not in allowed value domain: a, b, c, d</td>
<td>The value of the attribute XXX must be in the allowed value domain:&nbsp;a, b, c, d</td>
</tr>
<tr>
<td>Value domain</td>
<td>Addresses</td>
<td>SQL</td>
<td>Discard</td>
<td>Is value in the internal and/or external reference dataset?</td>
<td>Address value is not in the municipality&rsquo;s road register.</td>
<td>Address value must be in the municipality&rsquo;s road register.</td>
</tr>
<tr>
<td>Value comparison</td>
<td>All</td>
<td>COMPARE</td>
<td>Note</td>
<td>Is value X smaller than value Y?</td>
<td>The attribute value XXX is not greater than attribute value YYY.</td>
<td>The attribute value XXX must be greater than attribute value YYY.</td>
</tr>
<tr>
<td>String</td>
<td>All</td>
<td>REGEX</td>
<td>Discard</td>
<td>Is character of the text X?</td>
<td>The first character of the attribute value XXX is not allowed.</td>
<td>The first character of the attribute XXX must be numerical (&ldquo;allowed characters&rdquo;).</td>
</tr>
<tr>
<td colspan="8">Conceptual Consistency</td>
</tr>
<tr>
<td rowspan="14">"adherence to rules of the conceptual schema"</td>
<td>Uniqueness</td>
<td>All</td>
<td>UNIQUE</td>
<td>Discard</td>
<td>Is ID unique for all features during the execution?</td>
<td>The attribute information XXX is not unique among all features in the dataset.</td>
<td>The attribute information XXX must be unique among all features in the dataset.&nbsp;</td>
</tr>
<tr>
<td>Uniqueness</td>
<td>Addresses</td>
<td>MATCHES</td>
<td>Discard</td>
<td>Does attribute information or geometry of features X1 and X2 match each other?</td>
<td>Features with the same address point does not have identical attribute information or geometry.&nbsp;</td>
<td>Features with the same address point must have identical attribute information or geometry.</td>
</tr>
<tr>
<td>Geometry consistency</td>
<td>All</td>
<td>GEOM</td>
<td>Discard</td>
<td>Does the feature X correspond to principles of the OGC Simple Feature?</td>
<td>Geometry cannot intersect to itself or contain duplicate points.&nbsp;</td>
<td>The feature must follow the standard of OGC Simple Feature:<br />- Geometry cannot intersect to itself<br />- Geometry cannot contain duplicate points</td>
</tr>
<tr>
<td>Geometry consistency</td>
<td>All</td>
<td>SPIKE</td>
<td>Discard</td>
<td>Is the angle between lines of the feature outer bounds greater than the spike threshold?&nbsp;</td>
<td>The outer bound of the feature cannot contain spikes i.e. the angle between lines cannot be smaller than X degrees.</td>
<td>The angle between lines of the feature outer bounds must be greater than X degrees.&nbsp;</td>
</tr>
<tr>
<td>Geometry consistency</td>
<td>Building</td>
<td>3D_GEOM</td>
<td>Discard</td>
<td>&nbsp;</td>
<td>3D-geometry cannot be divided into several parts due to cavity.</td>
<td>3D geometry must be coherent.</td>
</tr>
<tr>
<td>Geometry shape</td>
<td>All</td>
<td>GEOM_AREA</td>
<td>Discard</td>
<td>Is area at least thousand m&sup2;?</td>
<td>The area of the geometry is not X m&sup2; at minimum.</td>
<td>The area of the geometry must be at least X m&sup2;.</td>
</tr>
<tr>
<td>Geometry shape</td>
<td>Road segment</td>
<td>GEOM_LENGTH</td>
<td>Discard</td>
<td>Is road segment at least two meters long?</td>
<td>Feature line geometry is not X meters at minimum.&nbsp;</td>
<td>Feature line geometry must be at least two meters long.&nbsp;</td>
</tr>
<tr>
<td>Geometry shape</td>
<td>Road segment</td>
<td>VERTEX_COUNT</td>
<td>Discard</td>
<td>Does geometry contain at least X vertices?</td>
<td>The number of vertices in geometry cannot be greater than X.</td>
<td>The number of vertices in geometry must be greater than X.</td>
</tr>
<tr>
<td>Geometry value consistency</td>
<td>Road segment</td>
<td>M_VALUE_ORDER</td>
<td>Discard</td>
<td>Are values in ascending order?</td>
<td>M-values of the line geometry are not in ascending order.</td>
<td>M-values of the line geometry must be in ascending order.</td>
</tr>
<tr>
<td>Geometry value consistency</td>
<td>Road segment</td>
<td>M_VALUE_START</td>
<td>Discard</td>
<td>Is the first value zero?</td>
<td>The first M-value of the line geometry cannot be zero.</td>
<td>The first M-value of the line geometry must be zero.&nbsp;</td>
</tr>
<tr>
<td>Geometry orientation</td>
<td>Road segment</td>
<td>&nbsp;</td>
<td>Discard</td>
<td>Does the start point locate in correct coordinates in relation to the endpoint?&nbsp;</td>
<td>The start point of the line geometry is not further or as south as the endpoint.</td>
<td>The start point of the line geometry must be further or as south as the endpoint.</td>
</tr>
<tr>
<td>Geometry orientation</td>
<td>Road segment</td>
<td>COMPARE_ENDPOINTS</td>
<td>Discard</td>
<td>Does the start point locate in correct coordinates in relation to the endpoint?</td>
<td>The start point of the line geometry is not further or as west as the endpoint and geometry is completely parallel to east-west direction.&nbsp;</td>
<td>The start point of the line geometry must be further west if geometry is completely parallel to east-west direction.&nbsp;</td>
</tr>
<tr>
<td>Geometry orientation</td>
<td>Building</td>
<td>3D_SEM_NORMAL_ORIENTATION</td>
<td>Discard</td>
<td>&nbsp;</td>
<td>The normal of the floor cannot be downwardly oriented.</td>
<td>The normal of the floor must be downwardly oriented.</td>
</tr>
<tr>
<td>Geometry orientation</td>
<td>Building</td>
<td>3D_SEM_COUNT</td>
<td>Discard</td>
<td>&nbsp;</td>
<td>None face of 3D building geometry is defined as a roof.</td>
<td>At least one face of a 3D building geometry must be defined as a roof.&nbsp;</td>
</tr>
<tr>
<td colspan="8">Topological Consistency</td>
</tr>
<tr>
<td rowspan="6">"correctness of the explicitly encoded topological characteristics of a dataset"</td>
<td>Geometry overlapping</td>
<td>All</td>
<td>OVERLAPS</td>
<td>Discard</td>
<td>Is feature X overlapping with another feature?&nbsp;</td>
<td>The geometry of two or more features cannot overlap. <br /><br />OR<br /><br />The geometry of two or more features cannot overlap more than 5 % of their areas.</td>
<td>The geometry of features must be separate or adjacent in relation to each other. <br /><br />OR<br /><br />Overlapping area of two features must be smaller than 5 % of their areas.&nbsp;</td>
</tr>
<tr>
<td>Geometry overlapping</td>
<td>All</td>
<td>OVERLAPS?</td>
<td>?</td>
<td>Does feature have to be overlapping some other target class or geometry?&nbsp;</td>
<td>Geometry cannot overlap any else than certain features: a, b, c, d</td>
<td>Geometry must overlap with following feature classes: a, b, c, d</td>
</tr>
<tr>
<td>Geometry overlapping</td>
<td>All</td>
<td>OVERLAPS?</td>
<td>?</td>
<td>Can feature overlap only certain target categories?</td>
<td>Geometry cannot overlap any else than certain target categories: a, b, c, d</td>
<td>Geometry must overlap only certain target categories: a, b, c, d</td>
</tr>
<tr>
<td>Geometry within</td>
<td>All</td>
<td>WITHIN</td>
<td>Discard</td>
<td>Is the feature inside a certain area or within a certain distance?</td>
<td>Feature XXX cannot be outside of area YYY.&nbsp;</td>
<td>Feature XXX must be inside area YYY.&nbsp;</td>
</tr>
<tr>
<td>Distance between geometries</td>
<td>Building</td>
<td>&nbsp;DISTANCE</td>
<td>Discard</td>
<td>Is the feature within x distance of another feature?</td>
<td>Part of the building geometry cannot be further than X meters from another part of building geometry that belongs to the same building.</td>
<td>Part of the building geometry must be closer than X meters from another part of building geometry that belongs to the same building.&nbsp;</td>
</tr>
<tr>
<td>Vertical distance between geometries</td>
<td>Building</td>
<td>3D_SEM_COMPARE_HEIGHTS</td>
<td>Discard</td>
<td>&nbsp;</td>
<td>The maximum height of the floor cannot be smaller than maximum height of the roof.</td>
<td>The maximum height of the floor must be smaller than maximum height of the roof.</td>
</tr>
</tbody>
</table>

# Publishing Quality Rules
The quality rules will always be published at the same time, when the new application version is published. The end-user should have access to the document that defines the newest version of the quality rules corresponding to the database. That report will benefit end-users by helping them to respond and investigate the defined quality specification. It is important to describe quality of the assured data. 

* Rules are published every time, when the quality monitoring software and the database are moved into the testing or production environment of geospatial data producters. 
* The publication of quality rules is always syncronized to the database. That means, they both has the same timestamp.
