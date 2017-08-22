Allows you to import basic project attributes. Please check the export method documentation for a list of all attributes that can be imported. 

### Required Parameters
* ```data```: A hash of project attributes to be updated. Boolean attributes should have their value represented by 0 or 1. Attributes that can be updated are:

```
project_id, project_title, creation_time, production_time, in_production, project_language, purpose, 
purpose_other, project_notes, custom_record_label, secondary_unique_field, is_longitudinal, surveys_enabled, 
scheduling_enabled, record_autonumbering_enabled, randomization_enabled, ddp_enabled, project_irb_number, 
project_grant_number, project_pi_firstname, project_pi_lastname, display_today_now_button
```
Boolean values will be represented by a 1 (true) or 0 (false) and dates/times will be in the format of Y-M-D H:M:S.


### Return Value
* Return the total numbers of values updated and accepted to the project's settings, even if the new value is the same.

### Method Usage
```javascript
var params = {
  data: {
    project_title: 'My Project',
    surveys_enabled: 1
  }
};

redcap.projects.import (params, function(err, res) {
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