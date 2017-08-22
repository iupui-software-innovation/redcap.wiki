## Export Survey Link
Exports a string containing a link to a given survey.

### Required Parameters
* ```instrument```: The instrument name show in the second column of the Data Dictionary.
* ```event```: The specific event name (for longitudinal projects only).
* ```record```: The record ID. The record's name in the project.
* ```repeat_instance```: The repeat instance number of the repeating event (longitudinal only) or the repeating instrument (classic or longitudinal). This is only for projects with repeating instruments/events. The default value is '1'.

### Return Value
* Returns a link (URL) to a survey. 

### Method Usage
```javascript
    var params = {
      instrument: 'effective_transitional_care_checklist',
      event: '',
      record: '1',
      repeat_instance: '1'
    };

    redcap.survey.exportLink (params, function (err, res) {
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