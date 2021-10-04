
SFDownloadFiles is an Excel Utility to download multiple files of all types from salesforce into a structured directory.

This utility was created to use a report of objects (Usually Cases) to download all files related to those objects into a structured directory with a folder for each object's files.

It works just as well if you just have a list of Content Document Links, or if you want, to download all files into the same directory.

Originally developed to meet [Legal Discovery Requests](https://blackstone.edu/legal-discovery-process/), it is also been used for Freedom of Information Act (-ish, Sunshine, . . .) requests.

Basically, if you give it a list of objects that you want all files related to those objects extracted, and a directory for each object you would like the files for each object to be loaded into, it will create (or use) the specified sub-directory and use a Salesforce Connected App to download all related files into those sub-directories.

## PREREQUISITES
1. Microsoft Excel (Business professional preferred)
1. Microsoft workstation (it may work on crApples, but don't bet on it)
1. [REST API Developer Guide - Quick Start](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/quickstart.htm)
1. A Salesforce Connected App
1. A Salesforce User with Permissions necessary to access the desired CDLs and ContentVersion records
> * Apex REST Service
> * API Enabled
> * View All Data (Careful!)
> * Assigned Connected Apps-->[Connected App]
> * Access Libraries
## Directory Structure
SFDownloadFiles has a multi-tiered directory structure which is by default, 3 tiered:
root-->working-->file Directories
### Root Directory
The root directory contains critical connection information that you almost NEVER want to go out - for example, the connection authentication configuration
### Working Directory
This is the base directory for the Excel Macro file, and the top level directory for all other relative sub-directories specified in the linked Objects List
### File Directories
File Directories are often sub-directories of the working directory.  If used like this, the entire working directory can be zipped (after cleaning of course) for distribution to the requesting party.

### Example

`../AllDownloadRoot/ThisRequest/[file directories]`

The Connection Configuration file would be resident in AllDownloadRoot, The SFDownloadFiles.xlam file (or whatever you choose to rename it to) would be in the "This Request" directory, and when the download is run, a directory for each entry as found in the Directory Column is created and all files relating to that object ID are loaded into that directory.

So for the following (which is 3 Case Ids putting all documents related to each in the Directory defined by the CaseNumber

| Directory | LinkedEntityId     | Associated Docs |
|-----------|--------------------|-----------------|
| 000001    | 500xxxxxxxxxxx1AAY |                 |
| 000002    | 500xxxxxxxxxxx2AAY |                 |
| 000003    | 500xxxxxxxxxxx3AAY |                 |

would result in a directory structure of:
![Directory Structure](https://github.com/jdpond/SalesforceExcelUtilities/blob/main/SF_Download_Related_Documents/docs/ExampleDirectoryStructure.png)
