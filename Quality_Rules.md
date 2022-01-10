# Background

This wiki page has been developed in the GeoE3 project for helping data producers, data suppliers, data integrators and data users to manage data quality using quality rules. This approach was originally developed in ESDIN project followed by ELF project. Quality rules then were further developed by the National Land Survey of Finland. The quality rules are partially based on the OGC CityGML Conceptual Model and Encoding Standard, and the book 'Modeling Guide for 3D Objects' produced by SIG3D Quality Working Group in 2014, and 

The goals of GeoE3 (Geospatially Enabled Ecosystem for Europe) -project are 
1) to enhance accessibility and interoperability of the geospatial and other data, 
2) to dynamically harmonize the geospatial data based on use cases and new APIs, and 
3) to build an ecosystem based on national platforms. 
The project started October 2020 and will last 3 years. More info on the project [website](https://geoe3.eu/blog/) and [main wiki page](https://github.com/opengeospatial/GEOE3/wiki).

This wiki includes operational processes, which support publishing actively used quality rules for customers/users and avoid controlling conflicts. This wiki does not include instruction for using GeoE3 Quality Software.

This wiki page covers: 
* [Theoretical background of quality rules](#Theoretical-Background-of-Quality-Rules)
* [Overview and main principles of the quality rules process](#Overview-and-Main-Principles-of-the-Quality-Rules-Process)
* [Scenario Flowcharts of managing quality rules](#Scenario-Flowcharts)
* [Constructing quality rules and writing Structure](#Constructing-Quality-Rules-and-Writing-Structure)
* [Quality rules publication process](#Publishing-Quality-Rules)

Quality rules are based on general management of quality in data provider organization. GeoE3 approach on quality is part of the ETL (Extract, Transform and Load) process and is illustrated by the [business architecture](#Business-Architecture) and [service architecture](#Service-Architecture).

# Theoretical Background of Quality Rules

## Quality elements

There are several definitions for data quality depending on perspective, use cases, roles or life-cycle phase. For example, data suppliers compare data set to its conceptual model and criteria, whereas end-user compare data to its use case and usability. Data has high quality, if its user say so. 

According to the ISO 19157 standard, the quality of geospatial data can be assessed with the help of the data quality information model. In addition of metadata quality, the model consists of five quality components: 1) Completeness, 2) Positional accuracy, 3) Thematic quality, 4) Temporal quality and 5) Logical consistency. Each of them has a few quality elements, like omission and commission. 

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

The rules can be applied automatically to data sets by using an ETL-software (e.g. FME). 

## Data Quality Evaluation Process and Roles

Quality management is a fundamental part of all phases of the data life cycle. According to ESDIN, data quality evaluation process has four main phases:

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/DQM_ProcessAndRoles.jpg" alt="DQ Evaluation process flow chart" width="60%">

1. **Quality planning**<br><br>
Data integrator/Data Producer and customers define quality requirements, -promises, and -rules for the data. Quality requirements are for producers and quality promises are for customers. Quality requirements are always stricter than promises. 

2. **Quality control**<br><br>
Quality control is a part of quality management process, which focus on fulfilling the pre-defined quality requirements.<br><br>
Data integrator/Data producer producues the data according to data specifications and checks the quality using the quality rules.  Quality control may also take in place in data publishing process or in data integration process.
Quality control of the data producer is the basic work within the organization, like education and acquisition of needed software. 

3. **Quality assurance**<br><br>
Quality assurance is a part of quality management, which focus on ensuring that quality requirements are achieved. This is basic quality work, which is based on commonly agreed methods and responsibilities. For example, audits or quality tests can be part of quality assurance. Quality assurance can be performend by data producer, data integrator and/or customer.

4. **Quality improvement**<br><br>
Quality improvement is a continuous process which happens with the help of the data improvement report.<br><br> 
If the data does not meet the commonly agreed quality specifications, the data producer will rectify and improve the data at source, and then re-initiate the quality evaluation process. The alternative option is to update and fix the data during the assurance process. That may be faster approach, especially if it is possible to do automatically.<br><br>
Note: sometimes it is better to publish imperfect data to end user than wait for improvements. It is important to inform end user about data quality in both cases. Also, the quality metadata report can be given to data producer to contribute and assist the future releases of data.

**Conclusion table**
| | Quality planning | Quality control | Quality assurance | Quality improvement |
|:---|:---|:---|:---|:---|
| Data producer |Define quality specifications |Training, personnel resources and quality management system of the organization, check quality using quality rules|Test completeness, and positional and thematic accuracy|Fix errors at source based on quality reports, Provision of quality report/metadata|
| Data service provider |  | check quality using quality rules ||  provision of quality report/metadata|
| Data integrator |Define quality specifications|check quality using quality rules| Possible quality audit|Fix errors if it is possible to do automatically using quality software, provision of quality report/metadata|
| Customer |Feedback on quality specifications |check quality using quality rules|possible quality audit  |Give feedback about quality, if necessary|

Source: ESDIN Quality Final Report  

# Overview and Main Principles of the Quality Rules Process

The main idea of the process is to ensure that an automated quality evaluation process can be utilized in original data producer organization, data supplier, data integrator process (ETL) or in a data consumer organization. An automated quality evaluation process uses quality rules, which are provided in an Excel spreadsheet located in this GitHub repository. In addition, this process guarantees that customer will always get the latest version of spreadsheet containing quality rules corresponding to GeoE3 Quality Software.

Quality rules check completeness and logical consistency of the dataset i.e. dataset should comply with the given rules. 
* Does feature meets the criteria in relation to the data model? 
* Does feature meets the criteria in relation to the data structure? 
* Does feature attribute information meets the criteria?
* Does feature meets the criteria in relation to connectivity between other features? 

## Controlling Quality Rules in a Spreadsheet
### Definitions
|Concept|Definitions|
|:---|:---|
|**Excel sheet of quality rules**|Excel file that contains definitions of the quality rules. It is stored in the GitHub to ensure that newest version is always achievable for every user. It is forbidden to keep local copy of the file and modify it over time without saving newest version to online after every edit session.|
|**Implementation status**|Implementation status is a value domain representing implementation phase and life cycle. See [Implementation status](#Implementation-status).|
|**Version**|Quality rule version. Version number increases every time when quality rule is modified in quality software. See [Version control](#version-control)|
|**Quality rule ID**|Quality rule ID is an identification value that identifies the present version.|
|**Severity level**|Severity level can be either FAIL, FAIL/FIXED, NOTE or ? depending on how the quality software will process the feature. If severity level is FAIL, quality software will discard feature if it does not apply with the rule. See [Severity levels](#error-concequences-severity).|
|**GeoE3 quality software**|Example program that applies quality rules automatically for to the data sets. Property of NLS-FI.|
|**Integration database**|Database that contains different types of data sets from several sources and/or authors.|

### Implementation status

You can set the status of implementation by using drop-down menus in Excel or typing the status directly into the cell. Excel will allow only the pre-defined names. 

|Status|Definition|
|:---|:---|
|**Draft**|The development team or a theme can create new rules, which will automatically belongs to the draft phase at first. You can freely modify draft rules without creating a new version. The rules in the draft phase will be defined for the possible implementation.|
|**Definition ready**|When the draft is complete, the status of implementation changes. The rule to be accepted for the definition is placed in the ’definition ready’ state for waiting for a review of the other stakeholders.|
|**In the work queue**|If the rule and its definition are commonly accepted by all stakeholders, the rule will be set into ’in the work queue’ state. In this case, the product owner will prioritize the rule and it will move further into the ’under implementation’ category.| 
|**Under implementation**|The status will change into ’Under implementation’ when the rule moves into the development period.|
|**Implemented**|The rule is implemented on the application and it will be published to the users together with the next application version.|
|**Deletion**|Implemented rule or some version of it will be completely removed from the quality software. The corresponding row in Excel will remain but the status will change to ’Deletion’. Also, removable rules will move into the ’deleted rules’ tab in Excel.|
|**Disabled**|Implemented rule is disabled and GeoE3 Quality Software doesn’t check the rule. Its application implementation is not removed, which means you can easily reactivate the rule.|

### Version Control
Principles:
* If you are editing the spreadsheet, you always must commit changes to online when you finish editing (e.g. after workday), so the risk of conflicts is minimized. 
* Communication about the rule criteria is recommendable with the data producer(s). 
* As a default, you shouldn’t modify the existing rule, which status is at least "definition ready”. It is preferable to create a new version of that rule (see exception: [Edit spelling of the quality rule](#Edit-Spelling-of-the-Implemented-Quality-Rule)
* Note: The Excel sheet must correspond with the application implementation

The versions are managed at two different levels:
1) **The newest version of the Excel sheet is always stored online**
  * After every modification, you should save Excel sheet to online in order to ensure that the newest version is achievable online. 
    * The work can be unfinished when you commit changes (see [Implementation status](#Implementation-status)). Every time you save the sheet, you should also upload it to online. 
    * Report your changes to the commit message.
    * It is forbidden to keep and modify local version of the file without uploading it to online.
2) **The newest versions of quality rules are stored into Excel file**
  * Creating a new quality rule or editing existing rule starts always on a new row. 
    * Every new rule has unique identifier and a name.
    * When existing rule is modified, version number will increase.
  * Never delete any rules from Excel


# Scenario Flowcharts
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

## Create New Quality Rule

If there are not already implemented rule, it is possible to create a new one. <br><br>
New quality rule will be always written on a new row in Excel. The row contains all the necessity information about the rule:
* The rule gets unique ID value and name
* How the rule is implemented into quality software (E.g. name of the transformer or the function in FME)
* Definition and error message are written according to RuleSpeak-practicalities 
* Severity level
* Implementation status
* Version number to indicate if the rule has modified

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
Changing the rule during the implementation can be necessary if there are need for changes, and the new quality rule or the new version has been moved into implementation phase

* Consider demand with the product owner
* The product owner submits changes to the team for implementation

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C4_Change_or_delete_the_rule_under_implementation.jpg" alt="Change or delete the rule - flowchart" width="60%">

## Disable the Quality Rule
It is possible to disable quality rule temporarily. That might happen if there is need to collect new attribute information, or if the rule is not relevant for the certain dataset, for example. 

* Consider demand with product owner
* Product owner prioritize the disabling

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C5_Disable.jpg" alt="Disable rule - flowchart" width="60%">

## Re-enable the Quality Rule
It is possible to activate rules again, if they were disabled earlier.
* Consider need with product owner
* Product owner will prioritize implementation

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C7_Re-enable.jpg" alt="Re-enable rule - flowchart" width="60%">

## Delete Implemented Quality Rule
If there are no use for the quality rules anymore, the rules can be deleted. If some rules are deleted, it is important to inform customers so they can adapt their processes. 

* The development team can delete quality rule if there is a newer version of it.

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C6_Deletion.jpg" alt="Delete the rule - flowchart" width="60%">

## Edit Spelling of the Implemented Quality Rule
It is not possible to change defition of quality rule without creating new version, if it affects to the functionality of the application. 

Fields that must correspond to the functionality of the application: 
* Severity level
* Rule name
* Rule hierarchy
* FME implementation
* Implementation status
* Version

Fields that doesn’t affect functionality of the application: 
* Definition
* Error message
* Descriptive question
* Note
* Quality element
* Rule category

It is possible to make following changes without going through the theme: 
* Fixing typos
* Editing field that does not affect the functionality of the application

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C8_Typography.jpg" alt="Edit spelling - flowchart" width="60%">


# Constructing Quality Rules and Writing Structure
Quality rules are always written with same format according to [RuleSpeak](http://www.rulespeak.com/en/Basic%20RuleSpeak%20Dos%20and%20Donts%20v2-2-5.pdf)-guidelines. Consistent spelling is more transparent for all users, and makes reading quality report easier. 

## Usable key words for error messages and definitions
* Always use negative expression in error messages to describe what is incorrect. Please use keywords is/are not or cannot be.
* In definitions, please use keyword must.
* Numeral values will be written according to English grammar. Integers and values smaller than ten will be expressed as a text. Value ranges are in a numerical format. 

**Note** in some cases, error messages are already defined by FME transformer and thus they might not be formatted similarly. As a default, GeoE3 Quality Software do not re-format these messages.

## Error Concequences (Severity)

Severity level of quality rules can be FAIL, NOTE, FAIL/FIXED or ?. The type of severity level depends on the theme and the error type. Quality rules with severity level FAIL can interrupt the process of the feature, if it violates some other rules and cannot be fixed. If it is possile to fix the feautre automatically during the process, severity level is FAIL/FIXED. Other quality rules can cause a warning due to missing attribute information or erroneous topology, as an example. 

GeoE3 Quality Software contains a simple model where consequences of errors are modelled in a following way:

1) Rejective level quality rules reject a feature or the whole dataset if the it doesn’t meet specifications.  
    * Consequence of rejective errors in **testing environment** of geospatial data suppliers: only single feature will be rejected. The feature doesn’t proceed forward and you can inspect its details from the quality report. Other features will either pass the GeoE3 Quality Software or cause warnings. 
    * Consequence of rejective errors in **productional environment**: the whole dataset will be rejected if it contains at least one erroneous feature. That prevents the data from moving and keeps the output database consistent. Also, the topology stays coherent as it doesn’t get any missing values. You can see all rejections from the quality report afterwards. 

2) Some rules try to fix errorneous feature automatically. If fixing is possible, the error will be stored in the quality report and the feature will continue forward. 
    * Consequences are similar in both environments (testing and productional) at the moment.

3) Warning level quality rules will store the errors to the quality reports. The feature with the warning level quality error will continue its process as it doesn’t affect other rules.
    * Consequences are similar in both environments (testing and productional) at the moment.

4) Exception: Change detection radar
    * The features with the same ID or geometry in input datasets, will be rejected before the processing. That means these features doesn't proceed forward and the error will be stored to the quality report. In the case of ID or geometry duplicates, it is important to communicate with customers to ensure logical consistency.

**Note!** It is possible to use question mark (?) as severity level, if the rule is case-dependent or not implemented yet.  

# Quality Rules Excel Sheet
You can find the current version of the quality rules [here](https://github.com/opengeospatial/GEOE3). The reading instructions are provided within the file.

# Publishing Quality Rules
The quality rules will always be published at the same time, when the new application version is published. The end-user should have access to the document that defines the newest version of the quality rules corresponding to the quality software. That report will benefit end-users by helping them to respond and investigate the defined quality specification. It is important to describe quality of the assured data. 

* Rules are published every time, when the quality monitoring software are moved into the testing or production environment of geospatial data producters. 
* The publication of quality rules is always syncronized to the Excel. That means, they both has the same timestamp.
