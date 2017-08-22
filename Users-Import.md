## Import Users
Allows you to add users to your projects.

### Required Parameters
* ```data```: The formatted data that will be imported. Check below the data formatting.

```
username, email, firstname, lastname, expiration, data_access_group, 
design, user_rights, data_access_groups, data_export, reports, stats_and_charts, 
manage_survey_participants, calendar, data_import_tool, data_comparison_tool,
logging, file_repository, data_quality_create, data_quality_execute, 
api_export, api_import, mobile_app, mobile_app_download_data, record_create,
record_rename, record_delete, lock_records_customization, lock_records,
lock_records_all_forms, forms
```

### Return Value
* Returns the number of users added.

### Method Usage
```javascript
  var params = {
      data: []
  };

  redcap.users.import (params, function (err, res) {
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