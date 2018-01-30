![Data Flow Architecture Diagram](https://dl.dropboxusercontent.com/s/6xfjkr367antngi/Data%20Flow-Architecture.png?dl=0)

## Overview

Data Flow is a multi-tier application to facilitate the automation of spreadsheet data (CSV/Excel files) conversion into the Ed-Fi ODS API format.  Data Flow is a .NET C# application and designed to run on Microsoft Azure, Windows Virtual Machines and/or physical machines running Windows Server.

## Platform

* Ed-Fi Operational Data Store API  - Data Flow requires the [Ed-Fi ODS API](https://www.ed-fi.org/what-is-ed-fi/ed-fi-technology/) as a platform for secure data storage and access.  The Ed-Fi Alliance has provided a data standard and full stack technology set for K-12 education serving entities to manage multiple sources of information.  The Ed-Fi ODS API stack requires Windows Server with IIS and Microsoft SQL Server or can be deployed to Microsoft Azure.

* Data Flow has its own MS SQL database for local configuration and job status information.  Data Flow will also need access to an Azure storage account or local file directory for storage of source files.

## Janitors

Data Flow's janitors are C# command line applications that process data in the various stages of workflow.  Each janitor can be deployed under Windows Task Scheduler or as Azure App Service WebJobs.

* File Transport janitor - connects to a pre-determined SFTP or FTPS location and pulls CSV/Excel files based on the provided file mask.  The Data Flow stack contains a prototype of a Google Chrome extension that automates GET and POST operations from web sites as an additional method to obtain source data.

* Transform / Load janitor - processes files pulled by the File Transport component and loads them into the Ed-Fi API.  The Transform / Load component uses data maps as defined in the Data Flow database to convert data into the Ed-Fi format.

* Reporting / Cleanup janitor - sends a daily report on operations within Data Flow.  Also cleans up older data files based on configurable number of days to keep source data.

## Administration Panel

Data Flow contains a C# ASP.NET administration panel to manage the various functions for the application.  The Admin Panel is either deployed under Microsoft IIS or Azure App Services.  With the Admin Panel, one can:

* Configure data agents to obtain data at pre-determined times.
* Map source data to the Ed-Fi ODS API using JSON-based data maps.
* View and control job status information for configured data agents.
* View roster and assessment data stored within the Ed-Fi ODS API.

![Data Flow Key Concepts](https://dl.dropboxusercontent.com/s/a7b0z7ox826uujz/dataflow-key-concepts.png?dl=0)

