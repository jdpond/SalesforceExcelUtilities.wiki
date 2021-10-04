
SFDownloadFiles is an Excel Utility to download multiple files of all types from salesforce into a structured directory.

This utility was created to use a report of objects (Usually Cases) to download all files related to those objects into a structured directory with a folder for each object's files.

It works just as well if you just have a list of Content Document Links, or if you want, to download all files into the same directory.

Originally developed to meet [Legal Discovery Requests](https://blackstone.edu/legal-discovery-process/), it is also been used for Freedom of Information Act (-ish, Sunshine, . . .) requests.

Basically, if you give it a list of objects that you want all files related to those objects extracted, and a directory for each object you would like the files for each object to be loaded into, it will create (or use) the specified sub-directory and use a Salesforce Connected App to download all related files into those sub-directories.

## PREREQUISITES
1. Microsoft Excel (Business professional preferred)
1. Microsoft workstation (it may work on crApples, but don't bet on it)
1. [A SF REST Connected App)REST API Developer Guide - Quick Start](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/quickstart.htm)
1. A Salesforce account capable of OATH2 and Password and Token for that account (View Profile-->Settings-->My Personal Information-->Reset My Security Token 
1. A Salesforce User with Permissions necessary to access the desired CDLs and ContentVersion records
> * Apex REST Service
> * API Enabled
> * View All Data (Careful!)
> * Assigned Connected Apps-->[Connected App]
> * Access Libraries
## Directory Structure
SFDownloadFiles has a multi-tiered directory structure which is by default, 3 tiered:<br/>
`[root]-->[working]-->[file Directories, optional]`
### Root Directory
The root directory contains critical connection information that you almost NEVER want to go out - for example, the connection authentication configuration
### Working Directory
This is the base directory for the Excel Macro file, and the top level directory for all other relative sub-directories specified in the linked Objects List
### File Directories
File Directories are often sub-directories of the working directory.  If used like this, the entire working directory can be zipped (after cleaning of course) for distribution to the requesting party.

### Example

`../AllDownloadRoot/ThisRequest/[file directories]`

The Connection Configuration file would be resident in the [root] folder ("AllDownloadRoot"), The SFDownloadFiles.xlsm file (or whatever you choose to rename it to) would be in the [working] directory ("ThisRequest"), and when the workbook is run, a directory for each entry as found in the Directory Column is created and all files relating to that object ID are loaded into that directory.

So for the following (which is 3 Case Ids putting all documents related to each in the Directory defined by the CaseNumber

| Directory | LinkedEntityId     | Associated Docs |
|-----------|--------------------|-----------------|
| 000001    | 500xxxxxxxxxxx1AAY |                 |
| 000002    | 500xxxxxxxxxxx2AAY |                 |
| 000003    | 500xxxxxxxxxxx3AAY |                 |

would result in a directory structure of:
![Directory Structure](https://github.com/jdpond/SalesforceExcelUtilities/blob/main/SFDownloadFiles/docs/ExampleDirectoryStructure.png)

## Basic Setup

Six things need to be setup - The first two already discussed.
1. Salesforce Connected App in the Org
1. User with Appropriate permissions and access to the Connected App
1. Local Directory Structure with Excel Utility
1. SFDownloadFiles Authentication Configuration File
1. SFDownloadFiles Configuration Tables
1. List of Object Links and Download Directories
### Local Directory Structure with Excel Utility
Download and copy the Excel Macro Workbook into the working directory of the above Structure (.e.g, ../[root]/[working})
### SFDownloadFiles Authentication Configuration File

The authentication file contains information necessary to make and maintain an API REST Connection using OAUTH2.  The information necessary to complete this file is a combination of User Authentication and Connection Authentication.

There is a Connection Authentication information template (JSON format) which should be used to create the Connection configuration file (Default: ../[root]/SFDownloadConfig.json).  This file is found in the [root] folder to help prevent it from being accidently sent to the discovery recipient when the information is packaged.

There are two kinds of Connection Authentication information in this configuration file; User and App authentication.

The connection information is found in the OATH2(API (Enable OAuth Settings)-->Enable OAuth Settings) Connected App you set up previously.  I find it easiest to go to the App Manager in setup, select the connection, then click "View" in the drop-down.

The User Authentication information can be found in the User Settings and the "My Security Token" which is sent to that user when requested from within View Profile-->My Personal Information-->Reset My Security Token.
### SFDownloadFiles Configuration Tables
These Configuration tables can be found on the "SFDownload Parameters" worksheet in the SFDOWNLOAD_GLOBALPARAMS and the SFDOWNLOAD_SOURCESETTINGS Tables.  Do not change the name of this worksheets, the names of the tables, or the names of the parameters.  This sheet is protected so (by default) you can only change the parameter values themselves.

These parameters will work for the basic, un-modified download.  For advanced usage, see Advanced Features
## Advanced Features

