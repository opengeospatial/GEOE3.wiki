# Background

This wiki page has been developed in the GeoE3 project for helping data producers, data suppliers, data integrators and data users to manage data quality using quality rules. This approach was originally developed in ESDIN project followed by ELF project. Quality rules then were further developed by the National Land Survey of Finland. The quality rules are partially based on the OGC CityGML Conceptual Model and Encoding Standard, and the book 'Modeling Guide for 3D Objects' produced by SIG3D Quality Working Group in 2014, and 

The goals of GeoE3 (Geospatially Enabled Ecosystem for Europe) -project are 
1) to enhance accessibility and interoperability of the geospatial and other data, 
2) to dynamically harmonize the geospatial data based on use cases and new APIs, and 
3) to build an ecosystem based on national platforms. 
The project started October 2020 and will last 3 years. More info on the project [website](https://geoe3.eu/blog/) and [main wiki page](https://github.com/opengeospatial/GEOE3/wiki).

This wiki includes operational processes, which support publishing actively used quality rules for customers/users and avoid controlling conflicts. This wiki does not include instruction for using GeoE3 Quality Software. If you are interested in quality rules generally, see [quality rules](https://github.com/opengeospatial/GEOE3/wiki/Quality_Rules/).

# Data Quality Evaluation Process and Roles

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