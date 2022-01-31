# Background

This wiki page has been developed in the GeoE3 project for helping data producers, data suppliers, data integrators and data users to manage data quality using quality rules. This approach was originally developed in ESDIN project followed by ELF project. Quality rules then were further developed by the National Land Survey of Finland. The quality rules are partially based on the OGC CityGML Conceptual Model and Encoding Standard, and the book 'Modeling Guide for 3D Objects' produced by SIG3D Quality Working Group in 2014.

The goals of GeoE3 (Geospatially Enabled Ecosystem for Europe) -project are 
1) to enhance accessibility and interoperability of the geospatial and other data, 
2) to dynamically harmonize the geospatial data based on use cases and new APIs, and 
3) to build an ecosystem based on national platforms. 
The project started October 2020 and will last 3 years. More info on the project [website](https://geoe3.eu/blog/) and [main wiki page](https://github.com/opengeospatial/GEOE3/wiki).

This wiki includes general information about quality rules and how to use them in the context of GeoE3 quality software. If you are interested in the process point of view, see [this page](https://github.com/opengeospatial/GEOE3/wiki/Data-Quality-Assurance/)

Quality rules are based on general management of quality in data provider organization. GeoE3 approach on quality is part of the ETL (Extract, Transform and Load) process and is illustrated by the [business architecture](https://github.com/opengeospatial/GEOE3/wiki/Business-Architecture) and [service architecture](https://github.com/opengeospatial/GEOE3/wiki/Service-Architecture).

# Theoretical Background of Quality Elements

There are several definitions for data quality depending on the perspective, use cases, roles or the life-cycle phase. For example, data suppliers compare data set to its conceptual model and criteria, whereas end-user compare data to its use case and usability. Data has high quality, if its user say so. 

According to the ISO 19157 standard, the quality of geospatial data can be assessed with the help of the data quality information model. In addition of the metadata quality, the model consists of five quality components: 1) Completeness, 2) Positional accuracy, 3) Thematic quality, 4) Temporal quality and 5) Logical consistency. Each of them has a few quality elements, like omission and commission. 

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
            <td>Data is in appropriate format and thus can be used</td>
        </tr>
        <tr>
            <td>Topological consistency</td>
            <td>Correctness of the explicitly encoded topological relations and characteristics of the data</td>
        </tr>
    </tbody>
</table>

The quality rules are focused mainly on logical consistency component as they can be fully automatized for complete datasets. Also, the logical consistency is the only mandatory component, when others are negotiable and usually depending on the agreed threshold. 

It should be noted that correctness errors may cause completeness errors. For example, if some attribute is missing, it is more like conceptual error than omission because the data set does not comply with its conceptual schema. 

The rules can be applied automatically to data sets by using an ETL-software (e.g. FME). 

# Controlling Excel Spreadsheet of the Quality Rules

These instructions apply mainly for the Excel sheet used in the GeoE3 project. You can find the Excel from the [main page](https://github.com/opengeospatial/GEOE3). In the same page, you can also find instructions controlling quality rules in the FME implementation.

## Definitions
|Concept|Definitions|
|:---|:---|
|**Excel sheet of quality rules**|Excel file that contains definitions of the quality rules. It is stored in the GitHub to ensure that newest version is always achievable for every user. It is forbidden to keep local copy of the file and modify it over time without saving newest version to online after every edit session.|
|**Implementation status**|Implementation status is a value domain representing implementation phase and life cycle. See [Implementation status](#Implementation-status).|
|**Version**|Quality rule version. Version number increases every time when quality rule is modified in the quality software. See [Version control](#version-control)|
|**Quality rule ID**|Quality rule ID is an identification value that identifies the present version of the rule.|
|**Severity level**|Severity level can be either FAIL, FIXED, NOTE or ? depending on how the quality software will process the feature. If severity level is FAIL, quality software will discard feature if it does not apply with the rule. See [Severity levels](#error-concequences-severity).|
|**GeoE3 quality software**|Example FME based program, which applies quality rules automatically for to the data sets.|
|**Integration database**|Database that contains different types of data sets from several sources and/or authors.|

## Implementation status

Implementation status tells the current status of the rule in the GeoE3 quality software. You can set the status by using drop-down menus in Excel or typing the status directly into the cell. Excel will allow only the pre-defined names. 

|Status|Definition|
|:---|:---|
|**Draft**|The development team can create new rules, which will automatically belongs to the draft phase at first. You can freely modify draft rules without creating a new version because they are not implemented yet. The rules in the draft phase will be defined for the possible implementation.|
|**Definition ready**|When the draft is complete, the status of implementation changes. The rule to be accepted for the definition is placed in the ’definition ready’ state for waiting for a review of the other stakeholders.|
|**In the work queue**|If the rule and its definition are commonly accepted by all stakeholders, the rule will be set into ’in the work queue’ state. In this case, the product owner will prioritize the rule and it will move further into the ’under implementation’ category.| 
|**Under implementation**|The status will change into ’Under implementation’ when the rule moves into the development period.|
|**Implemented**|The rule is implemented on the application and it will be published to the users together with the next application version.|
|**Deletion**|Implemented rule or some version of it will be completely removed from the quality software. The corresponding row in Excel will remain but the status will change to ’Deletion’. Also, removed rules will move into the ’deleted rules’ tab in Excel.|
|**Disabled**|Implemented rule is disabled temporarily and the GeoE3 Quality Software doesn’t check the rule. The application implementation is not removed, which means you can easily reactivate the rule.|

## Version Control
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
2) **The newest versions of quality rules are stored into the Excel file**
  * Creating a new quality rule or editing existing rule starts always on a new row. 
    * Every new rule has unique identifier and a name.
    * When the existing rule is modified, version number will increase.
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
2. [Change implemented quality rule (published rule)](#Change-Implemented-Quality-Rule-Published-Rule)
3. [Change or delete quality rule under implementation (unpublished rule)](#Change-or-Delete-the-Rule-under-Implementation-Unpublished-Rule)
4. [Disable quality rule](#Disable-the-Quality-Rule)
5. [Re-enable quality rule](#Re-enable-the-Quality-Rule)
6. [Delete implemented quality rule](#Delete-Implemented-Quality-Rule)
7. [Edit spelling of implemented quality rule](#Edit-Spelling-of-the-Implemented-Quality-Rule)

## Create New Quality Rule

If there is no similar implemented rule, you can create a new one. <br><br>
New quality rule will be always written on a new row in Excel. The row contains at least the necessary information of the rule:
* The rule gets the unique identifier (ID) and the name
* How the rule is implemented into GeoE3 quality software (E.g. name of the transformer or the function in FME)
* Definition and error message are written according to the RuleSpeak-practicalities 
* Severity level
* Implementation status
* Version number

Simple flowchart:

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C2_Create_New_Rule.jpg" alt="Create new rule - flowchart" width="60%">

Detailed flowchart: 

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C2_Create_New_Rule_DETAILED.jpg" alt="Create new rule - detailed flowchart" width="60%">

## Change Implemented Quality Rule (Published Rule)

Modifying already implemented and published quality rule could be necessary if someone wants to change the definition or the description of the rule. The process can be applied when: 
* an attribute information or a theme changes, which affects to the rule (new version to a new row)
* the severity level changes (new version to a new row)
* the logic of the implemented rule changes (new version to a new row)
* the logic of the error message changes (edit the same row)
* the spelling changes, but logic remains the same (edit the same row)


Simple flowchart:

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C3_Modify_implemented_rule.jpg" alt="Modify implemented rule - flowchart" width="60%">

Detailed flowchart:

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C3_Modify_implemented_rule_DETAILED.jpg" alt="Modify implemented rule - detailed flowchart" width="60%">


## Change or Delete the Rule under Implementation (Unpublished Rule)
Changing the rule during the implementation can be necessary if there are need for changes, and the new quality rule or the new version has been moved into implementation phase

* Consider demand with the product owner
* The product owner submits changes to the team for the implementation

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C4_Change_or_delete_the_rule_under_implementation.jpg" alt="Change or delete the rule - flowchart" width="60%">

## Disable the Quality Rule
It is possible to disable quality rule temporarily. That might happen if there is need to collect new attribute information, or if the rule is not relevant for the certain dataset, as an example. 

* Consider demand with the product owner
* The product owner prioritize disabling

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C5_Disable.jpg" alt="Disable rule - flowchart" width="60%">

## Re-enable the Quality Rule
It is possible to activate rules again, if they were disabled earlier.
* Consider need with the product owner
* The product owner will prioritize implementation

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C7_Re-enable.jpg" alt="Re-enable rule - flowchart" width="60%">

## Delete Implemented Quality Rule
If there are no use for the quality rules anymore, the rules can be deleted. If some rules are deleted, it is important to inform customers so they can adapt their processes. Note that deleting some rule can affect to the results of the another rules.

* The development team can delete quality rule if there is a newer version of it.

<img src="https://github.com/opengeospatial/GEOE3/blob/main/wiki_images/C6_Deletion.jpg" alt="Delete the rule - flowchart" width="60%">

## Edit Spelling of the Implemented Quality Rule
It is not possible to change defition of quality rule without creating new version, if it affects to the functionality of the application. 

Fields that must correspond to the functionality of the application: 
* Severity level
* Rule name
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

Severity level of quality rules can be FAIL, NOTE, FIXED or ?. The type of severity level depends on the theme and the error type. Quality rules with severity level FAIL can interrupt the process of the feature, if it violates some other rules and cannot be fixed. If the FME can fix the feature automatically during the process, severity level is FIXED. Other quality rules can cause a warning e.g. due to missing attribute information or erroneous topology.

GeoE3 Quality Software contains a simple model where consequences of errors are modelled in a following way:

1) Rejective level quality rules reject a feature or the whole dataset if it doesn’t meet specifications.  
    * Consequence of rejective errors in **the testing environment** of geospatial data suppliers: only single feature will be rejected. The feature doesn’t proceed forward and you can inspect its details from the quality report. Other features will either pass the GeoE3 Quality Software or cause warnings. 
    * Consequence of rejective errors in **the productional environment**: the whole dataset will be rejected if it contains at least one erroneous feature. That prevents the data from moving and keeps the output database consistent. Also, the topology stays coherent as it doesn’t get any missing values. You can see all rejections from the quality report afterwards. 

2) Some rules try to fix errorneous feature automatically. If fixing is possible, the error will be stored in the quality report and the feature will continue forward. 
    * Consequences are similar in both environments (testing and productional) at the moment.

3) Warning level quality rules will store the errors to the quality reports. The feature with the warning level quality error will continue its process as it doesn’t affect other rules.
    * Consequences are similar in both environments (testing and productional) at the moment.

4) Exception: Change detection radar
    * The features with the same ID or geometry in input datasets, will be rejected before processing. That means these features doesn't proceed forward and the error will be stored to the quality report. In the case of ID or geometry duplicates, it is important to communicate with customers to ensure logical consistency.

**Note!** It is possible to use question mark (?) as severity level, if the rule is case-dependent or not implemented yet.  

# Publishing Quality Rules
The quality rules will always be published at the same time, when the new application version is published. The end-user should have access to the document that defines the newest version of the quality rules corresponding to the quality software. That report will benefit end-users by helping them to respond and investigate the defined quality specification. It is important to describe quality of the assured data. 

* Rules are published every time, when the quality monitoring software are moved into the testing or production environment of geospatial data producters. 
* The publication of quality rules is always syncronized to the Excel. That means, they both has the same timestamp.


# Quality Rules Excel Sheet
You can find the current version of the quality rules [here](https://github.com/opengeospatial/GEOE3). The reading instructions are provided within the file.
