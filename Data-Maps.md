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

