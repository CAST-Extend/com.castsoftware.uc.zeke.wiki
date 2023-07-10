Welcome to the com.castsoftware.uc.zeke wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
   - [Use Cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [Sample views in CAST Imaging](#imaging)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction
This extension adds support for the ZEKE scheduler. 

<a name="situation"></a>
# In what situation should you install this extension?
When your mainframe system uses the ZEKE scheduler

<a name="aipcompatibility"></a>
# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 to 8.3.50, and will be also in future versions.
It relies on Extension SDK.

<a name="supporteddbms"></a>
# Supported DBMS servers (for Quality Rules)  

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions

An Analysis Unit needs to be created, unless auto-discovery is activated by adding the following to the code-scanner-config.xml file:

`
<discoverer extensionId="com.castsoftware.uc.zeke" dmtId="zekefilediscoverer" fileExtensions=".ZEKE;.zeke;" label="ZEKE"/>
`

in section:

`
<packages>
  <package packageType="delivery.SourceFilesPackage" extractorType="dmtdevfolderextractor.SourceFolderExtractor">
`

<a name="operation"></a>
# Operation instructions
<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Run a normal analysis.   

<a name="analysis"></a>
## Analysis processing
  

<a name="checks"></a>
## Checks to be performed upon analysis
 
You can check how many objects and links have been created, both in the AU log and the ApplicationExtensions log

<a name="expect"></a>
# What results can you expect?
Custom objects and links will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 2106007     |<img src="https://github.com/CAST-Extend/com.castsoftware.uc.zeke/blob/main/Configuration/Languages/ZEKE/res/ZEKEEvent.ico" alt="ZEKE Event" width="32" height="32"> |ZEKE Event        |
| 2106008     | <img src="https://github.com/CAST-Extend/com.castsoftware.uc.zeke/blob/main/Configuration/Languages/ZEKE/res/ZEKEJob.ico" alt="ZEKE Jobs" width="32" height="32">  |ZEKE Job      |
| 2106008     | <img src="https://github.com/CAST-Extend/com.castsoftware.uc.zeke/blob/main/Configuration/Languages/ZEKE/res/ZEKESection.ICO" alt="ZEKE Section" width="32" height="32">  |ZEKE Section    |

<a name="links"></a>
## List of links created by the extension   
| link type       | Caller type      | Callee type     | Detection pattern (as of v1.0.0)                                | 
| ----------------|:-----------------|:----------------|:----------------------------------------------------------------|
| referLink       | ZEKE Event       | ZEKE Job        |                                                                 |
| fireLink        | ZEKE Event       | ZEKE Event      |                                                                 |
| callLink        | ZEKE Job         | JCL Job         |                                                                 |


<a name="graphical"></a>
## Sample graphical view in Enlighten

TODO: insert a graphical view here

<a name="imaging"></a>
## Sample views in CAST Imaging

TODO: insert a view

<a name="knownIssues"></a>
# Known issues

- none issue known  

<a name="limitations"></a>
# Limitations and potential enhancements

- none   

<a name="rn"></a>
# Release Notes
## Version 1.0.2
First version published   


