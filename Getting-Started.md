#### Contents

1. [Project structure](#project-structure)
2. [Pre-requisites](#pre-requisites)
3. [Installation](#installation)

## Project structure

This project consists from next main projects (i.e. libraries):

* **Untech.SharePoint.Common** - Contains all meta-models, query models, field converters. Includes common logic and interfaces.
* **Untech.SharePoint.Client** - CSOM-specific code.
* **Untech.SharePoint.Server** - SSOM-specific code.
* **Untech.SharePoint.Common.Test** - contains tests for code from Common lib, includes additional test tools, test data generators and API specifications.
* Untech.SharePoint.Client.Test - comprises tests for Client-specific code and specification-based tests.
* Untech.SharePoint.Server.Test - includes tests for Server-specific code and specification-based tests.

**[Back to Top](#contents)**

## Pre-requisites

**Untech.SharePoint.Common** dependencies:
* [Newtonsoft.Json ver. 9.0](https://www.nuget.org/packages/newtonsoft.json/)

**Untech.SharePoint.Client** dependencies:
* Untech.SharePoint.Common
* [Microsoft.SharePoint.Client.dll ver. 16.1](https://www.nuget.org/packages/Microsoft.SharePointOnline.CSOM/). 

**Untech.SharePoint.Server** dependencies:
* Untech.SharePoint.Common
* Microsoft.SharePoint.dll ver 16.1.

**NOTE:** Detailed info about dependencies and their version can be checked in NuGet:
* [Common](https://www.nuget.org/packages/Untech.SharePoint.Common/)
* [Client](https://www.nuget.org/packages/Untech.SharePoint.Client/)
* [Server](https://www.nuget.org/packages/Untech.SharePoint.Server/)

**[Back to Top](#contents)**

## Installation

Installation will depend on object model you use: 

* To install library and all dependencies for **Client Object Model**, run the following [NuGet](https://nuget.org) command:

	```powershell
		Install-Package Untech.SharePoint.Client
	```	

* And for **Server Object Model** next [NuGet](https://nuget.org) command can be used:

	```powershell
		Install-Package Untech.SharePoint.Server
	```

**[Back to Top](#contents)**