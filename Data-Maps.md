**Note:  work in progress**

## Overview

Data Flow uses JSON-based data maps to convert source CSV data to the Ed-Fi API.  Each data map mirrors the Ed-Fi API endpoint payload as described by Swagger/OpenAPI metadata and extends additional attributes for data mapping and transformation.

## Sample Data Map

Below is a sample data map for the [Students Ed-Fi API endpoint](https://apidocs.ed-fi.org/index.html?url=https://api.ed-fi.org/api/metadata/resources/api-docs#!/students/postStudents).  Notice that the overall body matches /students POST operation and adds additional attributes for processing source data. 

```
{
	"studentUniqueId": {
		"data-type": "string",
		"source": "column",
		"source-column": "ID"
	},
	"firstName": {
		"data-type": "string",
		"source": "column",
		"source-column": "First Name"
	},
	"lastSurname": {
		"data-type": "string",
		"source": "column",
		"source-column": "Last Name"
	},
	"sexType": {
		"data-type": "string",
		"source": "static",
		"value": "Not Selected"
	},
	"birthDate": {
		"data-type": "date-time",
		"source": "column",
		"source-column": "DOB"
	},
	"hispanicLatinoEthnicity": {
		"data-type": "boolean",
                "source": "lookup-table",
                "source-table": "assess-ethnicity",
                "source-column": "Ethnicity",
                "default": "false"
	}
}
```

## Format

Below are possible configurations for each field:

### static

| Field Name | Value(s) | Purpose  |
| --- |---| ---|
| data-type     | string, integer, date-time, boolean | Matches Ed-Fi API data type as provided by Swagger |
| source      | static       |  Specifies a static field for data submission |
| value | static value of data to provide API      | Provides a value for data submission |

### column

| Field Name | Value(s) | Purpose  |
| --- |---| ---|
| data-type     | string, integer, date-time, boolean | Matches Ed-Fi API data type as provided by Swagger |
| source      | column       |  Specifies field will obtain information from source data rows |
| source-column | header column name | Provides a value for data submission |
| default | static value of data if row is null | Provides a value for data submission |

### lookup-table

| Field Name | Value(s) | Purpose  |
| --- |---| ---|
| data-type     | string, integer, date-time, boolean | Matches Ed-Fi API data type as provided by Swagger |
| source      | lookup-table       |  Specifies field will obtain information from source data and transform it according to a lookup table |
| source-table | "table" name within lookup configuration | Provides a value for data submission |
| source-column | header column name | Provides a value for data submission |
| default | static value of data | Provides a value for data submission |
