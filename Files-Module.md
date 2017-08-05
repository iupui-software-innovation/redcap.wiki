## Export File
Exports a file for a given record, field, and event. Currently, the file can only be exported to the root directory of the redcap.js module.
### Method Usage
```javascript
    var params = {
      record: '1',
      field: 'testfile',
      event: 'event_1_arm_1',
      directory: '',
      repeat_instance: ''
    };

    redcap.files.export (params, function (err, res) {
      expect (err).to.be.null;
      expect (res).to.not.be.null;
      done ();
    });
```

### Required Parameters
* ```record```: The record of the file you want to export.
* ```field```: The name of the field where the file is saved.
* ```event```: (Only for longitudinal projects, leave as a blank string otherwise) The unique event name.
* ```repeat_instance```: (Only for projects with repeating instruments or events) The repeat instance number of the repeating event/instrument. Default value is ```1```.

## Import File
Imports a file provided by the user to a given record, field, and event.
### Method Usage
```javascript
    var params = {
      file: 'filesImportTestFile.txt',
      directory: '',
      record: '1',
      field: 'testfile',
      event: 'event_1_arm_1',
      repeat_instance: 1
    };

    redcap.files.import(params, function (err, res) {
      expect (err).to.be.null;
      expect (res).to.not.be.null;
      done ();
    });
```

### Required Parameters
* ```record```: The record you'd like to import your file to.
* ```field```: The name of the field where the file will be saved.
* ```event```: (Only for longitudinal projects, leave as a blank string otherwise) The unique event name.
* ```repeat_instance```: (Only for projects with repeating instruments or events) The repeat instance number of the repeating event/instrument. Default value is ```1```.
* ```file```: The filename (including the extension) of the file you want to import.
* ```directory```: The location of the file within the filesystem. If no directory is given, the module will check the root directory of redcap.js by default.

## Delete File
Deletes a file at a given record, field, and event.
### Method Usage
```javascript
    var params = {
      record: '1',
      field: 'testfile',
      event: 'event_1_arm_1',
      repeat_instance: '1'
    };

    redcap.files.delete (params, function (err, res) {
      expect (err).to.be.null;
      done ();
    });
```

### Required Parameters
* ```record```: The record of the file you want to delete.
* ```field```: The name of the field where the file is located.
* ```event```: (Only for longitudinal projects, leave as a blank string otherwise) The unique event name.
* ```repeat_instance```: (Only for projects with repeating instruments or events) The repeat instance number of the repeating event/instrument. Default value is ```1```.