## Export File
Exports a file for a given record, field, and event. Currently, the file can only be exported to the root directory of the redcap.js module.
### Method Name
* ```export```

### Required Parameters
* ```record```: The record of the file you want to export.
* ```field```: The name of the field where the file is saved.
* ```event```: (Only for longitudinal projects, leave as a blank string otherwise) The unique event name.
* ```repeat_instance```: (Only for projects with repeating instruments or events) The repeat instance number of the repeating event/instrument. Default value is ```1```.

## Import File
Imports a file provided by the user to a given record, field, and event.
### Method Name
* ```import```

### Required Parameters
* ```record```: The record you'd like to import your file to.
* ```field```: The name of the field where the file will be saved.
* ```event```: (Only for longitudinal projects, leave as a blank string otherwise) The unique event name.
* ```repeat_instance```: (Only for projects with repeating instruments or events) The repeat instance number of the repeating event/instrument. Default value is ```1```.
* ```file```: The name of the file you want to import. Currently, the file must be placed in the root directory of redcap.js to work.
## Delete File
Deletes a file at a given record, field, and event.
### Method Name
* ```delete```

### Required Parameters
* ```record```: The record of the file you want to delete.
* ```field```: The name of the field where the file is located.
* ```event```: (Only for longitudinal projects, leave as a blank string otherwise) The unique event name.
* ```repeat_instance```: (Only for projects with repeating instruments or events) The repeat instance number of the repeating event/instrument. Default value is ```1```.