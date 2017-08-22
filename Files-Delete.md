Deletes a file at a given record, field, and event.

### Required Parameters
* ```record```: The record of the file you want to delete.
* ```field```: The name of the field where the file is located.
* ```event```: (Only for longitudinal projects, leave as a blank string otherwise) The unique event name.
* ```repeat_instance```: (Only for projects with repeating instruments or events) The repeat instance number of the repeating event/instrument. The default value is ```1```.

### Return Value
* Returns the number of Files deleted.

### Method Usage
```javascript
    var params = {
      record: '1',
      field: 'testfile',
      event: 'event_1_arm_1',
      repeat_instance: '1'
    };

    redcap.files.delete (params, function (err, res) {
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
