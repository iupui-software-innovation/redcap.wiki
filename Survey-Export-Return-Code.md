Exports a string that contains a unique return code for a given record and instrument. The 'Save & Return Later' feature must be enabled in the instrument settings.

### Required Parameters
* ```instrument```: The instrument name show in the second column of the Data Dictionary.
* ```event```: The specific event name (for longitudinal projects only).
* ```record```: The record ID. The record's name in the project.
* ```repeat_instance```: The repeat instance number of the repeating event (longitudinal only) or the repeating instrument (classic or longitudinal). This is only for projects with repeating instruments/events. The default value is '1'.

### Return Value
* Returns a Return Code based on the record and instrument inputted.

### Method Usage
```javascript
   var params = {
      instrument: 'effective_transitional_care_checklist',
      event: '',
      record: '1',
      repeat_instance: '1'
   };

   redcap.survey.exportReturnCode (params, function (err, res) {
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
