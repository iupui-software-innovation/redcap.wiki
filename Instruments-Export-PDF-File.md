
## Export PDF File of Instruments
Exports a PDF file with the project's instruments. If certain optional parameters are added, you can specify what instruments and records you want to use as well as where to save the file.

### Method Usage
```javascript
    var params = {
      instrument: '',
      event: '',
      record: '',
      directory: '',
      fileName: 'test'
    };

    redcap.instruments.exportPdf (params, function (err, res) {
      expect (err).to.be.null;
      done ();
    });
```

### Required Parameters
* ```fileName```: Name of the PDF file.

### Optional Parameters
* ```allRecords```: If this parameter is given any value, all instruments (and events, if longitudinal) and data from all records will be returned. Event, Record, and Instrument will be ignored if this parameter is passed.
* ```directory```: The location where you want the file to be placed. If nothing is given, it will default to the root directory of redcap.js.
* ```event```: The specific event name (for longitudinal projects only).
* ```instrument```: The instrument name show in the second column of the Data Dictionary.
* ```record```: The record ID. The record's name in the project.

