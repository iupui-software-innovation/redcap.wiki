Exports a PDF file with the project's instruments. If certain optional parameters are added, you can specify what instruments and records you want to use.

### Optional Parameters
* ```allRecords```: If this parameter is given any value, all instruments (and events, if longitudinal) and data from all records will be returned. Event, Record, and Instrument will be ignored if this parameter is passed.
* ```event```: The specific event name (for longitudinal projects only).
* ```instrument```: The instrument name show in the second column of the Data Dictionary.
* ```record```: The record ID. The record's name in the project.

### Return Value
* Return a PDF File contatining project instruments.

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
      // error containts oprtional errors
      if (err) {
          // handle error
      }
      else {
          // res is return value
          console.log (res);
      }
    });
```
