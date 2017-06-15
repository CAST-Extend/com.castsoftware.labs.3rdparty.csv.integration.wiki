# Introduction

This extension brings tooling for third party results integration.
In general, third party tools compute quality rules and provides at least a rule name, a filename and a line number.
The rule name is used as the property name, declared in a partial metamodel.
An SDK extension

Rules are computed by Extension SDK at application level. Violations are attached to PeopleCode objects.

# CAST AIP compatibility

This extension is compatible with any version supporting Extension SDK (for the runtime part, running at application level).
The tooling is independent of the AIP version.

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.labs.3rdparty.csv.integration/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.labs.3rdparty.csv.integration/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.labs.3rdparty.csv.integration/blob/master/error.png)    | 

This compatibility is linked to the availability of the SQL procedure defining a custom set, for all file types (inheriting from category **APM Sources**). So the availability to other RDBMS is just a matter of porting this SQL function to PL/SQL or T-SQL.

The tooling, that is the generation of MetaModel.xml and Mater Files, is RDBMS agnostic.

# Installation instructions

not applicable, except for the application level code.
The tooling, located in generators folder, is designed to run interactively from Eclipse/PyDev.

# Configuration instructions

No specific configuration is required. The tooling is responsible to generate part of an extension, specific to an integration project.

# Operation instructions

-**provide a CSV file** : copy it any location, and reference it with **csv_filename** variable.
-**make sure the column names** (first line of the CSV file) match the default naming, or adapt the code for the specific column names.

| Column name                          | Mandatory / Optional| Column description                               |
| -------------------------------------|:-------------------:|:-------------------------------------------------|
| MasterFindingName                    | M                   | Rule id (string)                                 |
| Severity                             | O                   | Inverted to get the contribution weight          |
| FindingDescription                   | O                   | Rule description                                 |
| BusinessImpact                       | O                   | Violation impact = Rational                      |
| MasterFindingRemediationInstructions | O                   | Remediation instructions to fix a violation      |



# What results can you expect?

Files generated:
1. Partial metamodel
1. Master Files
The rules are all contributing to a custom Technical Criteria **"Secure Coding - XXXXXX "**.

# Limitations & potential evolutions

## Limitations

* all QR have same parent TC
* all QR have same scope
* all QR are of type scopeID/propID
* MasterFindingName must have no space. It is used direct to generate the propertyName, as well as Rule title.
* more to be listed...


## Potential evolutions

* list the "TODO:" in the Python module **generatesMetamodelAndMasterFilesFromCSV.py**
* run Master File compiler after Master Files generation, to produce the AdgConfigData.xml
* Generate the ADG .pck file refering the AdgConfigData.xml
* provide more samples (FxCop, PHPmd, Sonatype,..)
