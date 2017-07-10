## Export Metadata
Exports all metadata for the project.

### Method Name
* ```export```

### Optional Parameters
* ```fields```: An array containing the specific field(s) for which you want to retrieve data from.
* ```forms```: An array containing the form(s) for which you want to retrieve metadata from.

## Import Metadata
Allows the user to import metadata for the project. If REDCap works as intended, it should create a snapshot of the data dictionary before this method is called, should you import bad data.
### Method Name
* ```import```

### Required Parameters
* ```data```: The formatted data that will be imported. Please check REDCap's API documentation for a full explanation of the formatting for your input.