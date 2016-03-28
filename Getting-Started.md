**Contents**

1. [Project structure](#project-structure)
2. [Pre-requisites](#pre-requisites)
3. [Installation](#installation)

## Project structure

This project consists from next main projects (i.e. libraries):

Library                      | Description 
-----------------------------|-------------
**Untech.SharePoint.Common** | Contains all meta-models, query models, field converters. Includes common logic and interfaces.
**Untech.SharePoint.Client** | CSOM-specific code.
**Untech.SharePoint.Server** | SSOM-specific code.

And it also includes next test projects:
* Untech.SharePoint.Common.Test
* Untech.SharePoint.Client.Test
* Untech.SharePoint.Server.Test


## Pre-requisites

**Untech.SharePoint.Common** dependencies:
* [Newtonsoft.Json](https://www.nuget.org/packages/newtonsoft.json/)

**Untech.SharePoint.Client** dependencies:
* Untech.SharePoint.Common
* [Microsoft.SharePoint.Client.dll](https://www.nuget.org/packages/Microsoft.SharePointOnline.CSOM/). 

**Untech.SharePoint.Server** dependencies:
* Untech.SharePoint.Common
* Microsoft.SharePoint.dll


## Installation

Installation will depend on object model you use: 

* To install library and all dependencies for **Client Object Model**, run the following [NuGet](https://nuget.org) command:

	```powershell
		Install-Package Untech.SharePoint.Client
	```	

* To install library and all dependencies for **Server Object Model**, use the following [NuGet](https://nuget.org) command:

	```powershell
		Install-Package Untech.SharePoint.Server
	```
