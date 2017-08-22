Imports a file provided by the user to a given record, field, and event.

### Required Parameters
* ```record```: The record you'd like to import your file to.
* ```field```: The name of the field where the file will be saved.
* ```event```: (Only for longitudinal projects, leave as a blank string otherwise) The unique event name.
* ```repeat_instance```: (Only for projects with repeating instruments or events) The repeat instance number of the repeating event/instrument. The default value is ```1```.
* ```file```: The filename (including the extension) of the file you want to import.
* ```directory```: The location of the file within the filesystem. If no directory is given, the module will check the root directory of redcap.js by default.

### Return Value
* Returns the number of files imported.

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

    redcap.files.import (params, function (err, res) {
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