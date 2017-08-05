## Export Instruments (Data Entry Forms)
Returns an array of objects representing all instruments in the project. The objects contain both the `instrument_name` and `instrument_label`.

### Method Usage
```javascript
    redcap.instruments.export (null, function (err, res) {
      expect (err).to.be.null;
      expect (res).to.not.be.null;
      expect (res).to.be.an ('array');
      done ();
    });
```

There are no required/optional parameters for exporting Instruments.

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

## Export Instrument-Event Mappings
Exports an array of objects that represent the instrument-event mappings for the project.

### Method Usage
```javascript
    var params = {
      arms: [1]
    };

    redcap.instruments.exportMappings (params, function (err, res) {
      expect (err).to.be.null;
      expect (res).to.not.be.null;
      expect (res).to.be.an ('array');
      done ();
    });
```

### Optional Parameters
* ```arms```: An array of arm numbers you want to pull events for. By default, all events will be pulled.

## Import Instrument-Event Mappings
Allows the user to import an array of objects that represent the instrument-event mappings for the project. Returns the number of updated mappings.

### Method Usage
```javascript
      var params = {
        data: [
          {
            "arm_num": 1,
            "unique_event_name": "event_1_arm_1",
            "form": "test_followup_survey"
          }
        ]
      };

      redcap.instruments.importMappings (params, function (err, res) {
        expect (err).to.be.null;
        expect (res).to.equal (1);
        done ();
      });
```

### Required Parameters
* ```data```: The data for an arm you'd like to import. Check the "Import Instrument-Event Mappings" section of the REDCap API documentation for detailed info.