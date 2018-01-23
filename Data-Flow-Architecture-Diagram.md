![Data Flow Architecture Diagram](https://dl.dropboxusercontent.com/s/6xfjkr367antngi/Data%20Flow-Architecture.png?dl=0)

## Overview

Data Flow is a multi-tier application to facilitate the automation of spreadsheet data (CSV/Excel files) conversion into the Ed-Fi ODS API format.  It is .NET C# application and designed to run on Microsoft Azure, Windows Virtual Machines and/or 

## Janitors

* File Transport janitor - connects to a pre-determined SFTP or FTPS location and pulls CSV/Excel files based on the provided file mask.

* Transform / Load janitor - processes files pulled by the File Transport component and loads them into the Ed-Fi API.  The Transform / Load component uses data maps as defined in the Data Flow database to convert data into the Ed-Fi format.

* Reporting / Cleanup janitor - sends a daily report on operations within Data Flow.  Also cleans up older data files based on configurable 

