## Export Instruments (Data Entry Forms)
There are no required/optional parameters for exporting Instruments.

## Export PDF File of Instruments
### Optional Parameters
* Instrument: The instrument name show in the second column of the Data Dictionary.
* Event: The specific event name (for longitudinal projects only).
* Record: The record ID. The record's name in the project.
* All Records: If this parameter is given any value, all instruments (and events, if longitudinal) and data from all records will be returned. Event, Record, and Instrument will be ignored if this parameter is passed.

## Export Instrument-Event Mappings
### Optional Parameters
* Arms: An array of arm number you want to pull events for. By default, all events will be pulled.

## Import Instrument-Event Mappings
### Required Parameters
* Data: The data for an arm you'd like to import. Check the "Import Instrument-Event Mappings" section of the REDCap API documentation for detailed info.