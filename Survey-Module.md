## Export Survey Link
Exports a string containing a link to a given survey.

### Method Name
* ```exportLink```

### Required Parameters
* ```instrument```: The instrument name show in the second column of the Data Dictionary.
* ```event```: The specific event name (for longitudinal projects only).
* ```record```: The record ID. The record's name in the project.
* ```repeat_instance```: The repeat instance number of the repeating event (longitudinal only) or the repeating instrument (classic or longitudinal). This is only for projects with repeating instruments/events. The default value is '1'.

## Export Survey Participants List
Exports an array of objects representing participants in a given instrument and event.

### Method Name
* ```exportParticipants```

### Required Parameters
* ```instrument```: The instrument name show in the second column of the Data Dictionary.
* ```event```: The specific event name (for longitudinal projects only).

## Export Survey Queue Link
Exports a string containing a link to the Survey Queue if your project has the Survey Queue feature enabled.

### Method Name
* ```exportQueueLink```

### Required Parameters
* ```record```: The record ID. The record's name in the project.

## Export Survey Return Code
Exports a string that contains a unique return code for a given record and instrument. The 'Save & Return Later' feature must be enabled in the instrument settings.

### Method Name
* ```exportReturnCode```

### Required Parameters
* ```instrument```: The instrument name show in the second column of the Data Dictionary.
* ```event```: The specific event name (for longitudinal projects only).
* ```record```: The record ID. The record's name in the project.
* ```repeat_instance```: The repeat instance number of the repeating event (longitudinal only) or the repeating instrument (classic or longitudinal). This is only for projects with repeating instruments/events. The default value is '1'.